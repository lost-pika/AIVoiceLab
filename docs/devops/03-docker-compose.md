# 03 — Docker Compose & Nginx Reverse Proxy

This guide explains [compose.yaml](file:///home/srish11/Projects/ai-voice-studio/voice-studio/compose.yaml) and [nginx/default.conf](file:///home/srish11/Projects/ai-voice-studio/voice-studio/nginx/default.conf): services, networking, ports, environment variables, dependency ordering, security hardening, and health checks.

---

## 1. Runtime Architecture

```mermaid
flowchart LR
    Client["Browser / Polar Webhook"] -->|"HTTP :80"| Nginx["nginx container<br/>(nginx:1.27-alpine)"]
    subgraph DockerNet["Docker bridge network: app_net"]
        Nginx -->|"HTTP http://web:3000"| Web["web container<br/>(Next.js 16 standalone,<br/>user: nextjs)"]
    end
    Web -->|"TLS / TCP"| PG["External PostgreSQL<br/>(DATABASE_URL)"]
    Web -->|"HTTPS POST"| Modal["External Modal GPU TTS<br/>(MODAL_API_URL)"]
    Web -->|"HTTPS"| S3["External AWS S3<br/>(AWS_S3_BUCKET_NAME)"]
    Web -->|"HTTPS"| Polar["External Polar.sh API<br/>(POLAR_ACCESS_TOKEN)"]
```

Only `nginx` exposes a port (`80`) to the host. `web` listens strictly inside `app_net`, and **PostgreSQL, Modal TTS, S3, and Polar remain external**.

---

## 2. Services Breakdown (`compose.yaml`)

Note: `compose.yaml` intentionally omits the obsolete `version:` field (deprecated in Compose v2/v5).

### `web` Service

| Setting | Value | Rationale |
|---|---|---|
| `build.context` | `.` | Uses repo root so root `.dockerignore` applies. |
| `build.dockerfile` | `frontend/Dockerfile` | Points to the Next.js multi-stage Dockerfile. |
| `image` | `aivoicelab-web:local` | Predictable local image tag. |
| `restart` | `unless-stopped` | Automatically restarts after crashes or host reboots unless manually stopped. |
| `init` | `true` | Runs a minimal init (Tini) as PID 1 for clean signal forwarding and zombie reaping. |
| `env_file` | `.env` (`required: true`) | Injects secrets strictly at runtime and fails fast if `.env` is missing. |
| `environment` | `NODE_ENV=production`, `HOSTNAME=0.0.0.0`, `PORT=3000` | Guarantees production binding inside container regardless of `.env` overrides. |
| `expose` | `["3000"]` | Documents internal port on `app_net`; **not** published to host. |
| `networks` | `["app_net"]` | Isolated user-defined bridge network with built-in DNS. |
| `security_opt` | `["no-new-privileges:true"]` | Prevents processes inside the container from gaining new Linux privileges. |
| `cap_drop` | `["ALL"]` | Drops all Linux kernel capabilities (not needed to bind port `3000` as UID `1001`). |
| `healthcheck` | `node -e fetch('http://127.0.0.1:3000/api/health')...` | Confirms the HTTP server is responsive every `30s` (`start_period: 25s`, `retries: 3`). |
| `logging` | `json-file` (`max-size: 10m`, `max-file: 3`) | Prevents container logs from filling host disk (max ~30 MB per service). |

### `nginx` Service

| Setting | Value | Rationale |
|---|---|---|
| `image` | `nginx:1.27-alpine` | Official lightweight Nginx reverse proxy image pinned to minor version `1.27`. |
| `restart` | `unless-stopped` | Same lifecycle policy as `web`. |
| `depends_on` | `web: { condition: service_healthy }` | Waits until `web`'s `/api/health` check succeeds before starting Nginx. |
| `ports` | `["80:80"]` | Only host-published port in the stack. |
| `volumes` | `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | Bind-mounts config **read-only** (`:ro`) so the container cannot modify it. |
| `networks` | `["app_net"]` | Shares private DNS with `web` (resolves `http://web:3000`). |
| `security_opt` | `["no-new-privileges:true"]` | Blocks privilege escalation. (Note: `cap_drop: ALL` is not set here because Nginx's master binds privileged port `80` and switches worker UID to `nginx`.) |
| `healthcheck` | `wget -qO- http://127.0.0.1/nginx-health` | Uses BusyBox `wget` included in Alpine against Nginx's own lightweight liveness endpoint. |
| `logging` | `json-file` (`max-size: 10m`, `max-file: 3`) | Bounded log rotation. |

---

## 3. Environment Variables Reference

All variable names match the existing codebase (`frontend/src/env.js`, `frontend/.env.example`, and `frontend/src/actions/*`). No variables were invented or renamed.

| Variable | Required? | Used In | Notes |
|---|---|---|---|
| `DATABASE_URL` | **Yes** | `src/env.js`, `prisma/schema.prisma`, `src/server/db.ts` | External PostgreSQL URL. |
| `MODAL_API_URL` | **Yes** | `src/env.js`, `src/actions/tts.ts` | External Modal POST web endpoint (not dashboard URL). |
| `MODAL_PROXY_TOKEN_ID` | Optional | `src/env.js`, `src/actions/tts.ts` | Primary `Modal-Key` header value. |
| `MODAL_PROXY_TOKEN_SECRET` | Optional | `src/env.js`, `src/actions/tts.ts` | Primary `Modal-Secret` header value. |
| `MODAL_API_KEY` | Optional | `src/env.js`, `src/actions/tts.ts` | Fallback for `Modal-Key`. |
| `MODAL_API_SECRET` | Optional | `src/env.js`, `src/actions/tts.ts` | Fallback for `Modal-Secret`. |
| `BETTER_AUTH_API_KEY` | Optional | Existing `frontend/.env.example` | Currently unused by `src/` (custom cookie session auth). |
| `BETTER_AUTH_SECRET` | Optional | `src/env.js` | Present in validation schema. |
| `BETTER_AUTH_URL` | Optional | `src/env.js` | Present in validation schema. |
| `POLAR_ENABLED` | Optional | `src/env.js` | Enum `"true"` / `"false"`, default `"false"`. |
| `NEXT_PUBLIC_POLAR_ENABLED` | Optional | `src/env.js`, sidebar/credits/portal components | Public client-side flag (inlined at Next.js build time). Default `"false"`. |
| `POLAR_ACCESS_TOKEN` | Optional | `src/env.js`, `src/server/polar.ts` | Polar.sh API token. |
| `POLAR_WEBHOOK_SECRET` | Optional | `src/env.js`, `src/app/api/webhook/polar/route.ts` | HMAC signature verification secret. |
| `AWS_ACCESS_KEY_ID` | Optional | `src/env.js`, `src/actions/voice-upload.tsx` | S3 upload credentials. |
| `AWS_SECRET_ACCESS_KEY` | Optional | `src/env.js`, `src/actions/voice-upload.tsx` | S3 upload credentials. |
| `AWS_REGION` | Optional | `src/env.js`, `src/actions/tts.ts`, `voice-upload.tsx` | S3 region (e.g., `ap-south-1`). |
| `AWS_S3_BUCKET_NAME` | Optional | `src/env.js`, `src/actions/tts.ts`, `voice-upload.tsx` | S3 bucket name. |
| `NODE_ENV` | Optional | `src/env.js`, `src/lib/session.ts`, `src/server/db.ts` | Forced to `production` in `compose.yaml`. |

> **Critical discrepancy found during inspection:** `frontend/.env.example` contains placeholder values and omits `MODAL_PROXY_TOKEN_ID`, `MODAL_PROXY_TOKEN_SECRET`, and `NODE_ENV`. The new root [.env.example](file:///home/srish11/Projects/ai-voice-studio/voice-studio/.env.example) lists all 18 variable names with empty values only.

---

## 4. Nginx Configuration Decisions (`nginx/default.conf`)

Every non-default directive maps directly to an actual requirement in AIVoiceLab's source code:

| Directive | Value | Tied To |
|---|---|---|
| `upstream nextjs_upstream` | `server web:3000; keepalive 32;` | Reuses TCP connections between Nginx and Next.js over `app_net`. |
| `server_tokens off;` | hides Nginx version | Reduces information disclosure in `Server` response headers. |
| `client_max_body_size 15M;` | 15 MB | `frontend/src/actions/voice-upload.tsx` accepts audio uploads up to **10 MB**; Nginx's default is only `1M` (would fail with `413`). |
| `proxy_set_header Host $http_host;` | preserves host + port | Needed by `frontend/src/actions/checkout.ts` and Server Action CSRF origin checks. Preserves custom ports if mapped locally (e.g., `8080:80`). |
| `proxy_set_header X-Forwarded-Proto $scheme;` | forwards `http` / `https` | Directly read by `frontend/src/actions/checkout.ts` (`headerList.get("x-forwarded-proto")`) to build Polar redirect URLs. |
| `proxy_set_header X-Real-IP` / `X-Forwarded-For` | forwards client IP | Preserves original requester IP behind the proxy for logging/auditing. |
| `proxy_read_timeout 180s;` / `proxy_send_timeout 180s;` | 180 seconds | `frontend/src/actions/tts.ts` calls external Modal GPU TTS, which can take longer than Nginx's default `60s` during cold starts. |
| `location = /nginx-health` | returns `200 "ok\n"` | Lightweight proxy-only liveness check with `access_log off`. |
| `location /_next/static/` | `immutable`, `max-age=31536000` | Next.js hashes static chunk filenames, making aggressive caching safe. |
| `gzip` (text/CSS/JS/JSON/SVG) | enabled | Shrinks web assets while leaving binary WAV audio uncompressed. |
| Security headers | `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy` | Baseline clickjacking, MIME-sniffing, and referrer protection. |

> **Auth cookie warning for plain HTTP:** [frontend/src/lib/session.ts](file:///home/srish11/Projects/ai-voice-studio/voice-studio/frontend/src/lib/session.ts#L43) sets `secure: process.env.NODE_ENV === "production"` on the `auth_session` cookie. In production mode over HTTP:
> - Modern browsers generally accept `Secure` cookies on `http://localhost`,
> - **However**, accessing the app via `http://127.0.0.1` or a remote server IP over plain HTTP will prevent the browser from storing/sending the session cookie.
> - We intentionally did **not** weaken `session.ts`. Production deployments behind Nginx must terminate TLS (HTTPS).

---

## 5. Polar Webhook Compatibility

[frontend/src/app/api/webhook/polar/route.ts](file:///home/srish11/Projects/ai-voice-studio/voice-studio/frontend/src/app/api/webhook/polar/route.ts) validates HMAC signatures against the **raw request body** and the headers `webhook-id`, `webhook-timestamp`, and `webhook-signature`.

Nginx proxies `POST /api/webhook/polar` directly to `http://nextjs_upstream` without modifying the request body or stripping custom headers.

---

## 6. Verification Checklist

- [x] `compose.yaml` omits deprecated `version:` key.
- [x] `docker compose config --quiet` passed (validated with temporary `.env` copied from `.env.example`, then deleted).
- [x] Services `web` and `nginx` registered properly; no PostgreSQL or TTS containers added.
- [x] `web` port `3000` is internal-only (`expose`); only `nginx` publishes port `80`.
- [x] `nginx/default.conf` accounts for 10 MB uploads, 180s Modal timeouts, forwarded headers, and `/nginx-health`.
- [x] `nginx -t` inside container (`syntax is ok`, `test is successful`).
- [x] `docker compose up -d --build` and live health-check verification (both `voice-studio-web-1` and `voice-studio-nginx-1` `Up (healthy)`; `/nginx-health` and `/api/health` both returned `HTTP/1.1 200 OK`).
- [x] `nginx` `:ro` startup message (`10-listen-on-ipv6-by-default.sh`) resolved cleanly via `entrypoint: ["nginx", "-g", "daemon off;"]` while preserving `"Mode":"ro"`, `"RW":false`, and `no-new-privileges:true`.
- [x] Routes verified via Nginx: `/nginx-health` (`200`), `/api/health` (`200`), `/` (`200`), `/auth/sign-in` (`200`).
