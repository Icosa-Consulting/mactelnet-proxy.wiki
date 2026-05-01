# Troubleshooting

The errors operators have actually hit, with the cause and the fix.

## `permission denied` opening the host key

```
level=ERROR msg="ssh server init failed"
err="read host key \"/path/to/ssh_host_ed25519_key\":
     open .../ssh_host_ed25519_key: permission denied"
```

**Cause:** the file is owned by a different uid than the one the
service runs as. Common pattern: you ran the binary by hand under
`sudo` to test it, which created `KEYS_DIR/*` as root. The systemd
service then tried to read those files as a non-root user and got
`EACCES`.

**Fix (0.1.7+):** the unit runs as root/root by default, so this
shouldn't happen on a fresh install. If you're on `< 0.1.7`, upgrade.

If you can't upgrade and need to keep `User=mactelnet`, chown the
keys dir:

```sh
sudo chown -R mactelnet:mactelnet /etc/mactelnet-proxy
sudo chmod 0700 /etc/mactelnet-proxy
```

## `ip vrf exec`: `Read-only file system` on cgroup mkdir

```
ip[…]: mkdir failed for /sys/fs/cgroup/system.slice/
       mactelnet-proxy.service/vrf: Read-only file system
ip[…]: Failed to setup vrf cgroup2 directory
```

**Cause:** the base unit's `ProtectControlGroups=yes` makes
`/sys/fs/cgroup` read-only for the service. `ip vrf exec` needs to
`mkdir` a sub-cgroup there to attach its eBPF program.

**Fix (0.1.6+):** the bundled VRF drop-in
(`/usr/share/doc/mactelnet-proxy/examples/vrf.conf`) sets
`ProtectControlGroups=no`. Use that instead of writing your own.

## `ip vrf exec`: `Operation not permitted` on bpf()

Less common, looks like:
```
ip[…]: bpf(BPF_PROG_LOAD): Operation not permitted
```

**Cause:** missing `CAP_SYS_ADMIN` (or `CAP_BPF` on 5.8+ kernels) in
the service's `CapabilityBoundingSet`, or the syscall filter blocking
`bpf(2)`.

**Fix:** the bundled VRF drop-in expands the bounding set with
`CAP_NET_ADMIN CAP_SYS_ADMIN` and re-allows `@privileged` in
`SystemCallFilter`. If you wrote your own drop-in, mirror those.

## `peer not responding` / retransmit exhausted

```
auth init: retransmit exhausted, peer not responding
```

The proxy sent the initial MAC-Telnet frame and got no reply within
`MACTELNET_PROXY_AUTH_TIMEOUT`. Run through these in order:

1. **Wrong interface.** `MACTELNET_PROXY_INTERFACE` must be on the
   same broadcast domain as the device's MAC. Use `ssh proxy ifaces`
   to check what's available; pick the one with the right VLAN/IP.
2. **Broadcast suppression on the path.** Some switches drop traffic
   to `ff:ff:ff:ff:ff:ff` between ports. The proxy uses L2-unicast to
   the target's MAC (since 0.1.2), so this is rare on current builds —
   but verify the fix landed (`mactelnet-proxy version` ≥ 0.1.2).
3. **Wire-format mismatch.** RouterOS expects `IP src=0.0.0.0 →
   dst=255.255.255.255`, `TOS=0x00`, no DF flag. The proxy emits
   exactly that on 0.1.3+. Tcpdump on a span port and compare against
   the device's own `/tool mac-telnet` output if you suspect a
   regression.
4. **Bumpy link.** Increase the budget:
   `MACTELNET_PROXY_AUTH_TIMEOUT=30s` — gives ~3× the default ramp.

## `peer not responding` even though pcap shows replies

You see the device answering on the wire, but the proxy still gives
up. The receive socket binds to `0.0.0.0:20561`; if it were bound to
the interface's specific IPv4 (older builds), the kernel filtered out
datagrams addressed to the limited broadcast `255.255.255.255`.

**Fix:** upgrade to 0.1.0+ (which is everything tagged so far).

## `dpkg -i` syntax error near `)`

```
.../mactelnet-proxy.postinst: line 23: syntax error near unexpected token `)'
.../mactelnet-proxy.postinst: line 23: `) handles the systemctl daemon-reload + enable.'
```

**Cause:** known bug in the 0.1.4 `.deb`. The literal token
`#DEBHELPER#` appeared inside a comment in `postinst`, debhelper
text-substituted it into multi-line shell, and the residue parsed as
broken shell.

**Fix (0.1.5+):** comments now reference "DEBHELPER" without the
surrounding hashes. Upgrade to 0.1.5 or later.

## SSH connects but every `exec` returns code 2

```
mactelnet-proxy: -interface required for mactelnet/mndp
```

The proxy started without `MACTELNET_PROXY_INTERFACE`. The SSH server
boots and accepts connections, but every `exec` immediately fails
because there's no L2-facing interface to bind to.

**Fix:** set it:

```sh
echo 'MACTELNET_PROXY_INTERFACE=eth1' | sudo tee -a /etc/default/mactelnet-proxy
sudo systemctl restart mactelnet-proxy
```

## SSH host fingerprint changed after upgrade

After upgrading to 0.1.8+, your SSH client warns about a changed host
key fingerprint.

**Cause:** 0.1.8 renamed the default host-key filename from
`ssh_host_ed25519_key` to `mactel_ed25519_key`. The proxy didn't find
the old file, so it generated a new one.

**Fix:** preserve the old key by renaming the file:

```sh
sudo mv /etc/mactelnet-proxy/ssh_host_ed25519_key \
        /etc/mactelnet-proxy/mactel_ed25519_key
sudo systemctl restart mactelnet-proxy
```

(Or accept the new fingerprint and update `~/.ssh/known_hosts` on
clients — `ssh-keygen -R proxy.example.org`.)

## Verbose packet logging

When something is wrong above the wire and below the SSH layer, turn
on debug logging for one restart cycle:

```sh
sudo systemctl edit mactelnet-proxy
# [Service]
# Environment=MACTELNET_PROXY_DEBUG=1

sudo systemctl restart mactelnet-proxy
journalctl -u mactelnet-proxy -f
```

Each rx datagram is logged with source endpoint, length, and a 32-byte
hex preview, plus drop reasons when a packet is rejected. Turn it back
off when you're done — it's chatty.
