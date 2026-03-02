# CLAUDE.md

Personal homelab running on Raspberry Pi 5 with Docker Compose. LAN-accessible services via Traefik reverse proxy.

## Quick Commands

```bash
# Start all services
docker compose up -d

# Stop all services
docker compose down

# View logs (all / specific service)
docker compose logs -f
docker compose logs -f traefik

# Rebuild after config changes
docker compose up -d --force-recreate

# Check running containers
docker compose ps

# Validate compose file
docker compose config --quiet
```

## Services

| Service | URL | Purpose |
|---------|-----|---------|
| Homepage | `http://homepage.lab.local` | Dashboard |
| Traefik | `http://traefik.lab.local` | Reverse proxy dashboard |
| Pi-hole | `http://pihole.lab.local` | DNS & ad-blocking |
| Portainer | `http://portainer.lab.local` | Container management |
| Uptime Kuma | `http://uptime.lab.local` | Service monitoring |

All services are accessed via `*.lab.local` hostnames resolved by Pi-hole DNS (port 53).

## Architecture

```
niklas-lab/
├── docker-compose.yml           # All services defined here
├── homepage/config/              # Homepage YAML configs (bind-mounted)
│   ├── settings.yaml             # Theme, layout
│   ├── services.yaml             # Service cards
│   ├── widgets.yaml              # Clock, system resources, Pi-hole stats
│   ├── bookmarks.yaml            # Personal links
│   └── docker.yaml               # Docker socket config for container status
├── pihole/
│   ├── etc-pihole/               # Pi-hole auto-generated config (gitignored)
│   └── etc-dnsmasq.d/
│       └── 02-lab-local.conf     # Wildcard *.lab.local DNS
├── .env                          # HOST_URL, TZ, PIHOLE_PASSWORD (not committed)
└── .env.example                  # Template for .env
```

## Setup

1. `cp .env.example .env` — set `HOST_URL` to your Pi's IP, set `PIHOLE_PASSWORD`
2. Edit `pihole/etc-dnsmasq.d/02-lab-local.conf` — replace IP with your Pi's LAN IP
3. `docker compose up -d` — start everything
4. Set your router's DHCP DNS to your Pi's IP for network-wide ad-blocking and `*.lab.local` resolution
5. Open `http://homepage.lab.local` — Homepage dashboard

## Networking

- **Traefik** listens on port 80 and routes by `Host` header to services
- **Pi-hole** listens on port 53 (DNS) — web UI routed through Traefik
- All services share the `proxy` Docker network
- No direct port exposure for application services (all traffic via Traefik)

## Data Persistence

- **Portainer**: Docker named volume `portainer-data`
- **Uptime Kuma**: Docker named volume `uptime-kuma-data`
- **Pi-hole**: Bind mount `pihole/etc-pihole/` (gitignored) + `pihole/etc-dnsmasq.d/` (tracked)
- **Homepage**: Config files in `homepage/config/` (git-tracked)

`docker compose down` preserves volumes. Only `docker compose down -v` destroys data.
