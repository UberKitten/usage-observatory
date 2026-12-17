# Usage Observatory

A private, self-hosted observatory for **OpenAI Codex subscription usage**. It samples the Codex allowance windows exposed to ChatGPT OAuth clients, stores normalized observations in SQLite indefinitely, tracks resets and gaps, and projects whether the weekly allowance is trending over or under pace.

Tracks Codex's shared agentic allowance—separate from general ChatGPT message/tool limits and OpenAI API organization usage.

## Features

- Regular Codex allowance at a glance; additional meters appear in history when nonzero
- Remaining/consumed percentage and countdown to each allowance-window reset
- Historical observations, confirmed resets, collection gaps, and uncertainty labels
- Recent local consumption velocity plus a cycle-to-date weekly projection
- Collector freshness (`stale`, `auth_failed`, offline) and last successful observation
- Available saved Codex resets sorted by expiry, with confirmed manual redemption, optional expiry-salvage auto-redemption, and durable audit
- Optional per-browser Web Push alerts for usage transitions, remaining thresholds, resets, and auto-redemption outcomes
- Responsive, reduced-motion-aware space UI

## Architecture

One Bun process serves the UI and API, runs the collector (every 300 seconds by default), pushes committed outcomes to browsers over a same-origin WebSocket, dispatches optional Web Push alerts, and writes normalized observations to one SQLite database. There is no Redis, external database, or queue. Browsers refetch immediately on pushed outcomes or reconnect, with a 60-second fallback poll.

Live mode uses a dedicated OAuth device grant created for this app and rotated atomically on disk—separate from `~/.codex/auth.json` or OMP credentials. Because the observatory holds private account metadata, put the UI and API behind an authenticated reverse proxy such as Pomerium. The default Compose file binds only to `127.0.0.1`.

See [docs/internals.md](docs/internals.md) for authentication boundary details, collector retry behavior, browser-alert semantics, the saved-reset redemption algorithm, data semantics, and upstream endpoints.

## Run locally

Requires Bun 1.2 or newer.

```sh
mkdir -p data
USAGE_SOURCE_MODE=command \
USAGE_COMMAND='omp usage --json' \
DB_PATH="$PWD/data/usage.sqlite" \
PORT=3000 \
bun run src/server.ts
```

Open `http://127.0.0.1:3000`. Command mode is intended for local review on a trusted workstation—do not expose it to a network.

To run against a labeled fixture without contacting an account:

```sh
USAGE_SOURCE_MODE=fixture FIXTURE_PATH=/absolute/path/to/fixture.json \
DB_PATH="$PWD/data/fixture.sqlite" bun run src/server.ts
```

## Run with Docker Compose

1. Copy `.env.example` to `.env`.
2. Create the persistent directory owned by the container user: `mkdir -p data && chmod 0700 data && chown 1000:1000 data`.
3. Pull the published image: `docker compose pull`.
4. Create an app-owned OAuth grant: `docker compose run --rm usage-observatory bun run auth:login -- /data/oauth.json`. Open the printed verification URL, enter the device code, and approve the intended account.
5. Optional: generate a VAPID key file for Web Push with `docker compose run --rm --no-deps usage-observatory bun run push:keygen -- /data/vapid.json mailto:operator@example.com`, then set `VAPID_FILE=/data/vapid.json` in `.env`.
6. Keep `AUTO_REDEEM=false` while verifying initial collection, then run `docker compose up -d`.
7. Verify `http://127.0.0.1:3000/api/health`, then put the UI and API behind an authenticated reverse proxy such as Pomerium.

Back up the bind-mounted `data` directory using a SQLite-aware snapshot or while the container is stopped, preserving mode `0600` on `oauth.json` and `vapid.json`.

## Configuration

| Variable | Default | Purpose |
|---|---:|---|
| `PORT` | `3000` | HTTP listener port |
| `DB_PATH` | `/data/usage.sqlite` | SQLite database path |
| `COLLECT_INTERVAL_SECONDS` | `300` | Normal collection cadence |
| `STALE_AFTER_SECONDS` | `900` | Age after which the UI marks data stale |
| `USAGE_SOURCE_MODE` | `command` | `live`, `command`, or `fixture` |
| `USAGE_OAUTH_FILE` | — | App-owned OAuth credential JSON for `live` mode (rotated atomically) |
| `CODEX_OAUTH_ISSUER` | `https://auth.openai.com` | OAuth issuer (override for testing only) |
| `CODEX_OAUTH_CLIENT_ID` | official Codex public client | OAuth public client ID |
| `USAGE_TOKEN_FILE` | — | Legacy non-refreshing access-token path |
| `USAGE_ACCOUNT_ID_FILE` | — | Optional legacy `ChatGPT-Account-Id` header value |
| `USAGE_COMMAND` | `omp usage --json` | Local command used in `command` mode |
| `FIXTURE_PATH` | — | Absolute fixture path used in `fixture` mode |
| `ADMIN_TOKEN` | unset | Bearer token for `POST /api/admin/collect`; unset disables it |
| `VAPID_FILE` | unset | Optional `0600` JSON VAPID key file; unset disables Web Push |
| `AUTO_REDEEM` | `false` | Enable automatic expiry-salvage redemption |
| `AUTO_REDEEM_HORIZON_HOURS` | `1` | Attempt auto-redemption when a credit is within this many hours of expiry |

## Browser alerts

Alerts are optional and configured per browser from the **Alerts** control (**Over budget** is selected by default). On iOS/iPadOS 16.4+, add the site to the Home Screen first and enable alerts from the installed web app. See [docs/internals.md#browser-alerts](docs/internals.md#browser-alerts) for threshold options, baseline behavior, and retry rules.

## API

- `GET /api/health` — process, database, and collector state
- `GET /api/dashboard` — latest normalized state, pace, saved resets, and summary counts
- `GET /api/history?range=24h|7d|30d|90d|all` — chart points and reset/gap events
- `GET /api/live` (WebSocket) — same-origin committed-collection notifications
- `POST /api/admin/collect` — optional token-protected immediate collection
- `GET /api/push/config` — whether Web Push is enabled and its public VAPID key
- `POST /api/push/subscriptions` — same-origin opt-in/update for a browser push subscription
- `DELETE /api/push/subscriptions` — same-origin opt-out for a browser push subscription
- `POST /api/reset-credits/redeem` — same-origin confirmed manual redemption of the earliest-expiring credit

All API responses send `Cache-Control: no-store`.

## License

MIT. See [LICENSE](LICENSE).
