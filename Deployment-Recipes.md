# Deployment Recipes

Concrete, copy-pasteable walkthroughs for the three supported deploy
shapes. Pick one based on what you're putting the proxy on.

## Debian / Ubuntu (`.deb`)

The primary deploy. Works on any systemd-based Debian-family host.

```sh
sudo dpkg -i mactelnet-proxy_<version>_<arch>.deb

# Tell the proxy which interface lives on the MikroTik broadcast domain.
sudo tee /etc/default/mactelnet-proxy <<'EOF'
MACTELNET_PROXY_INTERFACE=eth1
EOF

sudo systemctl start mactelnet-proxy
systemctl status mactelnet-proxy
```

The package installs:

| Path | Purpose |
|---|---|
| `/usr/bin/mactelnet-proxy` | the binary |
| `/usr/lib/systemd/system/mactelnet-proxy.service` | systemd unit |
| `/etc/default/mactelnet-proxy` | env-var overrides (operator-edited) |
| `/etc/mactelnet-proxy/` | host key + `authorized_keys` (root:root 0700, auto-populated on first start) |
| `/usr/share/doc/mactelnet-proxy/examples/vrf.conf` | optional VRF drop-in (see VyOS recipe) |

To make installs idempotent (skip if the same version is already there)
use the helper shipped under `scripts/`:

```sh
if ! ./scripts/check-deb-installed.sh mactelnet-proxy_0.1.9_amd64.deb; then
    sudo dpkg -i mactelnet-proxy_0.1.9_amd64.deb
fi
```

## VyOS (VRF-aware)

VyOS keeps the management interface in a dedicated `mgmt` VRF on most
deployments, so the daemon needs `ip vrf exec` to bind sockets on the
right routing table.

```sh
sudo dpkg -i mactelnet-proxy_<version>_<arch>.deb

# Configure: tell the proxy which interface to bind for L2 traffic.
sudoedit /etc/default/mactelnet-proxy
#   MACTELNET_PROXY_INTERFACE=bond0.20

# Drop in the VRF wrapper.
sudo install -D -m 0644 \
    /usr/share/doc/mactelnet-proxy/examples/vrf.conf \
    /etc/systemd/system/mactelnet-proxy.service.d/vrf.conf
sudoedit /etc/systemd/system/mactelnet-proxy.service.d/vrf.conf
#   Environment=VRF=mgmt

sudo systemctl daemon-reload
sudo systemctl restart mactelnet-proxy
sudo systemctl status mactelnet-proxy
```

VyOS persists files under `/config/`, so if you'd rather keep the host
key + `authorized_keys` across image upgrades, point `KEYS_DIR` there:

```
# /etc/default/mactelnet-proxy
MACTELNET_PROXY_KEYS_DIR=/config/auth/mactelnet-proxy
```

The directory will be created on first start with mode 0700, owned by
the service user (root, as of 0.1.7).

## Docker

The proxy needs raw L2 access on the host's network — that means
`--network=host` and `--cap-add=NET_RAW`. Per-arch images
(`Dockerfile.{amd64,arm64,armhf}`) ship in `deploy/docker/`.

```sh
docker run -d \
    --name mactelnet-proxy \
    --network=host \
    --cap-add=NET_RAW \
    --cap-add=NET_BIND_SERVICE \
    -e MACTELNET_PROXY_INTERFACE=eth0 \
    -e MACTELNET_PROXY_LISTEN=0.0.0.0:222 \
    -v /etc/mactelnet-proxy:/etc/mactelnet-proxy \
    mactelnet-proxy:0.1.9
```

Mount a host directory at `/etc/mactelnet-proxy` so the auto-generated
host key persists across container restarts (otherwise SSH clients see
a fingerprint change every time).

`ENTRYPOINT` is exec-form, so PID 1 is the proxy itself — `docker stop`
sends SIGTERM directly to it and the daemon shuts down cleanly without
a shell wrapper in the way.

## After install: pair a public key

Whichever recipe you used, the proxy boots with no `authorized_keys`
and rejects every SSH connection. Append your client's public key:

```sh
echo 'ssh-ed25519 AAAA... operator@somewhere' \
  | sudo tee -a /etc/mactelnet-proxy/authorized_keys

sudo systemctl reload mactelnet-proxy   # SIGHUP picks up the new key
```

`reload` is hot — no session interruption — and the daemon re-reads
`authorized_keys` on every connect, so adding more keys later only
needs the file edit.

See [[SSH CLI Usage]] for what to run once you can connect, or
[[NetCFG Integration]] if you're pairing this with a NetCFG server.
