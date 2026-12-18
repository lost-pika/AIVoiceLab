# AIVoiceLab — DevOps Documentation

Welcome to the DevOps documentation for **AIVoiceLab** (`frontend/` Next.js 16 + TypeScript + Prisma 6).

> **Scope of current milestone:** Production Docker foundation only (`Dockerfile`, `compose.yaml`, `nginx/default.conf`, `.dockerignore`, `.env.example`, `/api/health`). **PostgreSQL and the GPU-based Modal TTS service remain external.** AWS deployment and CI/CD are intentionally **not** implemented yet.

---

## 1. Architecture Overview

```mermaid
flowchart LR
    User["User Browser / Webhooks"] -->|"HTTP :80"| Nginx["nginx<br/>(nginx:1.27-alpine)"]
    subgraph Host["Docker Host — bridge network: app_net"]
        Nginx -->|"http://web:3000"| Web["web<br/>(Next.js 16 standalone<br/>non-root UID 1001)"]
    end
    Web -->|"DATABASE_URL"| PG["External PostgreSQL"]
    Web -->|"MODAL_API_URL"| Modal["External Modal GPU TTS<br/>(backend/text-to-speech)"]
    Web -->|"AWS_S3_*"| S3["External AWS S3"]
    Web -->|"POLAR_*"| Polar["External Polar.sh"]
```

---

## 2. Documentation Index

