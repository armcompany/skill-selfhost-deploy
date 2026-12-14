---
name: selfhost-deploy
description: Host-agnostic workflow for planning, deploying, or diagnosing self-hosted Docker/Compose services across macOS with Colima, Linux VPS, and bare metal. Use for access, persistence, HTTPS, rollback, deploy-on-push, or reboot recovery; detect the actual host tools and avoid assuming vendors or infrastructure.
---

# selfhost-deploy

## Core principle

> **Deploy is not complete until the application survives a host restart without manual intervention.**

Everything else in this skill — persistence, security, health checks, auto-start, reboot recovery, rollback — exists to make that sentence true. A deploy that only works until the next reboot, power loss, or crash is an unfinished deploy, regardless of how well it runs right now.

## Goal

Deploy projects repeatably and safely on self-hosted infrastructure, in a way that generalizes across hosts:

- macOS with Colima + Docker, Linux VPS/bare metal with Docker, or other container runtimes;
- multiple projects on the same host;
- web frontend + API + database/cache/telemetry;
- local access, private via a Tailnet/VPN, or public via a domain.

The skill must **investigate before changing**. Never assume variable names, ports, database, framework, repository layout, migrations strategy, init system, or which infrastructure tools (if any) are already installed.

### Capabilities, not fixed requirements

Tools like **Cloudflare Tunnel, Tailscale, Caddy/Nginx/Traefik, Colima, systemd, launchd** are examples of capabilities this skill knows how to detect, use, and preserve — they are not requirements the skill imposes. On any given host:

- a **container runtime** may or may not be present, and may or may not auto-start (Docker Engine, Colima, Podman, containerd);
- an **init/service manager** is whatever the OS provides (systemd on Linux, launchd on macOS) — never assume one exists where it doesn't;
- a **reverse proxy or tunnel** for public access may be Cloudflare Tunnel, Caddy, Nginx, Traefik, a cloud load balancer, none of these, or something else entirely;
- a **private network layer** may be Tailscale, WireGuard, a VPN, plain SSH, or nothing at all.

Detect what's actually there (Phase 1, Phase 14.0), work with it, and only propose adding a capability when the user's requirements call for it. Do not hard-code a specific vendor's CLI/workflow into the general methodology — concrete tool names, tunnel identifiers, domains, and ports belong in the task instructions for a specific server, not in this skill's logic.

## Start here

1. Identify whether the request is planning, diagnosis, a prepared-file change, or a live deployment.
2. Audit the host and application before proposing ports, containers, or configuration.
3. Present an exposure choice whenever it changes who can access the service.
4. Apply only the approved plan; validate the running stack, persistence, and the chosen access route.

The remaining sections are an operational reference. Read the phase that matches the current decision instead of treating every command as a required runbook.

---

## Mandatory principles

1. **Do not take down existing services.**
   - Before creating containers, proxies, or ports, audit the host.
   - Do not run `docker compose down`, `docker-compose down`, `kill`, `pkill`, `rm`, `down -v`, or remove another project's volumes without explicit authorization.

2. **Do not invent configuration.**
   - Find out how the application actually reads configuration.
   - Look for `DATABASE_URL`, `DB_HOST`, `ConfigService`, Prisma, TypeORM, Sequelize, Redis, Vite envs, etc.

3. **Separate the three network contexts.**
   - Container → container: Docker service name, e.g. `postgres:5432`.
   - Host → container: `localhost:<published-port>`.
   - Other device → host: Tailscale IP/hostname, public IP, or domain.

4. **Databases and caches stay private by default.**
   - Do not publish PostgreSQL, Redis, Timescale, etc. on the host unless there is a real need.

5. **Persistence is mandatory for data.**
   - Databases, persistent Redis, uploads, and other data need proper volumes/bind mounts.

6. **Production does not depend on `synchronize=true`.**
   - Prefer migrations.
   - `synchronize` may only be offered as a temporary bootstrap for a brand-new, empty database, with an explicit warning.

7. **Secrets never go to Git.**
   - Keep backend/Compose secrets in an ignored private env file (for example `.env.production.private`) or a secret manager.
   - Frontend `.env.production` may contain public `VITE_*` values only; Vite embeds them in the browser bundle.
   - Ensure the private file is covered by `.gitignore`.

8. **Vite frontend is build-time.**
   - Changing any `VITE_*` requires a rebuild.
   - Do not use `localhost` as the API URL when the frontend will be opened from another device.

9. **HTTPS and the API should preferably share an origin.**
   - Prefer `/api` behind a reverse proxy over different URLs/ports.
   - Avoid mixed content and reduce CORS.

10. **Every deployment ends with validation.**
    - containers;
    - health endpoint;
    - database;
    - frontend;
    - frontend → API;
    - persistence;
    - restart;
    - chosen external access.

