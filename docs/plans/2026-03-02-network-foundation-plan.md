# Network Foundation Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add Traefik reverse proxy and Pi-hole DNS/ad-blocker to the homelab, giving all services clean `*.lab.local` URLs and network-wide ad blocking.

**Architecture:** Traefik sits on port 80 and routes HTTP requests to services based on hostname labels. Pi-hole serves DNS on port 53, resolving `*.lab.local` to the Pi's IP and blocking ads. All services join a shared `proxy` Docker network.

**Tech Stack:** Docker Compose, Traefik v3.4, Pi-hole v6, Homepage dashboard

**Design doc:** `docs/plans/2026-03-02-network-foundation-design.md`

---

### Task 1: Add Traefik service to docker-compose.yml

**Files:**
- Modify: `docker-compose.yml`

**Step 1: Add the `proxy` network and Traefik service**

Add to the **top** of `docker-compose.yml`, before existing services. Add the `networks` section at the bottom alongside `volumes`:

```yaml
services:
  traefik:
    image: traefik:v3.4
    container_name: traefik
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    command:
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--providers.docker.network=proxy"
      - "--entryPoints.web.address=:80"
      - "--api.dashboard=true"
      - "--api.insecure=false"
      - "--log.level=INFO"
    ports:
      - "80:80"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.traefik-dashboard.rule=Host(`traefik.lab.local`)"
      - "traefik.http.routers.traefik-dashboard.entrypoints=web"
      - "traefik.http.routers.traefik-dashboard.service=api@internal"
    environment:
      - TZ=${TZ:-Europe/Stockholm}
```

And at the bottom of the file:

```yaml
networks:
  proxy:
    name: proxy
```

**Step 2: Validate syntax**

Run: `docker compose config --quiet`
Expected: No output (valid YAML)

**Step 3: Commit**

```bash
git add docker-compose.yml
git commit -m "feat: add Traefik reverse proxy service"
```

---

### Task 2: Add Pi-hole service to docker-compose.yml

**Files:**
- Modify: `docker-compose.yml`

**Step 1: Add Pi-hole service block**

Add after the `traefik` service in `docker-compose.yml`:

```yaml
  pihole:
    image: pihole/pihole:latest
    container_name: pihole
    restart: unless-stopped
    ports:
      - "53:53/tcp"
      - "53:53/udp"
    volumes:
      - ./pihole/etc-pihole:/etc/pihole
      - ./pihole/etc-dnsmasq.d:/etc/dnsmasq.d
    environment:
      - TZ=${TZ:-Europe/Stockholm}
      - FTLCONF_webserver_api_password=${PIHOLE_PASSWORD:-changeme}
      - FTLCONF_dns_upstreams=1.1.1.1;8.8.8.8
      - FTLCONF_dns_listeningMode=all
    cap_add:
      - NET_ADMIN
    networks:
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.pihole.rule=Host(`pihole.lab.local`)"
      - "traefik.http.routers.pihole.entrypoints=web"
      - "traefik.http.services.pihole.loadbalancer.server.port=80"
```

**Step 2: Create the Pi-hole config directories**

Run: `mkdir -p pihole/etc-pihole pihole/etc-dnsmasq.d`

**Step 3: Validate syntax**

Run: `docker compose config --quiet`
Expected: No output (valid YAML)

**Step 4: Commit**

```bash
git add docker-compose.yml
git commit -m "feat: add Pi-hole DNS and ad-blocking service"
```

---

### Task 3: Create Pi-hole wildcard DNS config

**Files:**
- Create: `pihole/etc-dnsmasq.d/02-lab-local.conf`

**Step 1: Create the wildcard DNS file**

```conf
# Resolve all *.lab.local to the Pi's IP address
# Replace 192.168.1.100 with your Pi's actual LAN IP
address=/lab.local/192.168.1.100
```

Note: dnsmasq does not support environment variable substitution. The user must replace `192.168.1.100` with their actual Pi IP. Document this in `.env.example` and `CLAUDE.md`.

**Step 2: Commit**

```bash
git add pihole/etc-dnsmasq.d/02-lab-local.conf
git commit -m "feat: add wildcard DNS for *.lab.local resolution"
```

---

### Task 4: Update existing services with Traefik labels

**Files:**
- Modify: `docker-compose.yml`

**Step 1: Update Homepage service**

Remove the `ports` section and add Traefik labels + network:

```yaml
  homepage:
    image: ghcr.io/gethomepage/homepage:latest
    container_name: homepage
    volumes:
      - ./homepage/config:/app/config
      - /var/run/docker.sock:/var/run/docker.sock:ro
    environment:
      - TZ=${TZ:-Europe/Stockholm}
      - HOMEPAGE_VAR_HOST_URL=${HOST_URL:-http://localhost}
    restart: unless-stopped
    networks:
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.homepage.rule=Host(`homepage.lab.local`)"
      - "traefik.http.routers.homepage.entrypoints=web"
      - "traefik.http.services.homepage.loadbalancer.server.port=3000"
```

**Step 2: Update Portainer service**

Remove `ports`, add Traefik labels + network:

```yaml
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    volumes:
      - portainer-data:/data
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - TZ=${TZ:-Europe/Stockholm}
    restart: unless-stopped
    networks:
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.portainer.rule=Host(`portainer.lab.local`)"
      - "traefik.http.routers.portainer.entrypoints=web"
      - "traefik.http.services.portainer.loadbalancer.server.port=9000"
```

**Step 3: Update Uptime Kuma service**

Remove `ports`, add Traefik labels + network:

```yaml
  uptime-kuma:
    image: louislam/uptime-kuma:latest
    container_name: uptime-kuma
    volumes:
      - uptime-kuma-data:/app/data
    environment:
      - TZ=${TZ:-Europe/Stockholm}
    restart: unless-stopped
    networks:
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.uptime-kuma.rule=Host(`uptime.lab.local`)"
      - "traefik.http.routers.uptime-kuma.entrypoints=web"
      - "traefik.http.services.uptime-kuma.loadbalancer.server.port=3001"
```

**Step 4: Validate the complete compose file**

Run: `docker compose config --quiet`
Expected: No output (valid YAML)

**Step 5: Commit**

```bash
git add docker-compose.yml
git commit -m "refactor: route existing services through Traefik proxy"
```

---

### Task 5: Update .env.example and .gitignore

**Files:**
- Modify: `.env.example`
- Modify: `.gitignore`

**Step 1: Update .env.example**

Replace entire contents with:

```bash
# Niklas Lab — Environment Variables
# Copy to .env and customize

# Host URL (used in Homepage service links via HOMEPAGE_VAR_HOST_URL)
# Set to your Raspberry Pi's IP address
HOST_URL=http://192.168.1.100

# Timezone
TZ=Europe/Stockholm

# Pi-hole web UI password
PIHOLE_PASSWORD=changeme

# IMPORTANT: Also update pihole/etc-dnsmasq.d/02-lab-local.conf
# with your Pi's IP address for *.lab.local DNS resolution
```

**Step 2: Update .gitignore**

Add Pi-hole auto-generated data directory to `.gitignore`:

```gitignore
# Pi-hole auto-generated config (not tracked)
pihole/etc-pihole/
```

**Step 3: Commit**

```bash
git add .env.example .gitignore
git commit -m "chore: update env template and gitignore for Pi-hole"
```

---

### Task 6: Update Homepage configuration

**Files:**
- Modify: `homepage/config/services.yaml`
- Modify: `homepage/config/widgets.yaml`
- Modify: `homepage/config/settings.yaml`

**Step 1: Update services.yaml**

Replace entire contents with:

```yaml
- Infrastructure:
    - Traefik:
        icon: traefik
        href: http://traefik.lab.local
        description: Reverse proxy
        server: my-docker
        container: traefik

    - Pi-hole:
        icon: pi-hole
        href: http://pihole.lab.local
        description: DNS & ad-blocking
        server: my-docker
        container: pihole

    - Portainer:
        icon: portainer
        href: http://portainer.lab.local
        description: Container management
        server: my-docker
        container: portainer

    - Uptime Kuma:
        icon: uptime-kuma
        href: http://uptime.lab.local
        description: Service monitoring
        server: my-docker
        container: uptime-kuma
```

**Step 2: Update settings.yaml**

Update `columns` from 2 to 4 to accommodate the new service cards:

```yaml
title: Niklas Lab

theme: dark
color: slate

layout:
  Infrastructure:
    style: row
    columns: 4
  Bookmarks:
    style: row
    columns: 3
```

**Step 3: Update widgets.yaml**

Add Pi-hole stats widget below the existing widgets:

```yaml
- datetime:
    text_size: xl
    format:
      dateStyle: long
      timeStyle: short
      hour12: false

- resources:
    cpu: true
    memory: true
    disk: /

- pihole:
    url: http://pihole
```

Note: The Pi-hole widget may require an API key after first deployment. If stats don't show, add `key: <your-api-key>` under the pihole widget after retrieving it from the Pi-hole web UI.

**Step 4: Commit**

```bash
git add homepage/config/services.yaml homepage/config/widgets.yaml homepage/config/settings.yaml
git commit -m "feat: update Homepage dashboard for Traefik and Pi-hole"
```

---

### Task 7: Update CLAUDE.md

**Files:**
- Modify: `CLAUDE.md`

**Step 1: Update CLAUDE.md**

Replace entire contents with:

```markdown
# CLAUDE.md

Personal homelab running on Raspberry Pi 5 with Docker Compose. LAN-accessible services via Traefik reverse proxy.

## Quick Commands

\```bash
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
\```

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

\```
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
\```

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
\```
```

**Step 2: Commit**

```bash
git add CLAUDE.md
git commit -m "docs: update CLAUDE.md for Traefik and Pi-hole architecture"
```

---

### Task 8: Final validation

**Step 1: Validate complete docker-compose.yml**

Run: `docker compose config --quiet`
Expected: No output (valid YAML, all env vars resolve)

**Step 2: Review the full compose file**

Run: `docker compose config`
Expected: Full rendered YAML with all services, networks, volumes, labels correct

**Step 3: Verify file structure**

Run: `find . -not -path './.git/*' -not -path './.claude/*' | sort`
Expected: All new files present (pihole dirs, design doc, plan doc)

**Step 4: Final commit if any loose changes**

```bash
git status
# If clean, no action needed
```

---

## Post-Deploy Steps (manual, on the Pi)

These are NOT part of the automated plan — they require the physical Pi:

1. **Stop existing services:** `docker compose down`
2. **Pull new images:** `docker compose pull`
3. **Start everything:** `docker compose up -d`
4. **Check systemd-resolved:** If port 53 is in use, disable the stub listener:
   ```bash
   sudo sed -i 's/#DNSStubListener=yes/DNSStubListener=no/' /etc/systemd/resolved.conf
   sudo systemctl restart systemd-resolved
   ```
5. **Set router DHCP DNS** to the Pi's IP address
6. **Verify DNS:** `nslookup homepage.lab.local <pi-ip>` should return the Pi's IP
7. **Verify Traefik:** Open `http://homepage.lab.local` in browser
8. **Configure Pi-hole:** Open `http://pihole.lab.local`, log in, verify ad-blocking
