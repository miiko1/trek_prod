# trek_prod

[Trek](https://github.com/mauriceboe/trek) — self-hosted travel planner (trips, places, day
planning) at **trek.miikonet.net** (Caddy → `192.168.1.50:3000`). This is the **production**
stack; the `miikonet/trek` repo is the upstream fork / original test deployment (its container was
renamed `trek-test1` → production on 2026-12-20). Deployed as a Dockhand git stack on the Docker
host (192.168.1.50). A second copy is mirrored to an overseas VPS for travel use — see
[SG mirror](#operations--gotchas).

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `trek` | `mauriceboe/trek:latest` (`pull_policy: always`) | Node app, hardened container |

## Architecture

```
Caddy (trek.miikonet.net) ──> 192.168.1.50:${TREK_PORT:-3000} ──> trek:3000
                                                                   ├── /app/data    (trek_data: SQLite DB, state)
                                                                   └── /app/uploads (trek_uploads: images)
```

Single hardened container: read-only rootfs, all writable state in the two named volumes. Also
exposes an OAuth 2.1 API (used by MCP clients) with dynamic client registration.

### Hardening

- `read_only: true` root filesystem, `tmpfs /tmp` (noexec, 128m)
- `cap_drop: ALL` + minimal adds: `CHOWN`, `SETUID`, `SETGID`, `KILL`
- `no-new-privileges:true`, `pids_limit: 256`, `stop_grace_period: 30s`
- Healthcheck: `wget -qO- http://localhost:${PORT:-3000}/api/health` (start_period 15s)
- Log rotation: json-file 10m × 3

### Ports

- `${TREK_BIND:-0.0.0.0}:${TREK_PORT:-3000}:3000`

### Volumes

| Volume | Mount | Notes |
| --- | --- | --- |
| `trek_data` | `/app/data` | SQLite DB, app state |
| `trek_uploads` | `/app/uploads` | uploaded images |

### Environment

Stored in Dockhand's encrypted env store (no committed `.env` — see `.env.example`):

- `ENCRYPTION_KEY` (**required**, `:?` — generate with `openssl rand -hex 32`) — encrypts stored
  secrets/tokens
- `ADMIN_EMAIL`, `ADMIN_PASSWORD` — bootstrap admin account

Optional (compose defaults): `TREK_PORT` (3000), `TREK_BIND` (0.0.0.0), `TZ` (UTC),
`LOG_LEVEL` (info), `ALLOWED_ORIGINS`, `FORCE_HTTPS` (false), `TRUST_PROXY` (1).

## Prerequisites

- Docker Engine + Compose v2; ~512 MB RAM, tiny disk footprint (SQLite).
- Reverse proxy with TLS (Caddy here); behind a proxy keep `TRUST_PROXY=1` so client IPs/scheme
  are correct.
- Nothing else — no external DB.

## Setup from scratch

### 1. Directory layout

```
trek_prod/
├── compose.yaml      # the stack (committed)
└── .env              # ENCRYPTION_KEY, ADMIN_* — not committed
```

### 2. Configure `.env`

```bash
cp .env.example .env
echo "ENCRYPTION_KEY=$(openssl rand -hex 32)" >> .env   # or edit in place
```

| Variable | Required | Purpose | Example | Generate with |
| --- | --- | --- | --- | --- |
| `ENCRYPTION_KEY` | yes | encrypts stored secrets/tokens | 64 hex chars | `openssl rand -hex 32` |
| `ADMIN_EMAIL` | yes | bootstrap admin email | `admin@example.com` | — |
| `ADMIN_PASSWORD` | yes | bootstrap admin password | strong string | `openssl rand -base64 18` |
| `TREK_BIND` | no | bind address | `0.0.0.0` | — |
| `TREK_PORT` | no | host port | `3000` | — |
| `TZ` | no | timezone | `Australia/Perth` | — |
| `LOG_LEVEL` | no | log verbosity | `info` | — |
| `ALLOWED_ORIGINS` | no | CORS allowlist | empty = same-origin | — |
| `FORCE_HTTPS` | no | force https redirects | `false` | — |
| `TRUST_PROXY` | no | trust X-Forwarded-* | `1` | — |

### 3. compose.yaml

```yaml
name: trek
x-default-logging: &default-logging
  driver: local
  options:
    max-size: "10m"
    max-file: "3"
services:
  trek:
    image: mauriceboe/trek:latest
    pull_policy: always
    restart: unless-stopped
    read_only: true
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - SETUID
      - SETGID
      - KILL
    tmpfs:
      - /tmp:noexec,nosuid,size=128m
    ports:
      - "${TREK_BIND:-0.0.0.0}:${TREK_PORT:-3000}:3000"
    environment:
      NODE_ENV: production
      PORT: 3000
      ENCRYPTION_KEY: ${ENCRYPTION_KEY:?Generate one with openssl rand -hex 32 and set ENCRYPTION_KEY in .env}
      TZ: ${TZ:-UTC}
      LOG_LEVEL: ${LOG_LEVEL:-info}
      ALLOWED_ORIGINS: ${ALLOWED_ORIGINS:-}
      FORCE_HTTPS: ${FORCE_HTTPS:-false}
      TRUST_PROXY: ${TRUST_PROXY:-1}
      ADMIN_EMAIL: $ADMIN_EMAIL
      ADMIN_PASSWORD: $ADMIN_PASSWORD
    volumes:
      - trek_data:/app/data
      - trek_uploads:/app/uploads
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://localhost:$${PORT:-3000}/api/health || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 15s
    pids_limit: 256
    stop_grace_period: 30s
    logging: *default-logging
volumes:
  trek_data:
  trek_uploads:
```

### 4. Validate and start

```bash
docker compose config
docker compose up -d
docker compose logs -f trek
```

## Usage

- **Web UI**: `https://trek.miikonet.net` — log in with the bootstrap admin (`ADMIN_EMAIL`/
  `ADMIN_PASSWORD`), create trips, add places (OSM-powered search), assign them to days.
- **API**: REST under `/api` plus OAuth 2.1 for programmatic/MCP access. Verified live:

```bash
BASE=https://trek.miikonet.net
curl -s "$BASE/api/health"                    # {"status":"ok"} — no auth
curl -s "$BASE/.well-known/oauth-authorization-server"   # OAuth metadata
# authenticated endpoints need a Bearer token:
curl -s -H "Authorization: Bearer $TOKEN" "$BASE/api/trips"
# 401 without: {"error":"Access token required","code":"AUTH_REQUIRED"}
```

- **OAuth/MCP**: authorization code + PKCE (S256), dynamic client registration at
  `/oauth/register`, token endpoint `/oauth/token`. Tokens last 1h; refresh cannot add scopes.
  (This homelab's MCP client: `opencode`, listener `localhost:39320`.)
- **Day-2 ops**:

```bash
docker compose stop && docker compose start
docker compose pull && docker compose up -d   # upgrade (pull_policy: always re-pulls anyway)
docker compose logs -f trek
```

## Healthchecks & troubleshooting

- **Probe**: `wget -qO- http://localhost:$PORT/api/health` (interval 30s, start_period 15s).
- **Container restart-looping**: usually a bad `ENCRYPTION_KEY` (must be valid hex; changing it
  breaks previously stored encrypted data) — check `docker compose logs trek`.
- **Site 502s**: `trek.miikonet.net` → `192.168.1.50:3000` via Caddy; check the Caddy upstream
  first (it was dead at the old `192.168.1.53:3000` before the 2026-12-20 fix).
- **OAuth issuer says localhost**: the OAuth metadata reports the container's view
  (`http://localhost:3000`); behind the proxy set `FORCE_HTTPS=true`/`TRUST_PROXY=1` and use the
  public URL when registering clients.

## Operations & gotchas

- **Rename history (2026-12-20)**: renamed from `trek-test1`; old DB/dir backed up to
  `192.168.1.50:/home/<user>/backups/trek-rename-20261220`.
- **DNS**: `trek.miikonet.net` → `192.168.1.50:3000` via Caddy (was dead at `192.168.1.53:3000`
  before the fix — if the site 502s, check the Caddy upstream first).
- **Backups**: `trek_data` holds the whole SQLite database — snapshot the named volume before
  upgrades; `trek_uploads` holds user images:

```bash
docker run --rm -v trek_trek_data:/data -v $PWD:/backup alpine tar czf /backup/trek-data.tgz -C /data .
```

- **Restore**: stop, wipe/recreate the volume, untar, start.
- **SG mirror (Thailand trip)**: this stack is mirrored to the HostHatch Singapore VPS
  (`167.104.103.222`, `/opt/trek`: same app pinned by digest, bound to 127.0.0.1:3000 behind
  Caddy with a Let's Encrypt DNS-01 cert) so the planner stays reachable from abroad; volumes are
  restored from the home backup. `ENCRYPTION_KEY` **must match on both ends** (the DB and uploads
  are encrypted with it), and the two instances diverge while both are live — sync is manual via
  `bin/trek-mirror.sh` in the `homelab-infra` repo (pull pre-trip, push post-trip). During the
  trip the public `trek.miikonet.net` A record is flipped to the VPS (DNS-only) and reverted
  afterwards; home stays on `192.168.1.50:3000` regardless. Runbook: `docs/trek-sg-mirror.md` in
  `homelab-infra`.
- **Deploy here**: Dockhand git stack; secrets live in the Dockhand encrypted env store.