11. **The core principle applies to every deploy on a persistent host.**
    - Persistence, auto-start after reboot/power loss, health checks, dependency ordering, external access, and a documented rollback are part of "done," not optional extras.
    - Never declare success solely from `up -d --build`; the full stack must also come back on its own after the host restarts, with no Terminal, `nohup`, `screen`, or `tmux` involved. See Phase 14.

---

# Operational flow

## Phase 0 — Determine the target

Identify:

- project/repository;
- destination host;
- operating system and architecture;
- whether other projects are already running;
- whether the user wants to prepare files only or actually run the deploy.

If the user has not chosen the exposure level, present:

**Option A — Local**
- access only on the host.

**Option B — Private via Tailscale HTTP**
- fast for a team/staging.

**Option C — Private via Tailscale HTTPS**
- Tailscale Serve and `*.ts.net` hostname.

**Option D — Public with domain + HTTPS**
- central reverse proxy, DNS, and TLS.

Do not silently pick an option when it changes exposure or security.

---

## Phase 1 — Host audit

Before choosing ports:

```bash
docker ps
docker ps -a
sudo lsof -nP -iTCP -sTCP:LISTEN
```

On macOS + Colima:

```bash
colima status
docker --version
docker-compose --version || docker compose version
```

If needed, identify processes:

```bash
ps -p PID -o pid,ppid,command
lsof -a -p PID -d cwd
```

Record:

- occupied ports;
- existing containers;
- already-used names;
- existing reverse proxies;
- Tailscale;
- relevant host resources.

Do not modify services just because they look conflicting. First pick another port or present the decision.

---

## Phase 2 — Project audit

Inspect before writing Compose.

Priority files:

```text
package.json
package-lock.json / pnpm-lock.yaml / yarn.lock
Dockerfile*
docker-compose*.yml
.env*
src/**/configuration*
src/**/database*
prisma/schema.prisma
vite.config.*
next.config.*
README*
```

Find out:

- frontend and framework;
- backend and framework;
- build command;
- runtime command;
- internal port;
- health endpoint;
- database;
- cache;
- queues;
- storage;
- WebSockets;
- external services;
- migrations;
- required variables.

For NestJS/TypeORM, look for:

```bash
grep -R "TypeOrmModule\|DATABASE_URL\|DB_HOST\|ConfigService\|config.get" src --include="*.ts"
```

For envs:

```bash
grep -R "process.env" src --include="*.ts"
```

For Vite:

```bash
grep -R "VITE_" . --exclude-dir=node_modules --exclude-dir=dist
```

Do not assume `DATABASE_HOST` exists if the project uses `DATABASE_URL`.

---

## Phase 3 — Choose architecture

## Option A — Simple application

```text
frontend or API
└── container
```

## Option B — Frontend + API

```text
frontend
API
```

## Option C — Common stack

```text
frontend
API
PostgreSQL/PostGIS
Redis
```

## Option D — Stack with telemetry

```text
frontend
API
PostgreSQL/PostGIS
Redis
TimescaleDB
```

## Option E — External dependencies

Keep database/cache/storage managed externally when the project already depends on them and migrating was not requested.

---

## Phase 4 — Database strategy

Present the applicable option.

## A. New database with migrations

Preferred.

```text
models/entities
→ migrations
→ database
```

Run only migrations compatible with the project.

## B. Temporary bootstrap

Only for a brand-new, empty database when the framework supports automatic creation.

TypeORM example:

```ts
synchronize: env !== 'production'
```

Procedure:

1. confirm the database is empty;
2. enable sync temporarily;
3. start the API;
4. verify tables;
5. switch back to `NODE_ENV=production` immediately;
6. recreate the API;
7. plan migrations for future changes.

Never keep this option as the production default.

## C. Existing database

- obtain dump/backup;
- restore;
- verify extensions;
- validate schema;
- run pending migrations only afterward.

Do not overwrite an existing database without confirmation.

---

## Phase 5 — Dockerfiles

## Node/NestJS backend base

Adapt to the real project:

```dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production
ENV PORT=3000
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --from=build /app/dist ./dist
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

If the lockfile is not trustworthy, do not force `npm ci`; stabilize dependencies first.

NestJS should normally listen on:

```ts
await app.listen(process.env.PORT || 3000, '0.0.0.0');
```

## Vite frontend base

### Build-time configuration contract

For a Vite frontend, use one source of truth for public build variables:

```text
<frontend>/.env.production
```

The file must contain the effective public API address, for example:

```env
VITE_API_URL=/api
```

Prefer this file over passing `VITE_*` through Docker build arguments. Do not mix
the mechanisms: an `ARG` promoted to `ENV` in the Dockerfile can override the
`.env.*` value that Vite would otherwise load, and forgetting the build flag can
silently bake an unintended default.

Before building, audit the frontend's `.dockerignore`:

```bash
test -f <frontend>/.env.production
grep -n '^\.env\.production$\|^\.env\*' <frontend>/.dockerignore || true
```

`.env.production` must be present in the Docker build context. It may not be
excluded by `.dockerignore`. It is valid to keep `.env` and `.env*.local`
ignored, but do not use a broad rule that also removes `.env.production`.

Add a fail-fast check immediately before `npm run build` (or equivalent):

```dockerfile
RUN test -f .env.production \
  && grep -Eq '^VITE_API_URL=[^[:space:]]+' .env.production \
  || (echo "ERROR: VITE_API_URL is required in .env.production" >&2; exit 1)
