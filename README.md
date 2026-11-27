# BUZZER V2 — Cloud Edition (GitHub Pages + API)

This package keeps the original neon BUZZER V2 HTML as `original_buzzer_v2.html` for reference and includes a cloud-connected frontend plus a FastAPI/PostgreSQL/Redis backend. The new frontend retains the dark neon/Orbitron look and includes admin login, competition creation, team creation/management, join approvals, buzzer controls, team-level buzzer order, leaderboard and CSV export.

## Important architecture note

GitHub Pages is static hosting only. It serves `frontend/index.html`; it does **not** run Python, PostgreSQL, Redis, authentication, or real-time server code. Deploy `backend/` separately on a Python container host and provision managed PostgreSQL + Redis. The backend URL must be HTTPS in production. WebSocket URL must be WSS.

The 1,000 concurrent-user figure is a **design target, not a tested capacity guarantee**. The default API process uses a SQLAlchemy pool of 15 + 15 overflow connections; with two Uvicorn workers that is up to roughly 60 database connections, so provision a PostgreSQL plan that can support this plus admin/maintenance connections. Redis Pub/Sub connection pool is configured for up to 1,500 connections per worker; confirm the managed Redis plan supports the actual connection count. Run the included Locust test with 1,000 distinct approved player JWTs in `loadtest/player_tokens.txt` against the actual deployed plan, database and Redis. Set `PLAYER_TOKENS_FILE=player_tokens.txt`; set `ENABLE_BUZZ_LOAD=1` only when testing an active question. Size connection pools, CPU/RAM, database max connections and Redis limits from measured results. Use a load balancer/reverse proxy with WebSocket support and suitable idle timeouts.

## Included features

- Admin sign-in (credentials are configured by environment variables; no default demo login in production)
- Create competition, group code and join password
- Team join request and admin approval
- Four-member maximum per team
- Start, lock, reset and advance buzzer question
- One accepted buzz per team per question
- Atomic server-side buzz ordering using a PostgreSQL row lock and unique constraint
- Public real-time events contain team-level information only; a separate Redis channel sends member identity only to admins and that member's team; the HTTP response also returns the caller's own member name
- Team add/eliminate/reinstate/remove
- Score and leaderboard API; leaderboard CSV export in frontend
- Redis Pub/Sub WebSocket notifications
- Original uploaded HTML retained as `original_buzzer_v2.html`

## Local run (Windows PowerShell)

1. Install Docker Desktop.
2. Copy `backend/.env.example` to `backend/.env`.
3. Edit `backend/.env`: set a strong `JWT_SECRET`, a strong `ADMIN_PASSWORD`, and database/Redis URLs matching `docker-compose.yml`:
   - `DATABASE_URL=postgresql+asyncpg://buzzer:local-change-me@postgres:5432/buzzer`
   - `REDIS_URL=redis://redis:6379/0`
   - `CORS_ORIGINS=http://localhost:5500,http://127.0.0.1:5500`
4. From this project root run: `docker compose up --build`.
5. In another terminal run: `cd frontend` then `python -m http.server 5500`.
6. Open `http://localhost:5500`.
7. Admin login uses the `ADMIN_USERNAME` and `ADMIN_PASSWORD` values in `backend/.env`.

If Python is not installed on your Windows machine, install Python 3.12+ or use Docker for the backend and any simple static file server for frontend.

## GitHub Pages deployment

1. Create a GitHub repository and upload the **contents** of this folder.
2. Deploy the backend and provision PostgreSQL + Redis first.
3. In `frontend/config.js`, set `API_BASE_URL` to your backend HTTPS origin and `WS_BASE_URL` to the same host with `wss://`.
4. In backend environment variables, set `CORS_ORIGINS` to your exact GitHub Pages origin, e.g. `https://YOURNAME.github.io` (include repository path only in the page URL, not the origin).
5. Push to branch `main`. The included GitHub Actions workflow publishes `frontend/index.html` and `frontend/config.js` to Pages.
6. In GitHub repository Settings → Pages, select GitHub Actions as the source if prompted.

Never put database passwords, JWT secrets, Redis credentials or admin password in `frontend/config.js` or any GitHub-tracked file. The frontend config contains only public service URLs.

## Production checklist before public event

- Use managed PostgreSQL with automated backups and point-in-time recovery.
- Use managed Redis with TLS and authentication.
- Set strong unique `JWT_SECRET`, `ADMIN_PASSWORD`; rotate them securely.
- Restrict CORS to the exact deployed frontend origin.
- Put API behind HTTPS/WSS reverse proxy; configure rate limits and request size limits.
- Add monitoring, logs, alerts, backup restore drill and incident plan.
- Run load tests with 1,000 authenticated, distinct player sessions and simultaneous buzz bursts. Do not test with one shared token and assume that proves 1,000 unique clients.
- Confirm your provider's WebSocket connection, CPU, memory, database connection and Redis limits.

## API docs

When backend is running: `http://localhost:8000/docs`.

## Current implementation limits (read before event)

- The uploaded original file is preserved, but the cloud frontend is a new connected client rather than a line-by-line conversion of every legacy screen. The cloud edition currently implements the listed features above; legacy settings, multi-admin management, full activity-history UI, question text editor and all original visual subviews are not yet ported.
- Join requests use a high-entropy UUID request ID as the status lookup handle. Treat it as private; do not share it.
- Member-specific audit/history endpoints and admin identity management need additional role-scoped APIs before a public production launch.
- `Base.metadata.create_all()` is used for first-start convenience. For long-term production schema changes, add and run Alembic migrations before upgrading.
- The current WebSocket handler streams public event payloads. It does not send member names to other teams. Keep this separation when adding future event types.
- This is a deployment-ready starter requiring environment configuration, provider provisioning, security review and load testing; it is not a claim of completed independent penetration testing or a verified 1,000-user benchmark.
