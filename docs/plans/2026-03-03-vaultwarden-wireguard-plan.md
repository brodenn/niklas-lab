# Vaultwarden + WireGuard Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add Vaultwarden password manager and WireGuard VPN to the homelab, following the existing Traefik + proxy network pattern.

**Architecture:** Vaultwarden routes through Traefik at `vault.lab.local` (HTTP). WireGuard exposes UDP port 51820 directly (bypasses Traefik). Both join the proxy network. WireGuard peers use Pi-hole for DNS.

**Tech Stack:** Docker Compose, Vaultwarden, linuxserver/wireguard

**Design doc:** `docs/plans/2026-03-03-vaultwarden-wireguard-design.md`

---

### Task 1: Add Vaultwarden service to docker-compose.yml

**Files:**
- Modify: `docker-compose.yml`

**Step 1: Add Vaultwarden service block**

Add after the `uptime-kuma` service (before the `volumes:` section) in `docker-compose.yml`:

```yaml
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    restart: unless-stopped
    volumes:
      - vaultwarden-data:/data
    environment:
      - TZ=${TZ:-Europe/Stockholm}
      - SIGNUPS_ALLOWED=true
    networks:
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.vaultwarden.rule=Host(`vault.lab.local`)"
      - "traefik.http.routers.vaultwarden.entrypoints=web"
      - "traefik.http.services.vaultwarden.loadbalancer.server.port=80"
```

Also add `vaultwarden-data:` to the `volumes:` section (alongside existing volumes).

**Step 2: Validate syntax**

Run: `docker compose config --quiet`
Expected: No errors

**Step 3: Commit**

```bash
git add docker-compose.yml
git commit -m "feat: add Vaultwarden password manager service"
```

---

### Task 2: Add WireGuard service to docker-compose.yml

**Files:**
- Modify: `docker-compose.yml`

**Step 1: Add WireGuard service block**

Add after the `vaultwarden` service in `docker-compose.yml`:

```yaml
  wireguard:
    image: lscr.io/linuxserver/wireguard:latest
    container_name: wireguard
    restart: unless-stopped
    cap_add:
      - NET_ADMIN
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=${TZ:-Europe/Stockholm}
      - SERVERURL=auto
      - SERVERPORT=51820
      - PEERS=phone,laptop
      - PEERDNS=192.168.1.100
      - INTERNAL_SUBNET=10.13.13.0
      - ALLOWEDIPS=0.0.0.0/0
      - LOG_CONFS=true
    volumes:
      - ./wireguard/config:/config
    ports:
      - "51820:51820/udp"
    sysctls:
      - net.ipv4.conf.all.src_valid_mark=1
    networks:
      - proxy
```

Note: `PEERDNS=192.168.1.100` should match the Pi's LAN IP (same IP as in `pihole/etc-dnsmasq.d/02-lab-local.conf`). WireGuard has NO Traefik labels — it's UDP, not HTTP.

**Step 2: Create WireGuard config directory**

Run: `mkdir -p wireguard/config`

**Step 3: Validate syntax**

Run: `docker compose config --quiet`
Expected: No errors

**Step 4: Commit**

```bash
git add docker-compose.yml
git commit -m "feat: add WireGuard VPN service"
```

---

### Task 3: Update .gitignore

**Files:**
- Modify: `.gitignore`

**Step 1: Add WireGuard config to .gitignore**

Append to the end of `.gitignore`:

```gitignore
# WireGuard keys and peer configs (contains private keys)
wireguard/config/
```

**Step 2: Commit**

```bash
git add .gitignore
git commit -m "chore: gitignore WireGuard config (contains private keys)"
```

---

### Task 4: Update Homepage dashboard

**Files:**
- Modify: `homepage/config/services.yaml`
- Modify: `homepage/config/settings.yaml`

**Step 1: Add Vaultwarden to services.yaml**

Add a new `Applications` group after the `Infrastructure` group in `homepage/config/services.yaml`:

```yaml
- Applications:
    - Vaultwarden:
        icon: vaultwarden
        href: http://vault.lab.local
        description: Password manager
        server: my-docker
        container: vaultwarden
```

**Step 2: Add Applications layout to settings.yaml**

Add an `Applications` layout section in `homepage/config/settings.yaml`:

```yaml
title: Niklas Lab

theme: dark
color: slate

layout:
  Infrastructure:
    style: row
    columns: 4
  Applications:
    style: row
    columns: 2
  Bookmarks:
    style: row
    columns: 3
```

**Step 3: Commit**

```bash
git add homepage/config/services.yaml homepage/config/settings.yaml
git commit -m "feat: add Vaultwarden to Homepage dashboard"
```

---

### Task 5: Update CLAUDE.md

**Files:**
- Modify: `CLAUDE.md`

**Step 1: Update the Services table**

Add two rows to the services table (after Uptime Kuma):

```markdown
| Vaultwarden | `http://vault.lab.local` | Password manager |
| WireGuard | UDP `:51820` (no web UI) | VPN remote access |
```

**Step 2: Update the Architecture tree**

Add the wireguard directory to the tree:

```
├── wireguard/
│   └── config/                   # WireGuard keys + peer configs (gitignored)
```

**Step 3: Update the Networking section**

Add a bullet:

```markdown
- **WireGuard** listens on UDP port 51820 (bypasses Traefik — not HTTP)
```

**Step 4: Update the Data Persistence section**

Add:

```markdown
- **Vaultwarden**: Docker named volume `vaultwarden-data`
- **WireGuard**: Bind mount `wireguard/config/` (gitignored — contains private keys)
```

**Step 5: Commit**

```bash
git add CLAUDE.md
git commit -m "docs: update CLAUDE.md for Vaultwarden and WireGuard"
```

---

### Task 6: Final validation

**Step 1: Validate complete docker-compose.yml**

Run: `docker compose config --quiet`
Expected: No errors

**Step 2: Review the full compose file**

Run: `docker compose config`
Expected: All 7 services present (traefik, pihole, homepage, portainer, uptime-kuma, vaultwarden, wireguard)

**Step 3: Verify file structure**

Run: `find . -not -path './.git/*' -not -path './.claude/*' -not -path './pihole/etc-pihole/*' | sort`
Expected: All new files/dirs present

**Step 4: Check git status is clean**

Run: `git status`
Expected: Clean working tree

---

## Post-Deploy Steps (manual, on the Pi)

1. `docker compose pull` — pull new images
2. `docker compose up -d` — start Vaultwarden + WireGuard
3. Open `http://vault.lab.local` — create your account
4. Set `SIGNUPS_ALLOWED=false` in docker-compose.yml after creating your account, then `docker compose up -d --force-recreate vaultwarden`
5. Check WireGuard peer configs: `ls wireguard/config/peer_phone/` — should contain `peer_phone.conf` and a QR code PNG
6. Scan QR code with WireGuard mobile app, or copy `.conf` to laptop
7. Update `PEERDNS` in docker-compose.yml if your Pi's IP differs from `192.168.1.100`
8. When you get DDNS: update `SERVERURL=auto` to your DDNS hostname, recreate WireGuard, redistribute peer configs