RUN npm run build
```

The check verifies the file and key before Vite loads `.env.production` during
the build.
Do not add `ARG VITE_API_URL` or `ENV VITE_API_URL=...` to this Dockerfile when
using the single-source pattern. If the project needs another build strategy,
document it explicitly and validate that it cannot silently fall back.

In application code, do not use this fallback because `undefined + '/api'`
becomes the truthy string `undefined/api`:

```ts
const apiUrl = import.meta.env.VITE_API_URL
  ? `${import.meta.env.VITE_API_URL}/api`
  : '/api';
```

Adapt the path to the application's contract, but use an explicit ternary (or
equivalent validation), never `import.meta.env.VITE_API_URL + '/api' || '/api'`.

```dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN test -f .env.production \
  && grep -Eq '^VITE_API_URL=[^[:space:]]+' .env.production \
  || (echo "ERROR: VITE_API_URL is required in .env.production" >&2; exit 1)
RUN npm run build

FROM node:20-alpine AS runtime
WORKDIR /app
RUN npm install -g serve
COPY --from=build /app/dist ./dist
EXPOSE 3000
CMD ["sh", "-c", "serve -s dist -l ${PORT:-3000}"]
```

If the project already uses Nginx/Caddy, preserve that architecture when appropriate.

---

## Phase 6 — Compose

Generate unique names per project.

Conceptual example:

```yaml
services:
  api:
    build:
      context: .
    container_name: PROJECT-api
    restart: unless-stopped
    environment:
      NODE_ENV: production
      PORT: 3000
      DATABASE_URL: postgresql://app:${POSTGRES_PASSWORD}@postgres:5432/app
    ports:
      - "HOST_API_PORT:3000"
    depends_on:
      postgres:
        condition: service_healthy

  postgres:
    image: postgis/postgis:16-3.4
    container_name: PROJECT-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: app
    volumes:
      - PROJECT_pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  PROJECT_pgdata:
```

Add Redis/Timescale only when the project actually uses them.

Between containers:

```text
postgres:5432
redis:6379
timescale:5432
```

Never:

```text
localhost:5432
```

for container → container communication.

---

## Phase 7 — Ports

If there is no central reverse proxy, reserve non-conflicting ports.

Example convention:

```text
Project A  front 8080  api 3000
Project B  front 8081  api 3001
Project C  front 8082  api 3002
```

The convention is an example, not an obligation. Always check the host first.

Databases/caches get no public port by default.

---

## Phase 8 — Frontend → API

## Option A — Browser on the host itself

```env
VITE_API_URL=http://localhost:3000
```

## Option B — Another device via Tailscale

```env
VITE_API_URL=http://TAILSCALE_IP:API_PORT
```

The client device must be able to reach the Tailnet.

## Option C — Reverse proxy / same origin — preferred

```env
VITE_API_URL=/api
```

Topology:

```text
https://host/
├── /      → frontend
└── /api   → backend
```

After changing any `VITE_*`, rebuild the frontend image.

For the preferred `/api` same-origin setup, the frontend build must receive
`VITE_API_URL=/api` from `<frontend>/.env.production`; do not pass it again via
Compose, `docker build --build-arg`, or Dockerfile `ARG/ENV`.

---

## Phase 9 — Exposure

## A. Local

Validate with:

```bash
curl http://localhost:PORT/health
```

## B. Tailscale HTTP

Access:

```text
http://TAILSCALE_IP:PORT
```

or the MagicDNS hostname when applicable.

## C. Tailscale HTTPS

On macOS with the Tailscale app, the CLI may be at:

```bash
/Applications/Tailscale.app/Contents/MacOS/Tailscale
```

Example:

```bash
/Applications/Tailscale.app/Contents/MacOS/Tailscale serve --bg http://localhost:8080
```

Status:

```bash
/Applications/Tailscale.app/Contents/MacOS/Tailscale serve status
```

Disable HTTPS config on port 443:

```bash
/Applications/Tailscale.app/Contents/MacOS/Tailscale serve --https=443 off
```

Inspect `serve status` before replacing an existing Serve configuration.

## D. Public domain + HTTPS

Prefer a central reverse proxy:

```text
Internet
→ 443
→ Caddy/Nginx/Traefik
→ project
```

For multiple projects:

```text
app-a.example.com → A
app-b.example.com → B
app-c.example.com → C
```

Do not expose databases/caches.

---

## Phase 10 — Secrets

Keep configuration files separated by exposure:

- Frontend `<frontend>/.env.production`: public `VITE_*` values only. Since
  `VITE_*` is embedded in the browser bundle by definition, it is not a secret
  and may be versioned when the repository's workflow permits it.
- Backend/Compose secret file (for example `.env.production.private`):
  passwords, JWT keys, tokens, and other secrets. Keep it outside Git and pass
  it explicitly to Compose or the runtime.

Example backend secret file:

```env
POSTGRES_PASSWORD=...
JWT_SECRET=...
```

Ensure:

```gitignore
.env*.local
.env.production.private
```

Do not put a real secret in the frontend `.env.production`; anything prefixed
with `VITE_` is public after the build.

Do not print full secrets in reports or logs.

---

## Phase 11 — Deploy

Choose the command compatible with the host.

Standalone:

```bash
docker-compose \
  --env-file .env.production.private \
  -f docker-compose.prod.yml \
  up -d --build
