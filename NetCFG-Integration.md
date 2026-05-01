# NetCFG Integration

This page describes how a central NetCFG instance is paired with a
remote `mactelnet-proxy` so NetCFG can reach MikroTik devices that
sit on a Layer-2 broadcast domain it can't speak to directly.

The proxy itself is generic — anything that can do SSH key auth and
`exec` can drive it (see [[SSH CLI Usage]]). NetCFG is the primary
expected caller; the patterns below are how that pairing typically
gets configured.

## Trust model

Two key pairs are involved, in opposite directions:

| Direction | Whose key | Where it lives |
|---|---|---|
| Client → server (NetCFG authenticates to the proxy) | NetCFG's keypair | private on NetCFG; public pasted into `<KEYS_DIR>/authorized_keys` on the proxy |
| Server → client (clients verify they're talking to the right proxy, not a MITM) | proxy's host key | private on the proxy at `<KEYS_DIR>/mactel_ed25519_key`; public + fingerprint distributed to NetCFG's `known_hosts` |

NetCFG generates a new keypair on first use; the operator pastes the
public half into the proxy and (optionally) pins the proxy's host-key
fingerprint on NetCFG's side.

## Pairing procedure

### 1. Stand up the proxy

Follow the right recipe in [[Deployment Recipes]]. After this step
the proxy is running but rejects every SSH connection because
`authorized_keys` is empty.

### 2. Get NetCFG's public key into the proxy

NetCFG holds the private half; you copy the public half over once.

```sh
# On NetCFG (or wherever NetCFG keeps its keypair):
cat /path/to/netcfg/mactelnet-proxy-client.pub
# → ssh-ed25519 AAAAC3Nza... netcfg@netcfg-host

# On the proxy:
echo 'ssh-ed25519 AAAAC3Nza... netcfg@netcfg-host' \
  | sudo tee -a /etc/mactelnet-proxy/authorized_keys
sudo systemctl reload mactelnet-proxy   # SIGHUP rereads the file live
```

`reload` is hot — no in-flight session is interrupted, and additional
keys appended later are picked up without a restart.

### 3. Pin the proxy's host-key fingerprint on NetCFG (optional but recommended)

Without pinning, NetCFG will trust-on-first-use. To pin, get the
fingerprint from the proxy and configure NetCFG to compare:

```sh
# On the proxy:
sudo ssh-keygen -lf /etc/mactelnet-proxy/mactel_ed25519_key.pub
# → 256 SHA256:abcd... mactelnet-proxy@proxy.example.org (ED25519)
```

Store the fingerprint alongside NetCFG's per-proxy config. NetCFG's
SSH client (or a `~/.ssh/known_hosts` it maintains) verifies on
connect.

### 4. Sanity-check from NetCFG

Before wiring NetCFG's automation around the proxy, drive it by hand
once (see [[SSH CLI Usage]] for the full reference):

```sh
# Confirm key auth and exec routing both work:
ssh -p 222 -i /path/to/netcfg/key netcfg@$PROXY mndp -t 5 -j
```

Empty array `[]` is fine — that just means no MikroTik replied within
5 seconds (could be timing, could be the wrong interface). The fact
that the SSH side connected and `exec` returned JSON is the evidence
that the pairing is correct.

## Exec commands NetCFG issues

NetCFG drives the proxy with the same three subcommands documented
in [[SSH CLI Usage]]; the relevant calling shapes are summarized here.

### Discovery: `mndp -t SECONDS -j`

Used to populate NetCFG's neighbor list per L2 segment.

- Returns a JSON array of MNDP records (MAC, identity, version,
  board, IPs, uptime, advertising interface).
- Empty array = no replies in the listen window — not an error.
- NetCFG typically calls with `-t 10` for routine sweeps, `-t 30+`
  when the L2 path is bumpy.

### Interface inventory: `ifaces -j`

Used to verify which interface on the proxy host is on the right
broadcast domain — relevant when the operator hasn't pinned
`MACTELNET_PROXY_INTERFACE` and NetCFG needs to pick at call time.

- Returns a JSON array of interface records (name, ifindex, MAC, MTU,
  flags, kind, VLAN parent + vid, master, oper-state, IPv4/IPv6
  addresses).
- NetCFG can pass `-i NAME` to filter to one record.

### Session: `mactelnet -u USER -p PASS MAC`

Used for the actual interactive MAC-Telnet session.

- `-p PASS` is what NetCFG uses (no interactive stdin from a
  central server); the value comes from NetCFG's per-device
  credential vault, not the operator's shell.
- `-i IFACE` may be passed if NetCFG already knows which interface
  to use (commonly from the matching `mndp` record's `interface`
  field).
- The SSH channel needs PTY allocation (`PtyReq` request before
  the `exec`) so the RouterOS shell can do terminal-mode I/O.

## Per-proxy NetCFG configuration

NetCFG holds (typically) one record per proxy with at least:

| Field | Source |
|---|---|
| `host`, `port` | operator-provided |
| `private_key` | NetCFG-generated on first pair |
| `host_fingerprint` | pulled from the proxy at pairing time (see step 3) |
| `username` | usually a constant; the proxy ignores it |
| `default_interface` | optional; usually the proxy's own `MACTELNET_PROXY_INTERFACE` is enough |

The proxy itself is stateless from NetCFG's perspective beyond the
host key — the only files it cares about (`authorized_keys`,
`mactel_ed25519_key`) live on the proxy box and are managed by the
proxy operator, not NetCFG.

## Hot-rolling NetCFG's client key

If NetCFG's client key needs to rotate (compromised machine, planned
key-life, separation-of-duties cut-over), the procedure is hot:

1. NetCFG generates a new keypair.
2. Operator appends the new public half to `authorized_keys` on every
   proxy.
3. `systemctl reload mactelnet-proxy` on each (or just wait — the
   daemon rereads `authorized_keys` on every connect, so the next
   connect picks up the new key automatically).
4. NetCFG starts using the new private half; in-flight sessions
   continue under the old key without interruption.
5. Operator removes the old public-key line from `authorized_keys`
   and reloads — done.
