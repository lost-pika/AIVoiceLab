# syntax=docker/dockerfile:1

# ==============================================================================
# Stage 1: Base runtime image (Node.js 22 on Alpine Linux)
# Installs libc6-compat and OpenSSL required by Next.js and Prisma 6 on musl.
# ==============================================================================
FROM node:22-alpine AS base
RUN apk add --no-cache libc6-compat openssl
WORKDIR /app

# ==============================================================================
# Stage 2: Dependencies installer
# Copies package manifests and Prisma schema before `npm ci` so the package.json
# `postinstall` script (`prisma generate`) succeeds and stays layer-cached.
# ==============================================================================
FROM base AS deps
COPY frontend/package.json frontend/package-lock.json ./
COPY frontend/prisma ./prisma
RUN npm ci

# ==============================================================================
# Stage 3: Production builder
# Runs `next build --webpack` with standalone output enabled.
# SKIP_ENV_VALIDATION=1 is scoped to this command only so no secrets are passed
# as Docker build arguments or baked into image layers.
# ==============================================================================
FROM base AS builder
ENV NEXT_TELEMETRY_DISABLED=1
COPY --from=deps /app/node_modules ./node_modules
COPY frontend/ ./
RUN SKIP_ENV_VALIDATION=1 npm run build

# ==============================================================================
# Stage 4: Minimal production runner
# Copies only traced standalone server files, static assets, and public files.
# Runs as a non-root user (`nextjs`, UID 1001).
# ==============================================================================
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