| File | Contents |
|---|---|
| [01-docker-fundamentals.md](file:///home/srish11/Projects/ai-voice-studio/voice-studio/docs/devops/01-docker-fundamentals.md) | Docker concepts actually used in AIVoiceLab (layers, context, multi-stage builds, Alpine/`musl`, PID 1, networking, health checks). |
| [02-docker-implementation.md](file:///home/srish11/Projects/ai-voice-studio/voice-studio/docs/devops/02-docker-implementation.md) | Line-by-line walkthrough of `frontend/Dockerfile`, `next.config.ts`, `.dockerignore`, and `/api/health`. |
| [03-docker-compose.md](file:///home/srish11/Projects/ai-voice-studio/voice-studio/docs/devops/03-docker-compose.md) | Services, networks, ports, environment variables, Nginx directives, Polar webhooks, and cookie notes. |
| [troubleshooting.md](file:///home/srish11/Projects/ai-voice-studio/voice-studio/docs/devops/troubleshooting.md) | Real errors encountered during this setup, root causes, fixes, and debugging commands. |
| [implementation-log.md](file:///home/srish11/Projects/ai-voice-studio/voice-studio/docs/devops/implementation-log.md) | Chronological record of inspection, implementation, verification results, and blockers. |
| [interview-questions.md](file:///home/srish11/Projects/ai-voice-studio/voice-studio/docs/devops/interview-questions.md) | 16 interview Q&As grounded directly in AIVoiceLab's implementation. |

---

## 3. Prerequisites

- Docker Engine with Docker Compose v2/v5 (verified CLI versions on this machine: Docker `29.2.1`, Compose `v5.1.0`)
- Running Docker daemon (`unix:///var/run/docker.sock`) — **required** to build images and run containers
- Outbound network access during `docker build` (required for `npm ci`, Alpine `apk add`, and `next/font/google` fetching `Inter`)
- External PostgreSQL database URL and external Modal TTS POST endpoint URL

---

## 4. Setup, Build, Startup & Shutdown Commands

Run all commands from the **repository root** (`voice-studio/`).

### Step 1: Create your runtime `.env` file

```bash
cp .env.example .env
# Edit .env and populate real runtime values (at minimum DATABASE_URL and MODAL_API_URL).
```

> **Warning:** There is currently **no root `.gitignore`** in this repository (only `frontend/.gitignore`). Never run `git add .env` or commit real credentials. Consider adding a root `.gitignore` entry for `.env` and `.env.*` (except `!.env.example`).

### Step 2: Validate Compose configuration

```bash
docker compose config --quiet
```

Expected: exits `0` with no errors.

### Step 3: Build images (standalone Next.js multi-stage build)

```bash
docker compose build
```

Or build the app image directly:

```bash
docker build -f frontend/Dockerfile -t aivoicelab-web:local .
```

### Step 4: Start the stack

```bash
docker compose up -d
```

Expected: `web` starts first, becomes `healthy` on `/api/health`, then `nginx` starts and binds host port `80`.

### Step 5: Verify running containers and endpoints

```bash
docker compose ps
curl -i http://127.0.0.1/nginx-health
curl -i http://127.0.0.1/api/health
docker compose exec nginx nginx -t
```

Expected outputs:
- `docker compose ps`: both `web` and `nginx` show status `Up ... (healthy)`.
- `GET /nginx-health`: `HTTP/1.1 200 OK`, body `ok`.
- `GET /api/health`: `HTTP/1.1 200 OK`, JSON `{"status":"ok","service":"frontend",...}`.
- `nginx -t`: `syntax is ok` and `test is successful`.

### Step 6: View logs

```bash
docker compose logs -f
docker compose logs -f web
docker compose logs -f nginx
```

### Step 7: Shut down

```bash
docker compose down
```

To rebuild from scratch after dependency or Dockerfile changes:

```bash
docker compose build --no-cache && docker compose up -d
```

---

## 5. Current Verification Status

| Check | Status | Notes |
|---|---|---|
| TypeScript (`tsc -p frontend/tsconfig.json --noEmit`) | **Tested — Passed** | Exit code `0`, no errors. |
| ESLint (`next.config.ts`, `src/app/api/health/route.ts`) | **Tested — Passed** | Exit code `0`, no errors or warnings. |
| Compose validation (`docker compose config --quiet`) | **Tested — Passed** | Verified with temporary `.env` copied from `.env.example` (deleted afterward). |
| Next.js standalone build (`SKIP_ENV_VALIDATION=1 npm --prefix frontend run build`) | **Tested — Passed** | `exit 0` with network access; `89M` standalone vs `974M` `node_modules`. |
| Prisma Client tracing in `.next/standalone` | **Tested — Passed** | Contains `schema.prisma`, `index.js`, and query engine binary. |
| Standalone `server.js` + `GET /api/health` smoke test | **Tested — Passed** | `200 OK`, `Cache-Control: no-store, no-cache, must-revalidate`. |
| Unauthenticated `GET /dashboard` middleware redirect | **Tested — Passed** | `307` → `/auth/sign-in?callbackUrl=%2Fdashboard`. |
| `docker build` (`aivoicelab-web:local`) | **Tested — Passed** | Image ID `8e84e6f45d02`, reported disk usage `258MB`. |
| `docker compose up -d` & container health | **Tested — Passed** | `voice-studio-web-1` and `voice-studio-nginx-1` both `Up (healthy)`. |
| Next.js production startup inside container | **Tested — Passed** | `Next.js 16.2.1`, `Network: http://0.0.0.0:3000`, `✓ Ready in 0ms`. |
| `docker compose exec -T nginx nginx -t` | **Tested — Passed** | `syntax is ok`, `test is successful`. |
| `GET http://127.0.0.1/nginx-health` | **Tested — Passed** | `HTTP/1.1 200 OK`, body `ok`. |
| `GET http://127.0.0.1/api/health` (via Nginx) | **Tested — Passed** | `HTTP/1.1 200 OK`, JSON `{"status":"ok","service":"frontend",...}`, `cache-control: no-store, no-cache, must-revalidate`. |
| Nginx `:ro` entrypoint `info:` message | **Investigated (Fix Recommended)** | Harmless `10-listen-on-ipv6-by-default.sh` log; see [troubleshooting.md](file:///home/srish11/Projects/ai-voice-studio/voice-studio/docs/devops/troubleshooting.md). |
| `GET http://127.0.0.1/` & `/auth/sign-in` (via Nginx) | **Tested — Passed** | Both returned HTTP `200`. |
| Nginx `:ro` entrypoint `info:` message | **Resolved & Verified** | Fixed via `entrypoint: ["nginx", "-g", "daemon off;"]`; `:ro` (`RW: false`) and `no-new-privileges:true` preserved; see [troubleshooting.md](file:///home/srish11/Projects/ai-voice-studio/voice-studio/docs/devops/troubleshooting.md). |
| AWS EC2 / TLS / CI/CD | **Not Started** | Out of scope for this milestone. |
