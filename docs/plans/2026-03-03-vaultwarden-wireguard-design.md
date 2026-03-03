# Vaultwarden + WireGuard Design

**Date:** 2026-03-03
**Status:** Approved
**Scope:** Add Vaultwarden password manager + WireGuard VPN to homelab

## Context

Homelab runs on Pi 5 (8GB, NVMe) with Traefik reverse proxy and Pi-hole DNS already in place. All services accessible via `*.lab.local` hostnames. No public domain or DDNS yet.

## Goals

- Self-hosted password manager accessible via web vault on LAN
- VPN for future remote access to all homelab services
- VPN clients use Pi-hole for DNS (ad-blocking + local name resolution on the go)
- Both services follow existing Traefik + proxy network pattern

## Architecture

```
              +------------------------------------------------+
              |              Pi 5 (NVMe)                       |
              |                                                |
 LAN :80  ----+  Traefik                                       |
              |    +-- (existing 5 services)                    |
              |    +-- vault.lab.local     -> Vaultwarden       |
              |                                                |
 LAN :53  ----+  Pi-hole (resolves *.lab.local)                |
              |                                                |
 WAN :51820 --+  WireGuard (UDP, bypasses Traefik)             |
              |    +-- peer: phone                             |
              |    +-- peer: laptop                            |
              |    +-- PEERDNS -> Pi-hole                      |
              |                                                |
              +------------------------------------------------+
```

## Services

### Vaultwarden

- Image: `vaultwarden/server:latest`
- Routes through Traefik at `vault.lab.local`
- Internal port: 80
- Volume: `vaultwarden-data` named volume (encrypted vault + SQLite DB)
- Signups: disabled after initial account creation (`SIGNUPS_ALLOWED=false`)
- Admin panel: disabled (single user, not needed)
- HTTP only (Bitwarden browser extension and mobile apps require HTTPS — web vault only for now)

### WireGuard

- Image: `lscr.io/linuxserver/wireguard:latest`
- Port: 51820/udp direct (not through Traefik — UDP, not HTTP)
- Peers: `phone,laptop` (auto-generates configs + QR codes)
- Volume: `./wireguard/config` bind mount (contains peer configs and private keys)
- PEERDNS: Pi's LAN IP (VPN clients use Pi-hole for DNS)
- SERVERURL: `auto` (placeholder until DDNS is configured)
- Capabilities: NET_ADMIN
- No Traefik labels, no Homepage widget (no web UI)

## Design Decisions

- **WireGuard bypasses Traefik** — it's UDP, not HTTP. Direct port mapping.
- **PEERDNS points to Pi-hole** — VPN clients get ad-blocking and `*.lab.local` resolution remotely.
- **SERVERURL=auto** — generates configs with the detected public IP. Replace with DDNS hostname later.
- **No HTTPS yet** — Vaultwarden web vault works over HTTP. Browser extension and mobile app require HTTPS, deferred until domain/DDNS is set up.
- **wireguard/config/ is gitignored** — contains private keys that must not be committed.

## File Changes

- `docker-compose.yml` — add vaultwarden + wireguard services, vaultwarden-data volume
- `homepage/config/services.yaml` — add Vaultwarden card (no WireGuard card, no web UI)
- `homepage/config/settings.yaml` — adjust columns if needed
- `.gitignore` — add wireguard/config/
- `CLAUDE.md` — update services table and architecture

## Not Included

- HTTPS/TLS (requires domain, separate future task)
- DDNS setup (separate future task, updates SERVERURL)
- Bitwarden browser extension / mobile app support (requires HTTPS)
- WireGuard web UI (wg-easy) — unnecessary complexity for 2 peers
