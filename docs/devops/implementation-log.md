# Implementation Log

Chronological record of the AIVoiceLab Docker foundation implementation. All timestamps reflect local session time (`IST / +05:30`).

---

## Milestone 1 — Repository Inspection (Planned → Completed)

- **Intent:** Audit complete project layout, `package.json`, Prisma schema, environment validation, and server-side integrations before making any changes.
- **Commands executed:**
  - `find . -maxdepth 4 -not -path '*/node_modules*' -not -path '*/.git*' -not -path '*/.next*' | sort`
  - `git status && git log -n 5 --oneline` → branch `devops/docker-setup` at `ce674d9`, clean working tree.
  - `which docker; docker --version; docker compose version; node --version; npm --version` → Docker `29.2.1`, Compose `v5.1.0`, Node `v22.22.0`, npm `10.9.4`.
  - `docker info` (sandboxed and unsandboxed) → **Blocker found**: `unix:///var/run/docker.sock` missing; Docker daemon is not running.
  - `which nginx` → `nginx` not installed locally.
  - `git ls-files | grep -i env` → only `frontend/src/env.js` is tracked (no `.env` committed).
  - Key-only env audit (`grep -E '^[A-Za-z_][A-Za-z0-9_]*=' ./frontend/.env | cut -d= -f1 | sort`) — inspected variable **names only**, never values.
- **Key findings:**
  1. Next.js `16.2.1` uses `next build --webpack` and `"postinstall": "prisma generate"` in `frontend/package.json`.
  2. `frontend/next.config.ts` had only `turbopack.root`; no `output: "standalone"` yet.
  3. `frontend/src/env.js` validates 17 vars via `@t3-oss/env-nextjs` and already supports `SKIP_ENV_VALIDATION`. `frontend/.env.example` had placeholder values and missed `MODAL_PROXY_TOKEN_ID`, `MODAL_PROXY_TOKEN_SECRET`, and `NODE_ENV`. `BETTER_AUTH_API_KEY` exists in `frontend/.env.example` and `frontend/.env` but is unused in `src/`.
  4. `frontend/src/actions/voice-upload.tsx` accepts audio uploads up to `10MB`.
  5. `frontend/src/actions/tts.ts` posts to external `MODAL_API_URL`.
  6. `frontend/src/actions/checkout.ts` reads `host` and `x-forwarded-proto` headers to construct Polar redirect URLs.
  7. `frontend/src/app/api/webhook/polar/route.ts` reads raw body + `webhook-*` headers for HMAC verification.
  8. `frontend/src/lib/session.ts` sets `secure: process.env.NODE_ENV === "production"` on `auth_session` cookies (requires HTTPS in deployment).
  9. `frontend/src/middleware.ts` protects only `/dashboard/:path*` and `/auth/:path*`.
  10. `frontend/src/app/layout.tsx` imports `Inter` from `next/font/google`.
  11. No root `.gitignore` exists (only `frontend/.gitignore`).
  12. `docs/devops/` directory already existed and was empty.

---

## Milestone 2 — Next.js Standalone Config & Health Endpoint (Completed & Tested)

