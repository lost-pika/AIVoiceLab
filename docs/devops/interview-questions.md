# Technical Interview Questions & Answers (AIVoiceLab DevOps)

Every question below is grounded directly in AIVoiceLab's actual Next.js 16 + Prisma 6 + Docker + Nginx architecture.

---

## Q1: Why did you enable `output: "standalone"` in `next.config.ts`?

**Answer:**
By default, running `next start` requires copying the entire `node_modules/` folder (including hundreds of MB of unused packages and dev dependencies) into the production image. Setting `output: "standalone"` makes Next.js run `@vercel/nft` (Node File Tracing) during `next build` to emit `.next/standalone`, which contains a minimal `server.js` entry point and only the subset of `node_modules` actually imported by the app.

One important catch: Next.js intentionally does **not** copy `public/` or `.next/static/` into `.next/standalone` (assuming a CDN might serve them). So in our Dockerfile's `runner` stage we explicitly copy both:
```dockerfile
COPY --from=builder --chown=nextjs:nodejs /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
```

---

## Q2: Walk me through your multi-stage Dockerfile and why each stage exists.

**Answer:**
[frontend/Dockerfile](file:///home/srish11/Projects/ai-voice-studio/voice-studio/frontend/Dockerfile) has four stages:
1. **`base`** (`node:22-alpine`): Installs `libc6-compat` and `openssl` once (required by Next.js and Prisma 6 on Alpine `musl`).
2. **`deps`**: Copies only `package.json`, `package-lock.json`, and `prisma/` before running `npm ci`. This maximizes Docker layer caching while ensuring the `postinstall` script (`prisma generate`) succeeds.
3. **`builder`**: Reuses `node_modules` from `deps`, copies the frontend source, and runs `SKIP_ENV_VALIDATION=1 npm run build` (`next build --webpack`).
4. **`runner`**: Starts fresh from `base`, creates a non-root user (`nextjs`, UID `1001`), copies only `.next/standalone`, `.next/static`, and `public/`, configures a `HEALTHCHECK`, and starts `node server.js`.

This keeps TypeScript, ESLint, Prisma CLI, source code, and build caches out of the final production image.

---

## Q3: Why did you copy `frontend/prisma` before running `npm ci`?

**Answer:**
`frontend/package.json` defines `"postinstall": "prisma generate"`. During `npm ci`, npm automatically invokes `postinstall`, which reads `prisma/schema.prisma`. If `prisma/` wasn't copied yet, `npm ci` would fail. Copying `prisma/` right alongside `package.json` and `package-lock.json` lets `prisma generate` succeed during dependency installation, generates the correct Alpine (`linux-musl-openssl-3.0.x`) query engine binary, and keeps the `deps` layer cached unless dependencies or the database schema change.

---

## Q4: How did you handle secrets and environment validation during the Docker build?

**Answer:**
Secrets must **never** be passed as Docker `ARG`, stored in `ENV`, or copied via `.env` into image layers because anyone with image access can inspect them via `docker history` or layer extraction.

In AIVoiceLab:
- Our root `.dockerignore` blocks all `.env` / `.env.*` files from entering the build context.
- `frontend/src/env.js` uses `@t3-oss/env-nextjs` and already supports `skipValidation: !!process.env.SKIP_ENV_VALIDATION`.
- We run `RUN SKIP_ENV_VALIDATION=1 npm run build` as a **command-scoped** variable (not `ENV`), so it doesn't leak into the final image.
- Real credentials (`DATABASE_URL`, `MODAL_API_URL`, `MODAL_PROXY_TOKEN_SECRET`, `AWS_SECRET_ACCESS_KEY`, `POLAR_WEBHOOK_SECRET`, etc.) are injected strictly at **runtime** via `compose.yaml`'s `env_file: .env`.

---

## Q5: What is the trap with `NEXT_PUBLIC_*` environment variables in Dockerized Next.js apps?

**Answer:**
Next.js statically inlines `NEXT_PUBLIC_*` variables into client-side JavaScript bundles **at build time**, not runtime. Changing `NEXT_PUBLIC_POLAR_ENABLED` only in `.env` at container startup will **not** update client components like `add-credits-modal.tsx` or `CustomerPortalRedirect.tsx`.

For this Docker foundation we kept `NEXT_PUBLIC_POLAR_ENABLED` at its safe default (`"false"`) rather than adding build args. If Polar billing needs to be enabled in production builds, `NEXT_PUBLIC_POLAR_ENABLED` (a non-secret public boolean flag) must be provided at build time — whereas `POLAR_ACCESS_TOKEN` and `POLAR_WEBHOOK_SECRET` stay strictly runtime-only.

---

## Q6: Why `node:22-alpine`, and what Prisma issue happens on Alpine if you aren't careful?

**Answer:**
`node:22-alpine` matches our local Node.js version (`v22.22.0`) while drastically reducing base image size compared to full Debian images. However, Alpine uses `musl` libc instead of `glibc` and doesn't ship full OpenSSL CLI/compat libraries by default. Prisma 6's Rust query engine relies on OpenSSL 3 libraries matching the container architecture/libc. Installing `libc6-compat` and `openssl` in the `base` stage and running `prisma generate` inside Alpine guarantees the `linux-musl-openssl-3.0.x` engine is downloaded and loadable at runtime.

---

## Q7: Why did you choose a liveness-only `/api/health` endpoint instead of querying PostgreSQL inside it?

**Answer:**
A Docker `HEALTHCHECK` asks: *"Is this container process alive and serving HTTP requests?"* That is a **liveness** probe.

If `/api/health` ran `SELECT 1` against external PostgreSQL:
- A temporary external database blip or maintenance window would mark the Next.js container `unhealthy`.
- `nginx`'s `depends_on: { web: { condition: service_healthy } }` would block startup.
- Frequent pings add unnecessary database connection load.

A better production pattern is keeping `/api/health` lightweight (returns HTTP `200` with no DB or secret access) and adding a separate `/api/ready` **readiness** endpoint when orchestrated under load balancers or Kubernetes.

---

## Q8: Why use `127.0.0.1` instead of `localhost` in Docker `HEALTHCHECK` commands?

**Answer:**
Inside Linux containers (especially Alpine), `localhost` can resolve to IPv6 (`::1`) while a service or server listens only on IPv4 (`0.0.0.0`). Using `127.0.0.1` explicitly guarantees IPv4 loopback and prevents confusing false-unhealthy states (`ECONNREFUSED ::1`).

---

## Q9: Why put Nginx in front of Next.js instead of exposing port `3000` directly?

**Answer:**
In production, Nginx acts as a reverse proxy providing:
1. **Single public entry point** (`80`, and later `443` for TLS termination). The Next.js container stays hidden on the internal `app_net` bridge network (`expose: ["3000"]`).
2. **Header control & security**: Sets `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, hides version (`server_tokens off`), and forwards `Host`, `X-Real-IP`, `X-Forwarded-For`, and `X-Forwarded-Proto`.
3. **Upload & timeout tuning**: Configured specifically for AIVoiceLab's `10MB` voice uploads (`client_max_body_size 15M`) and long-running external Modal TTS requests (`proxy_read_timeout 180s`).
4. **Compression & caching**: Gzip for text assets and immutable caching for `/_next/static/`.
5. **Future TLS/HTTPS termination**: Required in production because `src/lib/session.ts` sets `Secure` cookies when `NODE_ENV=production`.

---

## Q10: What happens if you forget `client_max_body_size` or `proxy_read_timeout` in Nginx?

**Answer:**
- Nginx's default `client_max_body_size` is **`1M`**. AIVoiceLab allows reference audio uploads up to **`10MB`** (`frontend/src/actions/voice-upload.tsx:61`), so users uploading valid 2–10 MB WAV/MP3 files would get HTTP **`413 Request Entity Too Large`** before the request even reaches Next.js. We set `15M` for multipart overhead.
- Nginx's default `proxy_read_timeout` is **`60s`**. Calling the external GPU-based Modal TTS endpoint (`frontend/src/actions/tts.ts:98`) can exceed 60 seconds during cold starts or long synthesis jobs, causing **`504 Gateway Time-out`**. We raised both `proxy_send_timeout` and `proxy_read_timeout` to `180s`.

---

## Q11: Why is `X-Forwarded-Proto` important specifically in this codebase?

**Answer:**
In [frontend/src/actions/checkout.ts](file:///home/srish11/Projects/ai-voice-studio/voice-studio/frontend/src/actions/checkout.ts#L33-L38), Polar checkout redirect URLs (`successUrl`, `returnUrl`) are built dynamically from request headers:
```ts
const host = headerList.get("host") ?? "localhost:3000";
const proto =
  headerList.get("x-forwarded-proto") ??
  (host.includes("localhost") ? "http" : "https");
```
Passing `Host $http_host` and `X-Forwarded-Proto $scheme` ensures Next.js generates accurate callback URLs behind Nginx (and handles non-80 host ports cleanly).

---

## Q12: Why does authentication fail over `http://<server-ip>` even when everything else works in production Docker?

**Answer:**
[frontend/src/lib/session.ts](file:///home/srish11/Projects/ai-voice-studio/voice-studio/frontend/src/lib/session.ts#L43) sets:
```ts
secure: process.env.NODE_ENV === "production",
```
Because production Docker runs with `NODE_ENV=production`, the browser receives `Set-Cookie: auth_session=...; HttpOnly; Secure; SameSite=Lax`. Browsers reject or refuse to resend `Secure` cookies over insecure HTTP origins (except `http://localhost` in modern Chromium/Firefox). The proper fix is **not** removing `Secure`, but terminating **HTTPS/TLS** at Nginx or a load balancer in deployment.

---

## Q13: Why keep PostgreSQL and the Modal GPU TTS service external rather than putting them in `compose.yaml`?

**Answer:**
1. **Modal TTS** requires GPU acceleration (CUDA / PyTorch / Chatterbox TTS) and scales to zero on serverless GPUs. Moving it onto a CPU-only app host (or EC2) would be prohibitively slow or expensive compared to keeping it on Modal.
2. **PostgreSQL** is stateful. Running it outside the stateless app Compose stack separates compute lifecycle from database durability, backups, patching, and scaling.
3. The web tier (`web` + `nginx`) stays completely stateless and disposable.

---

## Q14: What is the difference between `EXPOSE` in Dockerfile, `expose` in Compose, and `ports` in Compose?

**Answer:**
- `EXPOSE 3000` (Dockerfile): Documentation/metadata indicating which port the containerized app listens on.
- `expose: ["3000"]` (Compose): Makes port `3000` visible to **other containers** on the same Docker network (`app_net`), NOT the host.
- `ports: ["80:80"]` (Compose): Actually publishes/binds container port `80` onto the host's network interface.

---

## Q15: Why use `init: true`, `cap_drop: [ALL]`, `no-new-privileges`, and non-root `USER nextjs`?

**Answer:**
- `USER nextjs` (UID `1001`): Limits blast radius if the Node process is compromised (not root inside the container).
- `cap_drop: ["ALL"]`: Strips unnecessary Linux kernel capabilities (like `CAP_NET_RAW` or `CAP_SYS_ADMIN`). Binding port `3000` does not need elevated capabilities.
- `no-new-privileges:true`: Prevents setuid binaries or subprocesses from gaining additional privileges.
- `init: true`: Uses Tini as PID 1 so signals (`SIGTERM`) are forwarded cleanly and zombie child processes are reaped.

---

## Q16: Why did you omit `version:` from `compose.yaml` and configure log rotation?

**Answer:**
- `version:` is obsolete in the modern Compose Specification (Docker Compose v2/v5 ignores it with a deprecation warning).
- Without log rotation (`json-file` with `max-size: "10m"` and `max-file: "3"`), Docker container logs grow unbounded until they exhaust the host VM's disk space and crash running services.

---

## Q17: Why did `nginx:1.27-alpine` log `can not modify /etc/nginx/conf.d/default.conf (read-only file system?)` even though Nginx was healthy?

**Answer:**
The official `nginx:1.27-alpine` image runs `/docker-entrypoint.sh`, which launches `/docker-entrypoint.d/10-listen-on-ipv6-by-default.sh`. That script runs `touch /etc/nginx/conf.d/default.conf` to test writability before optionally enabling IPv6. Because we mount `./nginx/default.conf` read-only (`:ro`) for security, `touch` fails, the script logs an `info:` message, and exits `0`. Our config already sets `listen [::]:80;`, so the message is completely harmless. The clean secure fix (preserving `:ro`) is running Nginx directly with `entrypoint: ["nginx", "-g", "daemon off;"]` since none of the other three entrypoint scripts are used by our config.

---

## Q18: In Nginx reverse proxy configs, what is the purpose of `upstream ... { keepalive 32; }` and `proxy_set_header Connection ""`?

**Answer:**
By default, Nginx opens and closes a new TCP connection to the upstream backend (`web:3000`) for every single HTTP request. Setting `keepalive 32` in the `upstream` block keeps up to 32 idle TCP connections open per worker process. Pairing that with `proxy_http_version 1.1` and `proxy_set_header Connection ""` overrides HTTP/1.0 / `Connection: close` defaults so connections are actually reused — reducing TCP handshake overhead and latency between Nginx and Next.js.

---

## Q19: Why do we create a custom Docker bridge network (`app_net`) instead of using Docker's default `bridge` network?

**Answer:**
Docker's default `bridge` network does **not** provide automatic DNS resolution by container/service name — containers can only reach each other by ephemeral IP addresses (or legacy `--link`). A **user-defined bridge network** like `app_net` provides:
1. Built-in embedded DNS so Nginx reliably proxies to `http://web:3000` even if `web` restarts with a new IP.
2. Better network isolation — containers on other stacks cannot reach `web:3000` unless attached to `app_net`.

---

## Q20: What does `172.18.0.1` represent in the Nginx access logs when you run `curl http://127.0.0.1/api/health` on the host?

**Answer:**
When a host process curls `http://127.0.0.1:80`, Docker's port forwarding routes the packet into the `app_net` bridge network via the **bridge gateway IP** (`172.18.0.1`). That is why Nginx sees `172.18.0.1` as the peer address during local testing, and why in production behind a load balancer or reverse proxy you must configure `X-Forwarded-For` / `X-Real-IP` (and Nginx `real_ip` if needed) to preserve the true client IP.

---

## Q21: How do `interval`, `timeout`, `start_period`, and `retries` work together in a Docker `HEALTHCHECK`?

**Answer:**
- `start_period` (`25s` on `web`, `10s` on `nginx`): Grace period after container startup during which failed checks do **not** count toward `retries` (prevents false `unhealthy` states during cold start). A passing check ends `start_period` early and immediately marks the container `healthy`.
- `interval` (`30s`): How often Docker runs the check.
- `timeout` (`5s`): Maximum time allowed for one check before it counts as a failure.
- `retries` (`3`): Consecutive failures required to transition from `healthy` → `unhealthy`.

Combined with `depends_on: { web: { condition: service_healthy } }`, Compose delays starting `nginx` until `web` is genuinely serving HTTP `200` on `/api/health`.

---

## Q22: What is the difference between a container showing `Up` vs. `Up (healthy)` in `docker compose ps`?

**Answer:**
`Up` only means PID 1 inside the container has not exited — the app could still be compiling, stuck, deadlocked, or failing to bind its port. `Up (healthy)` means the configured `HEALTHCHECK` command exited `0` (for `web`, `fetch('http://127.0.0.1:3000/api/health')` returned HTTP 2xx; for `nginx`, `wget http://127.0.0.1/nginx-health` returned HTTP 2xx).

---

## Q23: How did our multi-stage build shrink AIVoiceLab's final image to `258MB` when `frontend/node_modules` alone is `974MB`?

**Answer:**
Two mechanisms worked together:
1. **Next.js `output: "standalone"`** traced only the runtime files imported by pages/routes into `.next/standalone` (`89M`), plus `.next/static` (`1.7M`) and `public` (`3.1M`) — cutting >90% of `node_modules` before Docker even creates the final stage.
2. **Multi-stage build (`runner` starts fresh from `node:22-alpine`)** discarded the `deps` and `builder` stages completely — leaving out devDependencies (`typescript`, `eslint`, `prisma` CLI), build caches, and source files.

The resulting `aivoicelab-web:local` image (`8e84e6f45d02`) reported `258MB` total disk usage in `docker images`, including Alpine Linux, OpenSSL, Node.js 22, Prisma query engine, standalone server, and static/public assets.

---

## Q24: In a multi-stage Dockerfile, why use `COPY --from=builder --chown=nextjs:nodejs ...` instead of `COPY` followed by `RUN chown -R`?

**Answer:**
Every Dockerfile instruction creates an immutable layer. Running `COPY` (owned by `root`) followed by `RUN chown -R nextjs:nodejs /app` duplicates every copied file in a second layer just to change its ownership metadata — almost doubling the size of those layers in the image and slowing down builds. Using `--chown=nextjs:nodejs` directly on `COPY` sets ownership in a single layer with zero duplication.
