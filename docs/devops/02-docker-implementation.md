# 02 — Docker Implementation (Line-by-Line Guide)

This document walks through the exact implementation of [frontend/Dockerfile](file:///home/srish11/Projects/ai-voice-studio/voice-studio/frontend/Dockerfile), [frontend/next.config.ts](file:///home/srish11/Projects/ai-voice-studio/voice-studio/frontend/next.config.ts), [.dockerignore](file:///home/srish11/Projects/ai-voice-studio/voice-studio/.dockerignore), and [frontend/src/app/api/health/route.ts](file:///home/srish11/Projects/ai-voice-studio/voice-studio/frontend/src/app/api/health/route.ts).

---

## 1. Status

| Component | Status |
|---|---|
| `frontend/next.config.ts` (`output: "standalone"`) | **Tested — Passed** (`next build --webpack` exited `0`) |
| `frontend/src/app/api/health/route.ts` | **Tested — Passed** (compiled as `ƒ`, returned `200 OK` on standalone `server.js`) |
| `.dockerignore` (root) | Implemented (blocks local `frontend/.env` from build context) |
| `.env.example` (root, variable names only) | Implemented (18 variable names, empty values) |
| `frontend/Dockerfile` | **Tested — Passed** (built `aivoicelab-web:local`, ID `8e84e6f45d02`, `258MB`) |

### Measured Standalone Output & Docker Image Size

| Artifact | Measured Size |
|---|---|
| `frontend/node_modules` (full local) | **`974M`** |
| `frontend/.next/standalone` | **`89M`** |
| `frontend/.next/static` | **`1.7M`** |
| `frontend/public` | **`3.1M`** |
| Built image `aivoicelab-web:local` (`8e84e6f45d02`) | **`258MB`** (reported `DISK USAGE` by `docker images`) |

Prisma Client tracing was confirmed in `frontend/.next/standalone/node_modules/.prisma/client/` (`default.js`, `index.js`, `package.json`, `schema.prisma`, and query engine binary). Note that locally built `.next/standalone/` also contained a `.env` file copied from `frontend/.env`; in Docker builds, our root `.dockerignore` blocks `**/.env` and `**/.env.*` so local credentials never enter the image.

---

## 2. Why `output: "standalone"` in `next.config.ts`?

In [frontend/next.config.ts](file:///home/srish11/Projects/ai-voice-studio/voice-studio/frontend/next.config.ts):

```ts
const nextConfig: NextConfig = {
  output: "standalone",
  turbopack: {
    root: path.join(__dirname),
  },
};
```

- We kept the existing `turbopack.root` configuration untouched so existing dev behavior is preserved.
- With `output: "standalone"`, Next.js uses `@vercel/nft` (Node File Tracing) during `next build` to analyze imports and emit a self-contained `.next/standalone` folder containing:
  - A minimal `server.js` HTTP server (replaces `next start`).
  - Only the subset of `node_modules` actually required at runtime.
- Per Next.js 16 documentation (`frontend/node_modules/next/dist/docs/01-app/03-api-reference/05-config/01-next-config-js/output.md`), Next.js intentionally does **not** copy `public/` or `.next/static/` into `.next/standalone/`. We copy both explicitly in the `runner` stage.

---

## 3. Line-by-Line Walkthrough of `frontend/Dockerfile`

### Stage 1: `base`

```dockerfile
# syntax=docker/dockerfile:1

FROM node:22-alpine AS base
RUN apk add --no-cache libc6-compat openssl
WORKDIR /app
```

| Line | Purpose |
|---|---|
| `# syntax=docker/dockerfile:1` | Enables the modern BuildKit Dockerfile frontend syntax. |
| `FROM node:22-alpine AS base` | Official Node.js 22 LTS image on Alpine Linux (matches local `v22.22.0`). Named `base` so subsequent stages inherit from it. |
| `RUN apk add --no-cache libc6-compat openssl` | Installs glibc compatibility and OpenSSL 3 libraries/CLI required on Alpine `musl` for Next.js and Prisma 6 (`@prisma/client` `^6.17.1`). `--no-cache` avoids storing the apk index inside the image layer. |
| `WORKDIR /app` | Sets the default working directory for all derived stages. |

### Stage 2: `deps`

```dockerfile
FROM base AS deps
COPY frontend/package.json frontend/package-lock.json ./
COPY frontend/prisma ./prisma
RUN npm ci
```

| Line | Purpose & Why It Matters |
|---|---|
| `COPY frontend/package.json frontend/package-lock.json ./` | Copies only dependency manifests first to maximize layer caching. |
| `COPY frontend/prisma ./prisma` | **Critical repo-specific detail:** `frontend/package.json` defines `"postinstall": "prisma generate"`. Copying `prisma/schema.prisma` *before* `npm ci` ensures `postinstall` finds the schema and generates the Alpine (`linux-musl-openssl-3.0.x`) Prisma Client right during installation. |
| `RUN npm ci` | Performs a deterministic, reproducible install strictly from `package-lock.json` (fails if `package.json` and lockfile drift, unlike `npm install`). |

### Stage 3: `builder`

```dockerfile
FROM base AS builder
ENV NEXT_TELEMETRY_DISABLED=1
COPY --from=deps /app/node_modules ./node_modules
COPY frontend/ ./
RUN SKIP_ENV_VALIDATION=1 npm run build
```

| Line | Purpose & Why It Matters |
|---|---|
| `ENV NEXT_TELEMETRY_DISABLED=1` | Disables Next.js anonymous build telemetry. |
| `COPY --from=deps /app/node_modules ./node_modules` | Reuses the installed dependencies + generated Prisma Client from `deps`. |
| `COPY frontend/ ./` | Copies frontend source code (`src/`, `public/`, `prisma/`, configs). `.dockerignore` blocks `node_modules`, `.next`, and `.env*`. |
| `RUN SKIP_ENV_VALIDATION=1 npm run build` | Executes `next build --webpack` (as defined in `frontend/package.json`). `frontend/src/env.js` explicitly supports `SKIP_ENV_VALIDATION` for Docker builds (`skipValidation: !!process.env.SKIP_ENV_VALIDATION`). Scoping it directly on the `RUN` line prevents it from persisting in any stage's `ENV`. |

> **Security check:** Zero secrets are passed as `ARG` or `ENV`. Real credentials (`DATABASE_URL`, `MODAL_*`, `AWS_*`, `POLAR_*`, `BETTER_AUTH_SECRET`) are supplied only at container runtime.

> **Build-time network note:** `frontend/src/app/layout.tsx` imports `Inter` from `next/font/google`. Building the Docker image requires outbound access to Google Fonts during `next build` so Next.js can download and self-host the font files.

### Stage 4: `runner`

```dockerfile
FROM base AS runner
ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV PORT=3000
ENV HOSTNAME=0.0.0.0

RUN addgroup --system --gid 1001 nodejs \
    && adduser --system --uid 1001 nextjs \
    && mkdir -p .next \
    && chown nextjs:nodejs .next

COPY --from=builder --chown=nextjs:nodejs /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs
EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=5s --start-period=25s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:' + (process.env.PORT || 3000) + '/api/health').then((r) => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

CMD ["node", "server.js"]
```

| Line | Purpose & Why It Matters |
|---|---|
| `ENV NODE_ENV=production` | Enables React/Next.js production optimizations and Prisma error-only logging (`src/server/db.ts`). |
| `ENV PORT=3000` / `ENV HOSTNAME=0.0.0.0` | Forces Next.js standalone `server.js` to listen on all container interfaces instead of loopback only, so Nginx can reach `web:3000` across the Docker network. |
| `addgroup` / `adduser` | Creates unprivileged system group/user `nodejs:nextjs` (`1001:1001`). |
| `mkdir -p .next && chown nextjs:nodejs .next` | Ensures `.next` itself is owned by `nextjs` before copying `.next/static`, allowing runtime cache writes if needed. |
| `COPY --from=builder --chown=nextjs:nodejs ...` | Copies `public/`, traced standalone server, and static chunks directly with non-root ownership (avoids a slow, image-bloating extra `chown -R` layer). |
| `USER nextjs` | Drops root privileges before executing the server and health check. |
| `EXPOSE 3000` | Documents the listening container port (does not publish to host). |
| `HEALTHCHECK` | Uses Node.js 22's built-in `fetch` against `http://127.0.0.1:3000/api/health` — avoids installing `curl` or `wget` in the final image. Uses `127.0.0.1` instead of `localhost` to prevent IPv6 resolution mismatches inside containers. |
| `CMD ["node", "server.js"]` | Exec-form startup directly runs the Next.js standalone server so `SIGTERM` is delivered cleanly. |

---

## 4. Health Check Endpoint Design

[frontend/src/app/api/health/route.ts](file:///home/srish11/Projects/ai-voice-studio/voice-studio/frontend/src/app/api/health/route.ts):
- Route: `GET /api/health`
- `export const dynamic = "force-dynamic";` — prevents Next.js from statically caching the health response at build time.
- Returns HTTP `200` with JSON `{ status: "ok", service: "frontend", timestamp, uptimeSeconds }` and `Cache-Control: no-store, no-cache, must-revalidate`.
- Does **not** import `~/env` or `~/server/db`, so it:
  - Never leaks environment variables or database error details.
  - Acts as a lightweight **liveness probe** (checks whether the Next.js HTTP server process is alive and responsive, without hammering the external PostgreSQL pool or blocking startup on transient external outages).
- Bypasses [frontend/src/middleware.ts](file:///home/srish11/Projects/ai-voice-studio/voice-studio/frontend/src/middleware.ts), whose matcher is strictly `["/dashboard/:path*", "/auth/:path*"]`.

---

## 5. Alternative Approaches Considered

| Alternative | Why Not Selected |
|---|---|
| Single-stage Dockerfile running `npm start` | Ships `devDependencies`, full `node_modules`, TypeScript, and source files — much larger image and attack surface. |
| `node:22-slim` (Debian) instead of `node:22-alpine` | Larger base image; Alpine works cleanly with Prisma 6 once `openssl` and `libc6-compat` are installed. (Keep Debian slim in mind as a fallback if a future native dependency hits musl issues.) |
| `npm ci --ignore-scripts` + manual `npx prisma generate` | Viable, but copying `frontend/prisma` before `npm ci` keeps the existing `postinstall` workflow intact and self-documenting. |
| Installing `curl` for `HEALTHCHECK` | Unnecessary extra package and attack surface when Node 22 already ships global `fetch`. |
| DB-querying health check (`SELECT 1`) in `HEALTHCHECK` | Turns an external database blip into a container restart loop and blocks Nginx startup. Better as a separate `/api/ready` readiness probe if needed later. |
| Passing `DATABASE_URL` / `MODAL_API_URL` as `ARG` | Violates security best practices — risks exposing secrets via build cache or image history. |
| Containerizing PostgreSQL or Modal TTS | Explicitly out of scope; both remain external managed services (GPU TTS stays on Modal, never migrated to EC2). |

---

## 6. Milestone Verification Checklist

- [x] `frontend/next.config.ts` updated with `output: "standalone"` while preserving `turbopack.root`.
- [x] `frontend/src/app/api/health/route.ts` added without touching business logic or middleware.
- [x] Standalone build verified (`89M` vs `974M` `node_modules`), Prisma client tracing verified, and `server.js` smoke test passed.
- [x] ESLint and TypeScript checks passed on changed files.
- [x] Root `.dockerignore` excludes secrets, `node_modules`, `.next`, `.git`, `backend/`, and docs.
- [x] Root `.env.example` contains exact variable names only (no values/credentials).
- [x] Multi-stage `frontend/Dockerfile` uses non-root user, Prisma-safe `postinstall`, zero secret `ARG`/`ENV`, and built-in `HEALTHCHECK`.
- [x] Live `docker build` completed (`aivoicelab-web:local`, ID `8e84e6f45d02`, reported disk usage `258MB`) and container reported `healthy`.