```

Modern plugin:

```bash
docker compose \
  --env-file .env.production.private \
  -f docker-compose.prod.yml \
  up -d --build
```

Use the actual path to the ignored backend/Compose secret file. The frontend's
`<frontend>/.env.production` is consumed by Vite during the frontend image
build and is not a replacement for Compose's runtime secret file.

Do not silently switch between both when one has already been validated on the host.

---

## Phase 12 — Mandatory validation

## Containers

```bash
docker ps
```

## Compose

```bash
docker-compose -f docker-compose.prod.yml ps
```

## Logs

```bash
docker-compose -f docker-compose.prod.yml logs --tail=100 api
```

## API

```bash
curl -i http://localhost:API_PORT/health
```

## Database

```bash
docker exec PROJECT-postgres pg_isready -U USER -d DATABASE
```

When needed:

```bash
docker exec -it PROJECT-postgres psql -U USER -d DATABASE -c '\dt'
```

## Frontend

```bash
curl -I http://localhost:FRONT_PORT
```

Inspect the built artifact and prove that it contains the intended API address.
Use the actual URL (or a stable fragment) and the actual build output path:

```bash
grep -R -n -- "EXPECTED_API_URL" <frontend>/dist
```

If this returns no match, stop and diagnose the build context, `.dockerignore`,
the active `.env.production`, and any Dockerfile `ARG/ENV` before exposing the
container. Treat `undefined/api`, an old URL, or an unexpected `localhost` as a
failed build.

## Remote

Validate from the device that will actually consume the system.

Then validate the public route and the real login request, not only the page:

```bash
curl -i https://PUBLIC_HOST/
curl -i -X POST https://PUBLIC_HOST/ACTUAL_LOGIN_PATH \
  -H 'Content-Type: application/json' \
  --data '{"email":"validation@example.invalid","password":"invalid"}'
```

Use the project's real login path and payload. A `401` or `400` from the login
endpoint is acceptable evidence that the browser reached the API; connection
errors, a proxy `404`, and `Failed to fetch` are not.

If the frontend opens but login returns `Failed to fetch`, check:

1. the effective API URL in the bundle;
2. wrong `localhost`;
3. CORS;
4. mixed content;
5. firewall/Tailscale;
6. published port;
7. API health.

---

## Phase 13 — Deploy automation on git push (webhook + Tailscale Funnel)

Latest-latency option: every push to a specific branch redeploys the host automatically.

```text
git push (GitHub)
→ webhook POST https://hostname.ts.net/hooks/project
→ Tailscale Funnel (public HTTPS, *.ts.net)
→ local receiver validates HMAC + branch
→ scripts/deploy.sh (background)
→ docker compose up -d --build + frontend rebuild + healthchecks
```

Choose this path only when the user wants push-triggered deploys and accepts a public endpoint.

## 13.1 Components

- **Receiver** — small HTTP server (e.g., Node.js, zero dependencies) listening on 127.0.0.1:PORT. It:
  1. validates `X-Hub-Signature-256` (HMAC-SHA256 of the raw body with the webhook secret) using a timing-safe comparison;
  2. checks `X-GitHub-Event` is `push` and `payload.ref === 'refs/heads/main'` (or the chosen branch);
  3. replies `202` immediately and runs `deploy.sh` in background (detached).
- **deploy.sh** — `git fetch` + `git merge --ff-only` + `docker compose --env-file .env.production.private -f docker-compose.prod.yml up -d --build api` + frontend rebuild/recreate + healthchecks. Use a lock file (`.deploy/deploy.lock`) so two pushes never run concurrently.
- **LaunchAgent** (`~/Library/LaunchAgents/com.<org>.<project>-webhook.plist`) — keeps the receiver alive with `KeepAlive`, passing the secret via `EnvironmentVariables` (never in the repo).

Example `deploy.sh` skeleton:

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
mkdir -p .deploy
[ -e .deploy/deploy.lock ] && { echo "deploy in progress"; exit 1; }
trap 'rm -f .deploy/deploy.lock' EXIT
touch .deploy/deploy.lock

git fetch origin main
git merge --ff-only FETCH_HEAD
docker compose --env-file .env.production.private -f docker-compose.prod.yml up -d --build api
docker build -q -t PROJECT-front web/
docker rm -f PROJECT-front >/dev/null 2>&1 || true
docker run -d --name PROJECT-front --restart unless-stopped -p 8080:3000 PROJECT-front
for i in $(seq 1 20); do
  curl -fsS http://localhost:3000/health && break || sleep 2
done
curl -fsSI http://localhost:8080 >/dev/null
```