- **Intent:** Enable Next.js standalone output without altering existing config, and add a lightweight liveness endpoint.
- **Files modified / created:**
  - Modified [frontend/next.config.ts](file:///home/srish11/Projects/ai-voice-studio/voice-studio/frontend/next.config.ts) (added `output: "standalone"`, preserved `turbopack.root`).
  - Created [frontend/src/app/api/health/route.ts](file:///home/srish11/Projects/ai-voice-studio/voice-studio/frontend/src/app/api/health/route.ts) (`GET`, `dynamic = "force-dynamic"`, `Cache-Control: no-store`, returns `200` JSON, zero DB/env imports).
- **Why this approach:** Keeps `/api/health` fast and safe for container liveness probes without risking DB pool churn or secret leakage.

---

## Milestone 3 — Docker, Compose, Nginx & Env Foundation (Implemented)

- **Intent:** Add production multi-stage Dockerfile, root `.dockerignore`, variable-names-only root `.env.example`, Compose orchestration, and Nginx reverse proxy.
- **Files created:**
  - [.dockerignore](file:///home/srish11/Projects/ai-voice-studio/voice-studio/.dockerignore)
  - [.env.example](file:///home/srish11/Projects/ai-voice-studio/voice-studio/.env.example) (18 exact variable names, empty values)
  - [frontend/Dockerfile](file:///home/srish11/Projects/ai-voice-studio/voice-studio/frontend/Dockerfile) (4 stages: `base`, `deps`, `builder`, `runner`; `node:22-alpine`; `openssl` + `libc6-compat`; non-root `nextjs` UID `1001`; Node `fetch` `HEALTHCHECK`)
  - [compose.yaml](file:///home/srish11/Projects/ai-voice-studio/voice-studio/compose.yaml) (`web` internal-only + `nginx` on `:80`, `depends_on: service_healthy`, `app_net`, `no-new-privileges`, `cap_drop: [ALL]` on `web`, `init: true`, log rotation)
  - [nginx/default.conf](file:///home/srish11/Projects/ai-voice-studio/voice-studio/nginx/default.conf) (`client_max_body_size 15M`, `180s` timeouts, forwarded headers, `/nginx-health`, immutable static caching, gzip, security headers)
- **External services preserved:** PostgreSQL and Modal GPU TTS were **not** containerized.

---

## Milestone 4 — Verification (Partially Completed; Live Docker Blocked)

- **Tested and Passed:**
  - `./frontend/node_modules/.bin/tsc -p frontend/tsconfig.json --noEmit` → exit `0`.
  - `npm --prefix frontend run lint -- next.config.ts src/app/api/health/route.ts` → exit `0` (zero errors/warnings).
  - `docker compose config --quiet` (with temporary `.env` copied from `.env.example`, deleted immediately) → exit `0`, services `web` and `nginx`.
  - `env SKIP_ENV_VALIDATION=1 npm --prefix frontend run build` (with network access after offline sandbox failed on `fonts.googleapis.com`) → exit `0`.
    - Compiled in `54s`, TypeScript in `31.9s`, static pages `5/5`, traces `72s`, optimize `74s`.
    - `/api/health` built as dynamic `ƒ`.
    - Size comparison measured: `frontend/node_modules` = **`974M`**, `.next/standalone` = **`89M`**, `.next/static` = **`1.7M`**, `public` = **`3.1M`** (**>90% reduction**).
    - Verified `frontend/.next/standalone/node_modules/.prisma/client/` includes `default.js`, `index.js`, `package.json`, `schema.prisma`, and `libquery_engine-rhel-openssl-3.0.x.so.node`.
  - Standalone `server.js` smoke test (`PORT=3099 HOSTNAME=127.0.0.1 NODE_ENV=production`):
    - `GET /api/health` → `200`, `Cache-Control: no-store, no-cache, must-revalidate`, JSON body returned.
    - `GET /dashboard` → `307`, `Location: /auth/sign-in?callbackUrl=%2Fdashboard`.
- **Blocked / Pending (NOT claimed as tested):**
  - `docker build -f frontend/Dockerfile -t aivoicelab-web:local .` (Docker daemon not running).
  - `docker compose up -d --build` and container health checks (Docker daemon not running).
  - `nginx -t` inside container (Docker daemon not running; `nginx` not installed locally).
  - End-to-end DB + Modal TTS + S3 + Polar testing inside Docker (requires Docker daemon + real runtime `.env`).

---

## Milestone 5 — Documentation Suite (Completed)

- **Files created in `docs/devops/`:**
  - `README.md`
  - `01-docker-fundamentals.md`
  - `02-docker-implementation.md`
  - `03-docker-compose.md`
  - `troubleshooting.md`
  - `implementation-log.md`
  - `interview-questions.md`
- **Next milestone (not started):** Verify live Docker build/run/Nginx on a Docker-enabled host; only after that proceed to AWS/TLS/CI/CD planning.

---

## Milestone 6 — Root `.env` Setup, Docker Daemon Startup & Compose Validation (2026-12-19)

- **Intent:** Resolve the local prerequisites blocking live Docker commands and re-verify Compose configuration.
- **Completed & verified:**
  - **Missing `.env`:** Created the root environment configuration (`.env`) expected by `compose.yaml` (`env_file: [{ path: .env, required: true }]`).
  - **Docker daemon inactive:** Started the Docker service on the host using `systemd`.
  - **Compose validation:** Verified the Docker Compose configuration — **passed with exit code `0`**.
- **Security note:** Root `.env` contains local runtime configuration only; no values were logged or committed. Remember there is still no root `.gitignore` in the repository, so keep `.env` untracked.
- **Still pending (not yet verified/recorded):**
  - `docker build -f frontend/Dockerfile -t aivoicelab-web:local .` / `docker compose build`
  - `docker compose up -d` and live container `HEALTHCHECK` verification (`web` and `nginx`)
  - `docker compose exec nginx nginx -t`
  - End-to-end runtime tests against external PostgreSQL, Modal TTS, S3, and Polar
- **Next milestone:** Run the Docker image build and Compose stack startup, verify `/nginx-health` and `/api/health` through Nginx, and log the results before considering AWS/TLS/CI/CD.

---

## Milestone 7 — Live Docker Build, Startup, Health Verification & Nginx Investigation (2026-12-19)

- **Intent:** Record verified live Docker image build, container health checks, HTTP endpoint tests, and investigation of the Nginx `:ro` startup message.
- **Verified Docker image details:**
  - **Image tag:** `aivoicelab-web:local`
  - **Image ID:** `8e84e6f45d02`
  - **Reported disk usage (`docker images`):** `258MB`
- **Verified container & runtime results:**
  - `voice-studio-web-1` (`aivoicelab-web:local`) — `Up 2 minutes (healthy)`, internal port `3000/tcp`.
  - `voice-studio-nginx-1` (`nginx:1.27-alpine`) — `Up 2 minutes (healthy)`, ports `0.0.0.0:80->80/tcp, [::]:80->80/tcp`.
  - **Next.js production startup logs (`web`):**
    ```text
    ▲ Next.js 16.2.1
    - Local:         http://localhost:3000
    - Network:       http://0.0.0.0:3000
    ✓ Ready in 0ms
    ```
  - **Nginx config check (`nginx -t`):** `syntax is ok`, `test is successful`.
  - **Nginx health endpoint (`GET http://127.0.0.1/nginx-health`):** `HTTP/1.1 200 OK`, body `ok`, baseline security headers present (`X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`), `Server: nginx` (version hidden).
  - **Next.js health endpoint via Nginx (`GET http://127.0.0.1/api/health`):** `HTTP/1.1 200 OK`, `cache-control: no-store, no-cache, must-revalidate`, JSON `{"status":"ok","service":"frontend","timestamp":"2026-12-18T21:35:46.469Z","uptimeSeconds":196}`.
- **Nginx startup message investigated:**
  - Log line: `10-listen-on-ipv6-by-default.sh: info: can not modify /etc/nginx/conf.d/default.conf (read-only file system?)`.
  - Root cause confirmed in `nginx:1.27-alpine`'s `/docker-entrypoint.d/10-listen-on-ipv6-by-default.sh` (`touch` check against our `:ro` bind mount). Confirmed harmless (`info:`, exit `0`, `listen [::]:80;` already set).
  - Recommended secure fix (`entrypoint: ["nginx", "-g", "daemon off;"]` keeping `:ro`) documented in [troubleshooting.md](file:///home/srish11/Projects/ai-voice-studio/voice-studio/docs/devops/troubleshooting.md) — **pending approval (not yet applied to `compose.yaml`)**.
- **Commands used to build, start, inspect, and test:**
  ```bash
  # Build & start
  docker compose config --quiet
  docker compose build
  docker compose up -d

  # Inspect image, containers, and logs
  docker images aivoicelab-web:local
  docker compose ps
  docker compose logs --no-color web | head -n 20
  docker compose logs --no-color nginx | head -n 40

  # Inspect Nginx entrypoint scripts
  docker run --rm --entrypoint sh nginx:1.27-alpine -c 'ls -la /docker-entrypoint.d && cat /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh && cat /docker-entrypoint.sh'
  docker run --rm --entrypoint sh nginx:1.27-alpine -c 'grep -n "include" /etc/nginx/nginx.conf && head -n 15 /etc/nginx/conf.d/default.conf'
  docker run --rm --entrypoint sh nginx:1.27-alpine -c 'cat /docker-entrypoint.d/15-local-resolvers.envsh && grep -n "NGINX_ENTRYPOINT\|TEMPLATES" /docker-entrypoint.d/20-envsubst-on-templates.sh /docker-entrypoint.d/30-tune-worker-processes.sh'

  # Test config and HTTP endpoints
  docker compose exec -T nginx nginx -t
  curl -sS -i http://127.0.0.1/nginx-health
  curl -sS -i http://127.0.0.1/api/health
  ```
- **Still pending:**
  - Decide whether to apply the optional `entrypoint: ["nginx", "-g", "daemon off;"]` fix in `compose.yaml`.
  - End-to-end authenticated app flow tests against external PostgreSQL, Modal GPU TTS, S3, and Polar.
  - AWS deployment, HTTPS/TLS termination, and CI/CD (intentionally not started yet).

---

## Milestone 8 — Nginx Read-Only Entrypoint Fix & Route Verification (2026-12-19)

- **Intent:** Eliminate the `10-listen-on-ipv6-by-default.sh` `:ro` startup message cleanly without weakening container security, then verify Nginx syntax, health, `:ro` mount integrity, and HTTP routes.
- **File modified:**
  - [compose.yaml](file:///home/srish11/Projects/ai-voice-studio/voice-studio/compose.yaml) — added `entrypoint: ["nginx", "-g", "daemon off;"]` on `nginx` service (preserved `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` and `security_opt: ["no-new-privileges:true"]`).
- **Commands executed & verified results:**
  ```bash
  docker compose config --quiet && docker compose up -d --no-deps --force-recreate nginx
  docker compose logs --no-color nginx
  docker compose exec -T nginx nginx -t
  curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1/nginx-health
  curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1/api/health
  curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1/
  curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1/auth/sign-in
  docker compose ps
  docker inspect --format='Mounts={{json .Mounts}} SecurityOpt={{json .HostConfig.SecurityOpt}}' voice-studio-nginx-1
  ```
  - **Nginx logs:** Started `nginx/1.27.5` workers cleanly — `10-listen-on-ipv6-by-default.sh` message is completely gone.
  - **`nginx -t`:** `syntax is ok`, `test is successful`.
  - **Container health:** `voice-studio-nginx-1` `Up 18 seconds (healthy)`, `voice-studio-web-1` `Up 4 minutes (healthy)`.
  - **Security verification (`docker inspect`):** `"Mode":"ro"`, `"RW":false`, `SecurityOpt=["no-new-privileges:true"]`.
  - **HTTP status codes:**
    - `/nginx-health` → `200`
    - `/api/health` → `200`
    - `/` → `200`
    - `/auth/sign-in` → `200`
- **Remaining limitations:**
  - Bypassing `/docker-entrypoint.sh` skips `15-local-resolvers.envsh`, `20-envsubst-on-templates.sh`, and `30-tune-worker-processes.sh` (none used currently; re-enable `/docker-entrypoint.sh` if template rendering or `NGINX_ENTRYPOINT_*` variables are adopted later).
  - End-to-end authenticated user flows (sign-in/sign-up, voice upload to S3, Modal TTS synthesis, Polar checkout/webhooks) have not yet been tested inside Docker.
  - Plain HTTP only (`80`); HTTPS/TLS termination is still needed before exposing remotely (because `src/lib/session.ts` sets `Secure` cookies in production).
  - AWS deployment and CI/CD remain intentionally unstarted.
