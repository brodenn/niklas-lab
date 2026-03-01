# CLAUDE.md

Personal homelab running on Raspberry Pi with Docker Compose. LAN-accessible services (no Cloudflare Tunnel).

## Quick Commands

```bash
# Start all services
docker compose up -d

# Stop all services
docker compose down

# View logs (all / specific service)
docker compose logs -f
docker compose logs -f homepage

# Rebuild after config changes
docker compose up -d --force-recreate

# Check running containers
docker compose ps
```

## Services

| Service | Port | URL | Purpose |
|---------|------|-----|---------|
| Homepage | 8080 | `http://<pi-ip>:8080` | Dashboard |
| Portainer | 9000 | `http://<pi-ip>:9000` | Container management |
| Uptime Kuma | 3001 | `http://<pi-ip>:3001` | Service monitoring |

## Architecture

```
niklas-lab/
├── docker-compose.yml        # All services defined here
├── homepage/config/           # Homepage YAML configs (bind-mounted)
│   ├── settings.yaml          # Theme, layout
│   ├── services.yaml          # Service cards (Portainer, Uptime Kuma)
│   ├── widgets.yaml           # Clock, system resources
│   ├── bookmarks.yaml         # Personal links
│   └── docker.yaml            # Docker socket config for container status
├── .env                       # HOST_URL, TZ (not committed)
└── .env.example               # Template for .env
```

## Setup

1. `cp .env.example .env` — set `HOST_URL` to your Pi's IP
2. `docker compose up -d` — start everything
3. Open `http://<pi-ip>:8080` — Homepage dashboard

## Data Persistence

- **Portainer**: Docker named volume `portainer-data`
- **Uptime Kuma**: Docker named volume `uptime-kuma-data`
- **Homepage**: Config files in `homepage/config/` (git-tracked)

`docker compose down` preserves volumes. Only `docker compose down -v` destroys data.