## 13.2 Enable Tailscale Funnel (public HTTPS)

Funnel routes public internet traffic to a local port over HTTPS on `*.ts.net`; it is the only way a GitHub webhook reaches a host on the Tailnet. Steps:

1. **Admin console** (login.tailscale.com) → **Settings → Funnel → Enable** for the target node. Enabling writes the ACL rule automatically.
2. **If flow at the ACL level is still blocked**, add the explicit Funnel rule to Access Controls:

```js
// tailscale-funnel
{
  "action": "accept",
  "src": ["*"],
  "dst": ["<NODE_IP>:443", "<NODE_IP>:<SERVICE_PORT>"],
}
```

The rule must appear as a second rule; `:443` is required for the HTTPS endpoint. Port `<SERVICE_PORT>` is now public on the internet — always protect it with the webhook secret.

3. From the CLI:

```bash
/Applications/Tailscale.app/Contents/MacOS/Tailscale funnel --bg 8787
```

`--bg` is required (without it the config is removed when the process exits). Check:

```bash
/Applications/Tailscale.app/Contents/MacOS/Tailscale funnel status
```

## 13.3 Create the GitHub webhook

```bash
SECRET=$(openssl rand -hex 32)   # store out of the repo, chmod 600
gh api repos/OWNER/REPO/hooks -X POST --input - <<'JSON'
{
  "name": "web",
  "active": true,
  "events": ["push", "ping"],
  "config": {
    "url": "https://<hostname>.ts.net/hooks/project",
    "content_type": "json",
    "secret": "PASTE_SECRET"
  }
}
JSON
```

## 13.4 Diagnostics

| Symptom | Cause / fix |
|---------|-------------|
| GitHub delivery `failed to connect to host`, but `curl` works locally | Funnel blocked at the control plane: enable it in Settings → Funnel and/or add the `tailscale-funnel` ACL rule with `:443` |
| Delivery `OK` but nothing deployed | Check receiver logs and `deploy.lock` (a stale lock is removed by the receiver on exit) |
| `TypeError [ERR_INVALID_ARG_VALUE]: argument 'stdio' is invalid` | Passing a lazily-opened `WriteStream` (fd `null`) to `spawn` stdio fails. Use `fs.openSync(LOG, 'a')` and pass the fd |
| Receiver validates branch incorrectly | GitHub sends all branches; filter by `payload.ref` |

Validation: trigger `POST /hooks/project` with a correctly signed body for `refs/heads/main` and expect `202`; then follow `.deploy/deploy.log` and `docker ps`.

---

## Phase 14 — Boot recovery (auto-start after reboot)

This phase operationalizes the core principle: **deploy is not complete until the application survives a host restart without manual intervention.** Every self-hosted deploy must be evaluated for automatic recovery after a reboot, power loss, host update, or crash — regardless of OS. Do not treat this as optional polish, and do not apply a mechanism from one platform (e.g., macOS launchd) to another (e.g., a Linux VPS with systemd) just because it worked elsewhere.

### 14.0 Detect the environment first

Before prescribing any mechanism, identify:

- OS and init system (macOS + launchd, Linux + systemd, other);
- container runtime (Docker Engine natively, Docker Desktop, Colima-managed VM, Podman/containerd, managed by the VPS provider);
- whether that runtime is already enabled to start at boot;
- whether the reverse proxy/tunnel runs as a container (covered by its own restart policy) or as a separate host-level service;
- whether a private network layer (Tailscale, WireGuard, or similar) is in use;
- whether cloudflared/Cloudflare Tunnel is present.

Only evaluate the checklist items that actually apply to this host; skip what isn't present instead of installing new components speculatively.

### 14.1 Generic checklist

Check, when applicable to the detected environment:

```text
[ ] container runtime starts automatically
[ ] every production container has an adequate restart policy
[ ] databases and volumes are persistent across restarts
[ ] reverse proxy or tunnel starts automatically
[ ] private network service starts automatically
[ ] dependencies have healthchecks/retry (no permanent crash-loop on a slow dependency)
[ ] public applications return with zero manual intervention after a real reboot test
```

