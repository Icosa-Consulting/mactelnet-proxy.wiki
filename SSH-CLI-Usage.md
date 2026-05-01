# SSH CLI Usage

The proxy's SSH server accepts three `exec` subcommands. You can
invoke them straight from a shell without any client library — just
`ssh user@proxy <subcommand> [flags]`. Useful for debugging,
ad-hoc operations, and shell-scripting around the proxy.

The examples below assume:

```sh
PROXY=proxy.example.org      # hostname or IP of the proxy
PORT=222                     # default LISTEN port
KEY=~/.ssh/operator          # private key whose public half is in
                             # /etc/mactelnet-proxy/authorized_keys
```

The username on the SSH side is irrelevant — the proxy authenticates
purely on key, ignores the user. Pick anything (`ssh ops@$PROXY ...`).

## First-time: trust the proxy's host key

The proxy generates an Ed25519 host key on first start at
`<KEYS_DIR>/mactel_ed25519_key` (default `/etc/mactelnet-proxy/`). Until
clients trust that key, every `ssh` invocation will prompt or fail
with `Host key verification failed`. Three ways to get it.

### Option 1: `ssh-keyscan` from any client

Network-only access; no shell on the proxy needed. **Verify the
fingerprint against the proxy operator out-of-band before trusting
it** — this fetches whatever the proxy is currently presenting, so it
trusts-on-first-use unless you compare.

```sh
ssh-keyscan -p $PORT -t ed25519 $PROXY > /tmp/proxy_hostkey
ssh-keygen -lf /tmp/proxy_hostkey                 # show fingerprint
# compare against what the operator confirms, then:
cat /tmp/proxy_hostkey >> ~/.ssh/known_hosts
rm /tmp/proxy_hostkey
```

### Option 2: copy the `.pub` from the proxy host

If you have shell access to the proxy box, the public half is sitting
on disk next to the private key:

```sh
# On the proxy:
sudo cat /etc/mactelnet-proxy/mactel_ed25519_key.pub
# → ssh-ed25519 AAAAC3Nza... root@proxy.example.org

# Compute the fingerprint for distribution / audit:
sudo ssh-keygen -lf /etc/mactelnet-proxy/mactel_ed25519_key.pub
# → 256 SHA256:abcd... root@proxy.example.org (ED25519)
```

Distribute the fingerprint via your usual trusted channel
(operator runbook, internal wiki, etc.). Clients then add the
known_hosts entry directly:

```sh
echo "$PROXY ssh-ed25519 AAAAC3Nza... " >> ~/.ssh/known_hosts
```

### Option 3: pre-seed before first start

Generate the host key offline, drop it in place, and let the proxy
adopt it instead of self-generating:

```sh
ssh-keygen -t ed25519 -N '' -C "mactelnet-proxy@$PROXY" \
    -f /etc/mactelnet-proxy/mactel_ed25519_key
sudo chmod 0600 /etc/mactelnet-proxy/mactel_ed25519_key
sudo chmod 0644 /etc/mactelnet-proxy/mactel_ed25519_key.pub
sudo systemctl restart mactelnet-proxy
```

Useful when you want the same fingerprint on every proxy in a fleet,
or want to provision the key from your config-management tool.

### Reusing the key elsewhere

The host key is a normal Ed25519 keypair — nothing proxy-specific
about its format. You can:

- Embed the `.pub` line in a shipped `known_hosts` file alongside your
  client tooling (Ansible, runbooks, container images).
- Pin it in `~/.ssh/config` for paranoid deployments:

  ```
  Host mactelnet-proxy.*
      Port 222
      HostKeyAlgorithms ssh-ed25519
      UserKnownHostsFile ~/.ssh/known_hosts.mactelnet-proxy
      StrictHostKeyChecking yes
  ```

- Reference its fingerprint in monitoring/audit so a silent rotation
  (the file gets regenerated) becomes a paged event.

## `mndp` — discover MikroTik neighbors

Sends an MNDP solicitation on UDP/5678, listens for replies, and
prints what it heard.

```sh
ssh -p $PORT -i $KEY ops@$PROXY mndp -t 10 -j
```

Flags:

| Flag | Default | Meaning |
|---|---|---|
| `-t SECONDS` | `5` | how long to listen for replies |
| `-i IFACE` | server default | egress interface for the SOLICIT |
| `-j` | off | emit JSON instead of human-readable text |

JSON output (one record per neighbor):

