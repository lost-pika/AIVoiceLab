# 01 — Docker Fundamentals (Applied to AIVoiceLab)

This guide explains the core Docker concepts **actually used** in AIVoiceLab's containerization setup, using plain language and concrete examples from this repository.

---

## 1. Image vs. Container

- **Docker Image**: A read-only, immutable blueprint containing the operating system userspace, runtime (`node:22-alpine`), application artifacts (`.next/standalone`), and startup metadata (`CMD ["node", "server.js"]`).
- **Docker Container**: A running (or stopped) isolated process created from an image, with a thin writable layer on top.

In this project:
- `aivoicelab-web:local` is the image built from [frontend/Dockerfile](file:///home/srish11/Projects/ai-voice-studio/voice-studio/frontend/Dockerfile).
- `nginx:1.27-alpine` is an official pre-built image pulled from Docker Hub.
- Docker Compose runs one container for `web` and one container for `nginx`.

---

## 2. Dockerfile Layers & Build Cache

Every instruction in a `Dockerfile` (`FROM`, `RUN`, `COPY`, `ENV`, etc.) creates an immutable **layer**. Docker caches each layer and only rebuilds from the first layer whose inputs changed.

That is why [frontend/Dockerfile](file:///home/srish11/Projects/ai-voice-studio/voice-studio/frontend/Dockerfile) orders instructions from **least-frequently changed** to **most-frequently changed**:

1. Base OS + system libraries (`node:22-alpine`, `apk add libc6-compat openssl`) — rarely changes.
2. Package manifests and Prisma schema (`package.json`, `package-lock.json`, `prisma/`) — changes only when dependencies or schema change.
3. `npm ci` — expensive layer, reused whenever manifests/schema are unchanged.
4. Application source (`COPY frontend/ ./`) and `npm run build` — changes on every code edit.

> **Key insight:** If you ran `COPY frontend/ ./` *before* `npm ci`, changing a single CSS file would invalidate the cache and force Docker to reinstall all npm packages from scratch.

---

## 3. Build Context & `.dockerignore`

When you run `docker build -f frontend/Dockerfile .` (or `docker compose build` with `context: .`), Docker sends files from the **build context** (`.`, the repository root) to the Docker daemon (BuildKit).

Without a root [.dockerignore](file:///home/srish11/Projects/ai-voice-studio/voice-studio/.dockerignore), Docker would transmit:
- `frontend/node_modules` (hundreds of MB of host-platform dependencies)
- `backend/` (Python virtual environments and TTS files unrelated to the Next.js image)
- `frontend/.env` (**critical security risk** — local secrets entering build context)
- `.git/` (repository history)
- `frontend/.next/` (stale local build artifacts)

Our root `.dockerignore` strips all of those before the build even starts, making builds faster and preventing accidental secret leakage.

> **Why is `.dockerignore` at the repository root?** Docker reads `.dockerignore` from the root of the **build context**. Because our Compose file uses `context: .`, the root `.dockerignore` is guaranteed to apply.

---

## 4. Multi-Stage Builds

A single-stage Dockerfile ships everything used during compilation (TypeScript, ESLint, `devDependencies`, Prisma CLI, source code, npm cache) inside the final image.

A **multi-stage build** uses multiple `FROM ... AS <name>` sections and copies only the final runtime output into a clean final stage:

```mermaid
flowchart LR
    B["base<br/>(node:22-alpine + openssl + libc6-compat)"] --> D["deps<br/>(package*.json + prisma/ + npm ci)"]
    B --> BU["builder<br/>(source + next build --webpack)"]
    D -->|"node_modules"| BU
    B --> R["runner<br/>(non-root nextjs user)"]
    BU -->|".next/standalone<br/>.next/static<br/>public"| R
```

Benefits:
- **Smaller attack surface**: No build tools, source `.ts`/`.tsx` files, or `devDependencies` exist in `runner`.
- **Smaller image size**: Only Next.js traced runtime files are copied.
- **No secret persistence**: Build-time flags like `SKIP_ENV_VALIDATION=1` are never carried into `runner`.

---

## 5. Alpine Linux & `musl` Compatibility

Our base image is `node:22-alpine`, which matches the local Node.js major version (`v22.22.0`) while using Alpine Linux (small footprint, `apk` package manager).

Alpine uses **`musl` libc** instead of GNU `glibc`. That causes two practical implications for this repo:
1. `libc6-compat` provides compatibility shims for Node packages expecting `glibc` symbols.
2. `openssl` provides the OpenSSL 3 libraries/CLI needed by Prisma 6's query engine (`@prisma/client` `^6.17.1`, `prisma` `^6.19.2`).

Because `prisma generate` runs *inside* the Alpine `deps` stage, Prisma downloads the correct `linux-musl-openssl-3.0.x` query engine binary rather than reusing the host machine's `rhel-openssl-3.0.x` binary.

---

## 6. Build-Time vs. Runtime Configuration

| Phase | Example in AIVoiceLab | Where it belongs |
|---|---|---|
| **Build time** | `SKIP_ENV_VALIDATION=1`, `NEXT_TELEMETRY_DISABLED=1` | Scoped build command or builder `ENV` |
| **Runtime** | `DATABASE_URL`, `MODAL_API_URL`, `MODAL_PROXY_TOKEN_SECRET`, `AWS_SECRET_ACCESS_KEY`, `POLAR_WEBHOOK_SECRET` | `compose.yaml` `env_file: .env` (never `ARG`, never `COPY .env`) |

> **Why never pass secrets as Docker `ARG` or `ENV` during build?** Build `ARG` values can leak into image metadata (`docker history`) and layer caches. Runtime `env_file` injects them only when the container starts.

> **Important Next.js caveat (`NEXT_PUBLIC_*`):** In this repository, `NEXT_PUBLIC_POLAR_ENABLED` is read inside client components (`add-credits-modal.tsx` and `CustomerPortalRedirect.tsx`). Next.js inlines `NEXT_PUBLIC_*` variables at **build time** — they are public flags, not secrets. Because we do not pass build args in this initial foundation, `NEXT_PUBLIC_POLAR_ENABLED` defaults to `"false"` during the Docker build.

---

## 7. PID 1, Signals, and Non-Root Users

- **Non-root user (`USER nextjs`)**: Containers share the host Linux kernel. Running as UID `1001` (`nextjs`) instead of `root` (UID `0`) enforces least privilege if the app is ever compromised.
- **Exec form `CMD ["node", "server.js"]`**: Runs `node` directly instead of wrapping it in `/bin/sh -c`, so signals like `SIGTERM` reach the Node.js process properly during `docker stop`.
- **`init: true` in Compose**: Adds a tiny init process (Tini) as PID 1 to reliably forward signals and reap zombie processes.

---

## 8. Networking & Port Exposure

- **`EXPOSE 3000`** (in Dockerfile) and **`expose: ["3000"]`** (in Compose): Metadata/internal-network exposure only. The host cannot connect directly to port `3000`.
- **`ports: ["80:80"]`** (only on `nginx`): Publishes port `80` on the host and routes traffic into the private Docker bridge network (`app_net`), where Docker's embedded DNS resolves the service name `web` to the Next.js container's IP address.

---

## 9. Health Checks & Dependency Ordering

A container being **"running"** does not mean the server inside it is ready to answer HTTP requests.

- `HEALTHCHECK` runs a command inside the container periodically (`interval: 30s`).
- Docker marks the container `starting` → `healthy` (or `unhealthy` after `retries: 3` consecutive failures).
- `nginx` uses `depends_on: { web: { condition: service_healthy } }` so Nginx waits until Next.js responds `200 OK` on `/api/health` before starting.

---

## 10. Milestone Checklist

- [x] Explained image vs. container using project artifacts.
- [x] Explained layer caching and `.dockerignore` context rules.
- [x] Included Mermaid multi-stage build diagram.
- [x] Documented Alpine/`musl` implications for Prisma 6.
- [x] Documented build-time vs. runtime configuration and `NEXT_PUBLIC_*` behavior.
- [x] Documented non-root execution, PID 1 signals, networking, and health checks.