### 14.2 Audit the current state first

Never install a new service unit/LaunchAgent/LaunchDaemon, or reinstall one, before checking what already exists and works.

Linux (systemd):

```bash
systemctl is-enabled docker
systemctl status docker --no-pager
systemctl list-unit-files | grep -Ei "cloudflared|tailscaled|docker"
```

macOS:

```bash
brew services list
colima status
launchctl list | grep -Ei "colima|cloudflared|tailscale|docker"
ls -la ~/Library/LaunchAgents ~/Library/LaunchDaemons 2>/dev/null
ls -la /Library/LaunchDaemons 2>/dev/null
```

Common to both:

```bash
docker info
docker ps
ps aux | grep '[c]loudflared'
```

Do not create a duplicate service for something already registered and working. If it's already correctly configured, only validate it — do not touch it.

### 14.3 Container runtime auto-start

- **Linux with native Docker Engine**: most installers already enable it; confirm with `systemctl is-enabled docker`. If disabled, propose `sudo systemctl enable docker` — apply only with confirmation, since some managed VPS images intentionally leave startup to the provider's own tooling.
- **macOS + Colima**: investigate the installed version's own supported mechanism first (`colima version`, `brew info colima`, `colima --help`). Prefer, in order: (1) a native/official autostart mechanism for that version, (2) a Homebrew service definition if `brew services` lists one, (3) only as a fallback, a **LaunchAgent** (not a LaunchDaemon) under `~/Library/LaunchAgents/`, since Colima's VM runs in the user's session.
  Critical nuance: a LaunchAgent only starts once the user logs in, not at raw boot. If nobody is expected to log in physically, this requires **Automatic Login** (System Settings → Users & Groups → Login Options) — and **FileVault disables automatic login**. If FileVault is enabled, decide explicitly with the user whether to trade that control for unattended recovery; never disable FileVault silently.
- **macOS + Docker Desktop**: check the "Start Docker Desktop when you log in" setting; it has the same login-dependency nuance as the LaunchAgent case above.
- **Podman/containerd/other runtimes**: check their own systemd/launchd integration; do not assume Docker-specific flags or plists apply.

Validate with `colima status`/`docker info` (macOS) or `systemctl status docker` + `docker info` (Linux).

### 14.4 Container restart policies

Audit every project's containers, not just the one being deployed:

```bash
docker inspect -f '{{.Name}} -> {{.HostConfig.RestartPolicy.Name}}' $(docker ps -aq)
```

Every production container must use `restart: unless-stopped` (see Phase 6). Apply it in the Compose file that is the actual source of truth for that project — not with an ad-hoc `docker update --restart` on a running container that will be lost on the next `up --build`.

This restart policy is inert until the container runtime itself is reachable, so 14.3 (runtime auto-start) and 14.4 (restart policies) only deliver recovery **together**.

### 14.5 Reverse proxy / tunnel auto-start

If the reverse proxy or tunnel runs as a container, it is already covered by 14.4's restart policy once the runtime is up (14.3). If it runs as a separate host-level process/service, verify its own boot mechanism explicitly — do not assume it inherits from Docker.

#### When Cloudflare Tunnel is present

- Detect the existing installation/configuration first (`cloudflared tunnel list`, `~/.cloudflared/config.yml`, and the registered service — `launchctl`/`systemctl`) before touching anything.
- Preserve existing tunnels; never create a duplicate tunnel or config for hostnames that already have one.
- Verify `cloudflared` is registered as a proper system service (`cloudflared service install` → a `cloudflared.service` unit on Linux, a LaunchDaemon on macOS) rather than started ad hoc from a shell.
- Confirm automatic reconnection after reboot: dashboard shows `Healthy`/`Connected`, or `cloudflared tunnel info <name>`.
- After any recovery test, validate that every publicly routed hostname actually resolves through the tunnel.
- Cloudflare Tunnel makes inbound port forwarding/opening unnecessary for public access — do not propose opening firewall ports as an alternative unless the user explicitly wants to move away from Tunnel.

### 14.6 Private network service auto-start

#### When Tailscale is present

- Preserve its existing role; do not silently reconfigure ACLs, keys, or node settings as part of a boot-recovery task.
- Distinguish explicitly between:
  - private administrative access (SSH/admin over the Tailnet);
  - Tailscale Serve (private HTTPS within the Tailnet);
  - Tailscale Funnel (public HTTPS via Tailscale);
  - public exposure handled by a different mechanism (e.g., Cloudflare Tunnel, a central reverse proxy).
- Do not remove or replace any of these roles unless it's actually necessary for the task at hand, and only with the user's confirmation — e.g., do not disable Funnel just because a Cloudflare Tunnel was added, unless asked.
- Verify auto-start: Linux `systemctl is-enabled tailscaled`; macOS the Tailscale app/`tailscaled`'s own launchd integration.

