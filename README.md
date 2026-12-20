# trek_prod

[Trek](https://github.com/mauriceboe/trek) — self-hosted travel planner (trips, places, day
planning) at **trek.miikonet.net** (Caddy → `192.168.1.50:3000`). This is the **production**
stack; the `miikonet/trek` repo is the original/test deployment. Deployed as a Dockhand git stack
on the Docker host (192.168.1.50).

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `trek` | `mauriceboe/trek:latest` (`pull_policy: always`) | Node app, hardened container |

## Hardening

- `read_only: true` root filesystem, `tmpfs /tmp` (noexec, 128m)
- `cap_drop: ALL` + minimal adds: `CHOWN`, `SETUID`, `SETGID`, `KILL`
- `no-new-privileges:true`, `pids_limit: 256`, `stop_grace_period: 30s`
- Healthcheck: `wget -qO- http://localhost:${PORT:-3000}/api/health` (start_period 15s)
- Log rotation: json-file 10m × 3

## Ports

- `${TREK_BIND:-0.0.0.0}:${TREK_PORT:-3000}:3000`

## Volumes

| Volume | Mount | Notes |
| --- | --- | --- |
| `trek_data` | `/app/data` | SQLite DB, app state |
| `trek_uploads` | `/app/uploads` | uploaded images |

## Environment

Stored in Dockhand's encrypted env store (no committed `.env`):

- `ENCRYPTION_KEY` (**required**, `:?` — generate with `openssl rand -hex 32`) — encrypts stored
  secrets/tokens
- `ADMIN_EMAIL`, `ADMIN_PASSWORD` — bootstrap admin account

Optional (compose defaults): `TREK_PORT` (3000), `TREK_BIND` (0.0.0.0), `TZ` (UTC),
`LOG_LEVEL` (info), `ALLOWED_ORIGINS`, `FORCE_HTTPS` (false), `TRUST_PROXY` (1).

## Deploy

```bash
docker compose up -d
```

Or via Dockhand as a git stack; secrets live in the Dockhand encrypted env store.

## Operations & gotchas

- **Rename history (2026-12-20)**: renamed from `trek-test1`; old DB/dir backed up to
  `192.168.1.50:/home/<user>/backups/trek-rename-20261220`.
- **DNS**: `trek.miikonet.net` → `192.168.1.50:3000` via Caddy (was dead at `192.168.1.53:3000`
  before the fix — if the site 502s, check the Caddy upstream first).
- **Backups**: `trek_data` holds the whole database — snapshot the named volume before upgrades;
  `trek_uploads` holds user images.
- **MCP/OAuth**: Trek exposes an OAuth API (client `opencode`, PKCE S256, listener
  `localhost:39320`); tokens last 1h and refresh cannot add scopes.