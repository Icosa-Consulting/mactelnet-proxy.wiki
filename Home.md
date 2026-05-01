# mactelnet-proxy

A small SSH server that runs **MAC-Telnet** sessions and **MNDP**
discovery on behalf of remote callers. Deploy on a Linux box that
shares a Layer-2 broadcast domain with your MikroTik fleet; clients
reach it over SSH using public-key authentication and `exec` a
session.

MAC-Telnet is a Layer-2 protocol — it can only reach devices on the
same broadcast domain. If your tooling lives somewhere else (a
server, a container, a cloud VM), this proxy is the smallest piece
of glue that bridges the two: one Go binary on each L2 segment,
talking SSH inbound and UDP/20561 outbound.

## Wiki contents

- [[Deployment Recipes]] — concrete walkthroughs for Debian/Ubuntu
  (`.deb`), VyOS with VRF, and Docker.
- [[Troubleshooting]] — common errors, their causes, and fixes. Read
  this before re-deriving a problem someone else has already hit.
- [[SSH CLI Usage]] — invoking `mndp`, `ifaces`, and `mactelnet`
  directly from a shell with `ssh user@proxy <subcommand>`.
- [[NetCFG Integration]] — pairing the central NetCFG instance with
  the proxy: keys, exec commands, expected output shapes.

## Other docs

- [README](https://github.com/Icosa-Consulting/mactelnet-proxy/blob/main/README.md)
  — operator-focused install / configure / run.
- [CHANGELOG](https://github.com/Icosa-Consulting/mactelnet-proxy/blob/main/docs/CHANGELOG.md)
  — what shipped in each release.
- [debian/changelog](https://github.com/Icosa-Consulting/mactelnet-proxy/blob/main/debian/changelog)
  — per-tag summaries with the Debian-package perspective.