```json
[
  {
    "mac": "AA:BB:CC:DD:EE:FF",
    "identity": "MikroTik-edge-01",
    "version": "7.16",
    "platform": "MikroTik",
    "board": "CCR2116-12G-4S+",
    "ipv4": "192.0.2.10",
    "ipv6": "fe80::aabb:ccff:fedd:eeff",
    "uptime_s": 472394,
    "interface": "ether2-master"
  }
]
```

Pipe through `jq` for ad-hoc filtering:

```sh
ssh ... mndp -t 10 -j | jq -r '.[] | "\(.mac) \(.identity)"'
```

## `ifaces` — list the proxy host's interfaces

Useful for picking the right `-i` value before invoking `mactelnet`,
or for confirming the proxy can see the VLAN you expect.

```sh
ssh -p $PORT -i $KEY ops@$PROXY ifaces -j
```

Flags:

| Flag | Default | Meaning |
|---|---|---|
| `-i NAME` | (all) | filter to one interface |
| `-j` | off | emit JSON instead of human-readable text |

JSON output (one record per interface):

```json
[
  {
    "name": "bond0.20",
    "ifindex": 8,
    "mac": "AA:BB:CC:DD:EE:FF",
    "mtu": 1500,
    "flags": ["up", "broadcast", "running", "multicast"],
    "kind": "vlan",
    "vlan_parent": "bond0",
    "vlan_vid": 20,
    "master": "br0",
    "operstate": "up",
    "ipv4": ["10.0.20.5/24"],
    "ipv6": ["fe80::aabb:ccff:fedd:eeff/64"]
  }
]
```

Quick "which interface holds the MikroTik VLAN?" lookup:

```sh
ssh ... ifaces -j | jq -r '.[] | select(.vlan_vid==20) | .name'
```

## `mactelnet` — open an interactive MAC-Telnet session

Dial one MAC, do EC-SRP / MD5 auth, hand stdio to a PTY.

```sh
ssh -t -p $PORT -i $KEY ops@$PROXY \
    mactelnet -u admin AA:BB:CC:DD:EE:FF
```

The `-t` on the **`ssh`** side is important — it forces a PTY
allocation so the MikroTik shell can do terminal-mode I/O, ANSI
escapes, line editing, etc. Without it you'll see garbled output.

Flags (passed to `mactelnet`, after the SSH `--`):

| Flag | Default | Meaning |
|---|---|---|
| `-u USER` | (required) | RouterOS username |
| `-p PASS` | (prompt on stdin) | password; omit for an interactive prompt |
| `-i IFACE` | server default | L2-facing interface for this session |

### Password handling

**Interactive (recommended):**

```sh
ssh -t ... mactelnet -u admin AA:BB:CC:DD:EE:FF
# Password: <typed at prompt>
```

The password prompt times out after 30 s if you walk away from your
keyboard, so the daemon doesn't end up wedged on a `read` indefinitely.

**Non-interactive (for scripting):**

```sh
ssh ... mactelnet -u admin -p "$ROUTER_PASS" AA:BB:CC:DD:EE:FF
```

Don't pass passwords on the command line in shell history; pull
from a vault and feed via env:

```sh
ssh ... mactelnet -u admin -p "$(pass show mikrotik/edge-01)" \
    AA:BB:CC:DD:EE:FF
```

### MAC format

Both colon (`AA:BB:CC:DD:EE:FF`) and dash (`AA-BB-CC-DD-EE-FF`)
notations work.

### Disconnecting

`Ctrl-]` enters MAC-Telnet's escape mode (same as upstream `mactelnet`),
then `q` quits cleanly. Or: just close the SSH session — the proxy
sends an END_AUTH and closes the L2 channel.

## Combining the three

A full "discover + connect" flow from a workstation:

```sh
# 1) Discover
ssh ops@$PROXY mndp -t 10 -j > /tmp/mt.json
jq -r '.[] | "\(.identity)\t\(.mac)"' /tmp/mt.json

# 2) Pick one
MAC=$(jq -r '.[] | select(.identity=="edge-01") | .mac' /tmp/mt.json)

# 3) Connect
ssh -t ops@$PROXY mactelnet -u admin "$MAC"
```

For routine fleet ops this is usually wrapped in a small helper:

```sh
mt() {
    local target=$1
    local mac
    mac=$(ssh ops@$PROXY mndp -t 5 -j \
          | jq -r --arg t "$target" '.[] | select(.identity==$t) | .mac')
    [[ -z "$mac" ]] && { echo "no MNDP record for $target" >&2; return 1; }
    ssh -t ops@$PROXY mactelnet -u admin "$mac"
}

mt edge-01
```