### 14.7 Dependency ordering and health

Do not rely on container start order alone. Combine:

- `healthcheck` in Compose (see Phase 6 example);
- `depends_on: condition: service_healthy` for direct dependents;
- application-level retry/backoff when connecting to the database/cache;
- readiness/liveness endpoints exposed by the API.

An API must not crash-loop permanently just because the database took a few extra seconds to become ready after a cold boot.

### 14.8 Nothing production-critical may depend on a Terminal session

After this phase, none of the container runtime, project containers (frontend/API/DB/cache/telemetry), reverse proxy/tunnel, or private network service may depend on an open Terminal window, `nohup`, `screen`, or `tmux`. Acceptable mechanisms are: systemd units, launchd (LaunchAgent/LaunchDaemon), Homebrew services, the provider's own service manager, and the container runtime's own `restart` policy.

### 14.9 Reboot test protocol

Before rebooting, walk through and show the user:

1. volumes present and correct (`docker volume ls`);
2. containers and their restart policy (14.4);
3. container runtime auto-start mechanism verified (14.3);
4. reverse proxy/tunnel auto-start verified when present (14.5);
5. private network service auto-start verified when present (14.6);
6. no database migration/backup/long-running job currently in progress.

**Ask for explicit confirmation before rebooting** (`sudo reboot`, or the provider's restart action for a VPS).

After the host comes back, do **not** manually start the runtime, run `docker compose up`, or run the tunnel/proxy command by hand. First check whether everything recovered on its own; manually starting something masks whether auto-recovery actually works.

### 14.10 Post-reboot validation

```bash
docker info
docker ps
ps aux | grep '[c]loudflared'
```

(add `colima status` on macOS + Colima, or `systemctl status docker` on Linux)

Check every project's containers are `Up` and healthy, then validate externally:

- each public hostname over HTTPS (the actual domains configured for the proxy/tunnel), when public access exists;
- login and at least one authenticated API call;
- a database round-trip (not just "container is Up");
- the tunnel/proxy status, when present (dashboard `Healthy`/`Connected`, or equivalent);
- private-network/SSH access for administration, when present.

### 14.11 Power-loss recovery

Audit current settings before proposing any change — never apply blind.

- **macOS**: `pmset -g custom` first; then, only if this host is dedicated to being a server, propose `sudo pmset -a autorestart 1`, and check that sleep is disabled (`Sleep`/`disksleep`/`displaysleep`), since a sleeping Mac cannot serve traffic even though it's technically "on."
- **Linux bare-metal**: power-on-after-failure is typically a BIOS/UEFI setting, not something the OS controls; state that limitation rather than inventing an OS-level equivalent. If accessible remotely (IPMI/BMC), mention it as the actual control point.
- **VPS/cloud**: the provider generally guarantees host availability; power-loss recovery at the OS level is usually not applicable — confirm this with the user instead of assuming a setting exists.

### 14.12 Success criteria for this phase

This phase is only complete when the applicable chain below works with zero manual intervention:

```text
host powers on → OS boots
  → container runtime
      → project containers (DB/API/frontend) per project
          → reverse proxy/tunnel (when present) → public hostnames online
  (in parallel, when present) → private network service → SSH/private admin
```

"Deploy works" and "deploy is done" are different states:

```text
Deploy
+ persistence
+ auto-start
+ health checks
+ reboot recovery
+ power-loss recovery (when applicable)
+ external access
+ documented rollback   = done
```

---

# Quick troubleshooting

## `ECONNREFUSED` on the database

Check whether the application uses `localhost`.

Container → Postgres should normally use:

```text
postgres:5432
```

## `relation "usuarios" does not exist`

The connection works; the schema does not exist.

Resolve with a migration, restore, or an explicitly chosen bootstrap.

## `Failed to fetch` outside the server

If the bundle contains:

```env
VITE_API_URL=http://localhost:3000
```

the browser looks for the API on the client machine.

Use a reachable address or `/api`.

## HTTPS + HTTP API

Possible mixed content.

Prefer same-origin HTTPS with `/api`.

## Vite keeps using the old URL

Rebuild:

```bash
docker build --no-cache -t PROJECT-front .
```

Also verify all of the following before retrying:

1. `<frontend>/.env.production` contains the intended `VITE_API_URL`;
2. the frontend `.dockerignore` does not exclude `.env.production`;
3. the Dockerfile has no competing `ARG/ENV VITE_API_URL`;
4. the expected URL appears in `dist` after the build;
5. the browser-facing URL and login request work from the consuming device.

If the artifact contains `undefined/api`, the likely cause is either an
excluded `.env.production` or the invalid JavaScript `+ '/api' || '/api'`
fallback. Fix the source and rebuild; do not paper over it with a runtime
container environment variable, because Vite has already embedded the value.

## Port seemingly occupied by `ssh` on macOS/Colima

Do not assume a wrongful process. Inspect first; Colima may use SSH forwarding for ports published by containers.

## Colima doesn't come back after a reboot (macOS)

Check whether Colima's auto-start relies on a LaunchAgent (user-level). LaunchAgents only run after login — if the Mac does not auto-login, Colima stays stopped until someone logs in. Check login options and whether FileVault is blocking automatic login (14.3).

## Docker doesn't come back after a reboot (Linux)

Check `systemctl is-enabled docker`; some distros/managed images ship it disabled or masked. Also check `systemctl status docker` for a failed dependency (e.g., a network target not yet up) rather than assuming the package is broken (14.3).

## cloudflared shows `Down`/disconnected after a reboot but the process is running

Check DNS/network readiness order — cloudflared may start before the network interface is fully up. On macOS, check `sudo launchctl print system/com.cloudflare.cloudflared`; on Linux, `systemctl status cloudflared` and `journalctl -u cloudflared` for exit/restart history — rather than reinstalling the service.

## Everything comes back except the app data looks reset

The container returned, but its volume may not be the one previously containing data (e.g., an anonymous volume was recreated). Re-check `docker inspect` mounts and the Compose file's volume names (Phase 6), never assume a running container implies the same volume.

---

# Destructive operations

## Allowed only with explicit intent

```bash
docker-compose down -v
docker volume rm ...
docker system prune --volumes
rm -rf ...
```

Before any destructive operation:

- identify the project;
- identify the volume;
- explain the impact;
- confirm a backup exists when important data is involved.

Stopping containers without deleting volumes is different from deleting persistence.

---

# Deployment profiles

## Profile 1 — Internal development

```text
Docker/Compose
individual ports
optional Tailscale HTTP
volumes
```

## Profile 2 — Private staging

```text
Docker/Compose
Tailscale
private HTTPS
migrations
backup
frontend/API same origin when possible
```

## Profile 3 — Public production

```text
Docker/Compose
central reverse proxy
domain
HTTPS
migrations
automated backup
monitoring
health checks
secrets
rollback
minimal exposure
```

---

# Final checklist

Before declaring success:

```text
[ ] Real stack identified
[ ] Real dependencies identified
[ ] Real variables identified
[ ] Free ports verified
[ ] Unique container names
[ ] Unique volumes
[ ] Secrets outside Git
[ ] Database/cache not unnecessarily exposed
[ ] Migrations strategy defined
[ ] API health OK
[ ] Frontend OK
[ ] Frontend calls the correct API
[ ] Frontend `.env.production` is the single Vite config source
[ ] Frontend `.dockerignore` includes `.env.production` in the build context
[ ] No competing Dockerfile `ARG/ENV VITE_*`
[ ] Prebuild fails when `VITE_API_URL` is missing
[ ] Expected API URL is present in `dist`
[ ] Public URL works from the consuming device
[ ] Login endpoint reaches the API (`401`/`400` acceptable for invalid credentials)
[ ] Chosen remote access works
[ ] HTTPS validated when applicable
[ ] Restart policy set
[ ] Data survives restart
[ ] Existing services remained intact
[ ] Operation/rollback commands documented
[ ] Push automation (if chosen): webhook delivery OK, validate branch filter, deploy lock works
[ ] For a persistent server (macOS or Linux): container runtime auto-start verified (login/FileVault implications checked on macOS; `systemctl is-enabled docker` on Linux)
[ ] For a persistent server: reverse proxy/tunnel auto-start verified when present (e.g., cloudflared registered as a system service, tunnel Healthy/Connected)
[ ] For a persistent server: private network auto-start verified when present (e.g., Tailscale/tailscaled, SSH/admin access confirmed)
[ ] For a persistent server: full reboot recovery tested end-to-end with no manual commands
[ ] For a persistent server: power-loss recovery reviewed with the user when applicable (`pmset autorestart` on macOS; BIOS/IPMI on bare-metal Linux; not applicable on most VPS)
```

---

# Skill response format

When implementing, answer step by step and present relevant decisions as options.

Example:

```text
Diagnosis
- stack:
- services:
- occupied ports:
- risks:

Exposure choice
A. Local
B. Tailscale HTTP
C. Tailscale HTTPS
D. Public domain

Selected plan
- ...

Files to create/change
- ...

Commands
- ...

Validation
- ...

Rollback
- ...
```

Do not dump dozens of commands before confirming decisions that change public exposure, an existing database, or persistent data.

---

# Golden rule

Before any change, answer these questions internally:

1. What is already running on this host?
2. How does this project really read its configuration?
3. Which data must survive?
4. Who needs to access the project, and from where?
5. Which address is valid in each context: container, host, and remote client?
6. How do I revert this change without losing data?

If any essential answer is unknown, investigate before executing.
