# Network Foundation Design

**Date:** 2026-03-02
**Status:** Approved
**Scope:** Add Traefik reverse proxy + Pi-hole DNS/ad-blocker to homelab

## Context

Current homelab runs on Pi 5 (8GB) with NVMe SSD. Three services exist: Homepage, Portainer, Uptime Kuma. All accessed via IP:port. No reverse proxy, no local DNS.

## Goals

- Clean `*.lab.local` URLs instead of port numbers
- Network-wide ad-blocking via Pi-hole
- Foundation that makes adding future services (Jellyfin, Gitea, WireGuard) trivial
- LAN-only (no HTTPS, no public exposure)

## Architecture

```
                 +----------------------------------------------+
                 |              Pi 5 (NVMe)                     |
                 |                                              |
  LAN :80  ------+  Traefik (reverse proxy)                    |
                 |    +-- homepage.lab.local    -> Homepage      |
                 |    +-- portainer.lab.local   -> Portainer     |
                 |    +-- uptime.lab.local      -> Uptime Kuma   |
                 |    +-- pihole.lab.local      -> Pi-hole UI    |
                 |    +-- traefik.lab.local     -> Dashboard     |
                 |                                              |
  LAN :53  ------+  Pi-hole (DNS + ad-blocking)                |
                 |    +-- Resolves *.lab.local -> Pi's IP       |
                 |    +-- Upstream: 1.1.1.1 / 8.8.8.8          |
                 |                                              |
                 +----------------------------------------------+
```

## Services

### Traefik v3.4

- Reverse proxy with Docker auto-discovery
- Ports: 80 (HTTP), 8080 (dashboard, internal)
- Docker socket mounted read-only
- `exposedbydefault=false` — services opt-in via labels
- Shared `proxy` Docker network

### Pi-hole v6

- DNS server + ad blocker
- Ports: 53/tcp, 53/udp (DNS only — web UI via Traefik)
- Volumes: `./pihole/etc-pihole`, `./pihole/etc-dnsmasq.d`
- Wildcard DNS: `*.lab.local` -> Pi IP via custom dnsmasq config
- `NET_ADMIN` capability
- Upstream DNS: 1.1.1.1, 8.8.8.8

### Existing services

- Homepage: remove direct port, add Traefik labels
- Portainer: add Traefik labels (keep port 9000 for agent)
- Uptime Kuma: remove direct port, add Traefik labels
- All join `proxy` network

## DNS Configuration

File: `pihole/etc-dnsmasq.d/02-lab-local.conf`
```
address=/lab.local/${PI_IP}
```

Router DHCP configured to point all devices at Pi for DNS.

If systemd-resolved is running, disable stub listener: `DNSStubListener=no` in `/etc/systemd/resolved.conf`.

## Homepage Updates

- New service cards: Traefik, Pi-hole
- Updated URLs: use `*.lab.local` instead of `IP:port`
- New widget: Pi-hole stats (queries blocked, % blocked)

## File Structure

```
niklas-lab/
+-- docker-compose.yml              # Updated with Traefik + Pi-hole
+-- homepage/config/
|   +-- services.yaml               # Updated: new cards, new URLs
|   +-- widgets.yaml                # Updated: Pi-hole stats widget
|   +-- settings.yaml               # Unchanged
|   +-- bookmarks.yaml              # Unchanged
|   +-- docker.yaml                 # Unchanged
+-- pihole/
|   +-- etc-pihole/                 # Auto-generated, gitignored
|   +-- etc-dnsmasq.d/
|       +-- 02-lab-local.conf       # Wildcard *.lab.local DNS
+-- .env.example                    # Updated: new vars
+-- .env                            # Updated: PIHOLE_PASSWORD, PI_IP
+-- .gitignore                      # Updated: ignore pihole/etc-pihole/
+-- CLAUDE.md                       # Updated: new services documented
```

## Environment Variables

| Variable | Purpose | Example |
|----------|---------|---------|
| `HOST_URL` | Homepage internal use | `http://192.168.1.100` |
| `PI_IP` | Wildcard DNS target | `192.168.1.100` |
| `PIHOLE_PASSWORD` | Pi-hole web UI password | (set in .env) |
| `TZ` | Timezone for all services | `Europe/Stockholm` |

## Not Included (Future Phases)

- HTTPS/TLS (LAN-only, not needed now)
- WireGuard VPN (can be added later)
- Jellyfin media server (next phase)
- Gitea git server (next phase)
