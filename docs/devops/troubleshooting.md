# Troubleshooting Log

This document records **only real issues actually encountered** during implementation and verification of AIVoiceLab's Docker foundation, plus practical diagnostic commands for future container runs.

---

## Event Summary (2026-12-19)

| Problem | Root cause | Resolution |
|---|---|---|
| Missing `.env` | Compose expected a root environment file | Created the root environment configuration |
| Docker daemon inactive | Docker service wasn't running | Started Docker using systemd |
| Compose validation | Configuration needed verification | Passed with exit code 0 |
| Nginx startup log: `can not modify /etc/nginx/conf.d/default.conf (read-only file system?)` | `10-listen-on-ipv6-by-default.sh` ran `touch` on our `:ro` bind-mounted `default.conf` | **Resolved & verified**: added `entrypoint: ["nginx", "-g", "daemon off;"]` in `compose.yaml` while preserving `:ro` and `no-new-privileges:true` |

---

## Issue 1: Docker daemon unreachable (`docker info` / live image builds blocked)

- **Observed error:**
  ```text
  failed to connect to the docker API at unix:///var/run/docker.sock; check if the path is correct and if the daemon is running: dial unix /var/run/docker.sock: connect: no such file or directory
  ```
- **Additional check output:**
  - `ls -la /var/run/docker*` → `No such file or directory`
  - `docker context ls` → `default *` pointing to `unix:///var/run/docker.sock`
  - `systemctl status docker` → `System has not been booted with systemd as init system (PID 1). Can't operate.`
  - `which nginx` → `nginx` is not installed on the host.
- **Root cause:** The Docker CLI (`29.2.1`) and Compose plugin (`v5.1.0`) are installed, but no Docker daemon (Engine or Docker Desktop) is running in this environment.
- **Status:** **Resolved on host (2026-12-19)** — Docker daemon was inactive because the Docker service was not running; started Docker using `systemd`. *(Earlier check inside the non-systemd agent sandbox could not start the service.)*
- **Note:** `nginx` is still not installed directly on the host, so Nginx validation (`docker compose exec nginx nginx -t`) should run inside the `nginx` container once the stack is started.
- **Standard resolution command on systemd Linux:** Start Docker Engine (`sudo systemctl start docker`), verify with `docker info`, and run the verification commands in [README.md](file:///home/srish11/Projects/ai-voice-studio/voice-studio/docs/devops/README.md).

---

## Issue 2: `docker compose config` failed when root `.env` was missing

- **Command:** `docker compose --env-file .env.example config`
- **Observed error:**
  ```text
  env file /home/srish11/Projects/ai-voice-studio/voice-studio/.env not found: stat /home/srish11/Projects/ai-voice-studio/voice-studio/.env: no such file or directory
  ```
- **Root cause:** `compose.yaml` specifies `env_file: [{ path: .env, required: true }]`. Passing `--env-file .env.example` only changes Compose *variable interpolation*, not the service-level `env_file` path. This fail-fast behavior is intentional in production so containers do not start silently without secrets.
- **Verification / workaround used for syntax check:** Temporarily copied `.env.example` to `.env`, ran `docker compose config --quiet && docker compose config --services` (exited `0`, printed `web` and `nginx`), and immediately deleted the temporary `.env`.
- **Real fix applied (2026-12-19):** Created the root `.env` environment configuration file (copied from `.env.example` and configured for runtime). Compose validation subsequently passed with exit code `0`.
- **Reminder:** Because there is currently no root `.gitignore`, never commit the root `.env` file.

---

## Issue 3: `tsc --noEmit` printed help text via `npm --prefix frontend exec`

- **Command:** `npm --prefix frontend exec tsc -- --noEmit`
- **Observed result:** Exit code `1` — TypeScript printed its CLI help page.
- **Root cause:** Running `tsc` with `--prefix frontend` still executed `tsc` from the repository root working directory, where no `tsconfig.json` exists.
- **Fix:** Pass `-p frontend/tsconfig.json` explicitly:
  ```bash
  ./frontend/node_modules/.bin/tsc -p frontend/tsconfig.json --noEmit
  ```
- **Verification:** Exited `0` with zero errors.

---

## Issue 4: `eslint` failed to find config when invoked from repo root

- **Command:** `./frontend/node_modules/.bin/eslint ./frontend/next.config.ts ./frontend/src/app/api/health/route.ts`
- **Observed error:**
  ```text
  ESLint couldn't find an eslint.config.(js|mjs|cjs) file.
  ```
- **Root cause:** ESLint v9 searches from the current working directory (repo root), whereas `eslint.config.mjs` lives inside `frontend/`.
- **Fix:** Run via `npm --prefix frontend run lint -- next.config.ts src/app/api/health/route.ts`, which sets `cwd` to `frontend/`.

---

## Issue 5: `next build` failed in offline sandbox (`getaddrinfo EAI_AGAIN fonts.googleapis.com`)

- **Command:** `env SKIP_ENV_VALIDATION=1 npm --prefix frontend run build` (inside offline sandbox)
- **Observed error:**
  ```text
  getaddrinfo EAI_AGAIN fonts.googleapis.com
  Failed to compile.
  src/app/layout.tsx
  `next/font` error:
  Failed to fetch `Inter` from Google Fonts.
  ```
- **Root cause:** `frontend/src/app/layout.tsx` imports `Inter` from `next/font/google`, which downloads font files from `fonts.googleapis.com` during `next build`. The sandbox environment has no outbound DNS/network access.
- **Fix / verification:** Re-ran the exact same build command with outbound network enabled. Build succeeded (`exit code 0`), compiled in `54s`, passed TypeScript in `31.9s`, generated `5/5` static pages, traced standalone files in `72s`, and finalized optimization in `74s`.
- **Docker implication:** `docker build` must also have outbound internet access to Google Fonts (and npm/Alpine registries). If air-gapped builds are ever needed later, switch `Inter` to `next/font/local` with checked-in font files.

---

## Issue 6: First standalone smoke test hit `ECONNREFUSED 127.0.0.1:3099`

- **Command:** Spawned `node frontend/.next/standalone/server.js` and fetched `http://127.0.0.1:3099/api/health` after a fixed `1500ms` delay.
- **Observed error:** `TypeError: fetch failed ... connect ECONNREFUSED 127.0.0.1:3099`.
- **Root cause:** Cold startup of the standalone Next.js server took longer than `1.5s` before opening port `3099`.
- **Fix / verification:** Switched the smoke test to poll every `500ms` (with stdout/stderr logging). Server started and responded:
  - `GET /api/health` → `200 OK`, `Cache-Control: no-store, no-cache, must-revalidate`, JSON payload.
  - `GET /dashboard` → `307`, `Location: /auth/sign-in?callbackUrl=%2Fdashboard`.
- **Docker implication:** Confirms our `HEALTHCHECK --start-period=25s` gives ample startup headroom before counting failures.

---

## Security Finding: Local `next build` copies `frontend/.env` into `.next/standalone/.env`

- **Observed during inspection:** `ls -la ./frontend/.next/standalone` showed a `.env` file (`1598` bytes) matching `frontend/.env`.
- **Root cause:** Next.js copies local `.env` files into `.next/standalone` when running `next build` on a workstation that has `frontend/.env`.
- **Mitigation already in place for Docker:** Root [.dockerignore](file:///home/srish11/Projects/ai-voice-studio/voice-studio/.dockerignore) excludes `.env`, `.env.*`, `**/.env`, and `**/.env.*`, so `frontend/.env` never enters the Docker build context and cannot end up in the image. (Never commit `.next/` or copy a locally built `.next/standalone` folder to a server without checking for `.env`.)

---

## Issue 7: Nginx startup informational message (`can not modify /etc/nginx/conf.d/default.conf (read-only file system?)`)

- **Observed log line (`docker compose logs nginx`):**
  ```text
  nginx-1  | /docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
  nginx-1  | 10-listen-on-ipv6-by-default.sh: info: can not modify /etc/nginx/conf.d/default.conf (read-only file system?)
  nginx-1  | /docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
  nginx-1  | /docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
  nginx-1  | /docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
  nginx-1  | /docker-entrypoint.sh: Configuration complete; ready for start up
  ```
- **Severity:** Informational (`info:`), **not** an error. Container still starts cleanly and reports `healthy`.
- **Exact root cause (verified inside `nginx:1.27-alpine`):**
  1. [compose.yaml](file:///home/srish11/Projects/ai-voice-studio/voice-studio/compose.yaml#L50-L51) bind-mounts `./nginx/default.conf` read-only (`:ro`) at `/etc/nginx/conf.d/default.conf`.
  2. `/docker-entrypoint.sh` executes `/docker-entrypoint.d/10-listen-on-ipv6-by-default.sh` on startup.
  3. That script checks whether `/etc/nginx/conf.d/default.conf` is writable:
     ```sh
     touch /$DEFAULT_CONF_FILE 2>/dev/null || { entrypoint_log "$ME: info: can not modify /$DEFAULT_CONF_FILE (read-only file system?)"; exit 0; }
     ```
  4. Because the mount is `:ro`, `touch` fails, the script logs the message, and exits `0`.
  5. Even if writable, our [nginx/default.conf](file:///home/srish11/Projects/ai-voice-studio/voice-studio/nginx/default.conf#L8) already configures `listen [::]:80;`, and the script's SHA-1 checksum check against Alpine's packaged `default.conf` would skip modifying it anyway.
- **Other scripts in `/docker-entrypoint.d/` checked:**
  - `15-local-resolvers.envsh`: returns `0` unless `NGINX_ENTRYPOINT_LOCAL_RESOLVERS` is set.
  - `20-envsubst-on-templates.sh`: processes `/etc/nginx/templates` (not used here).
  - `30-tune-worker-processes.sh`: exits `0` unless `NGINX_ENTRYPOINT_WORKER_PROCESSES_AUTOTUNE` is set.
- **Applied secure fix (status: Resolved & Verified — 2026-12-19):**
  Added `entrypoint: ["nginx", "-g", "daemon off;"]` to the `nginx` service in [compose.yaml](file:///home/srish11/Projects/ai-voice-studio/voice-studio/compose.yaml#L44) while keeping `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` and `security_opt: ["no-new-privileges:true"]` untouched.
  - Why not remove `:ro`? Weakens container security unnecessarily.
  - Why not `NGINX_ENTRYPOINT_QUIET_LOGS=1`? Still runs `touch` and silences all other entrypoint logs.
  - Why not rename the mount to `aivoicelab.conf:ro`? `/etc/nginx/nginx.conf` uses `include /etc/nginx/conf.d/*.conf;`, so Alpine's packaged `default.conf` (`server_name localhost;`) would still load and conflict with `localhost` requests.
- **Verification commands & actual results:**
  - `docker compose config --quiet && docker compose up -d --no-deps --force-recreate nginx` → recreated cleanly in `0.8s`; `COMMAND` is `"nginx -g 'daemon of…"`.
  - `docker compose logs --no-color nginx` → started cleanly with `nginx/1.27.5` worker notices only; `10-listen-on-ipv6-by-default.sh` message completely gone.
  - `docker compose exec -T nginx nginx -t` → `syntax is ok`, `test is successful`.
  - `docker compose ps` → `voice-studio-nginx-1` `Up 18 seconds (healthy)` and `voice-studio-web-1` `Up 4 minutes (healthy)`.
  - `docker inspect` → `"Mode":"ro"`, `"RW":false`, `SecurityOpt=["no-new-privileges:true"]`.
  - HTTP checks: `/nginx-health` → `200`, `/api/health` → `200`, `/` → `200`, `/auth/sign-in` → `200`.
- **Remaining limitation / trade-off:** Bypassing `/docker-entrypoint.sh` skips template rendering (`20-envsubst-on-templates.sh`), local resolver export (`15-local-resolvers.envsh`), and worker autotune (`30-tune-worker-processes.sh`). None are used today; if added later, re-enable `/docker-entrypoint.sh`.

---

## Non-Fatal Warning Observed: Next.js 16 `middleware` Deprecation

- **Observed during `next build`:**
  ```text
  ⚠ The "middleware" file convention is deprecated. Please use "proxy" instead. Learn more: https://nextjs.org/docs/messages/middleware-to-proxy
  ```
- **Action taken:** Left `frontend/src/middleware.ts` untouched to respect the rule against modifying application business logic unnecessarily. Auth protection still works (verified `307` redirect on `/dashboard`).

---

## Quick Debugging Commands (Once Docker Daemon Is Running)

```bash
# Check container states and health
docker compose ps
docker inspect --format='{{json .State.Health}}' $(docker compose ps -q web)

# Verify no .env file leaked into the built image
docker run --rm --entrypoint sh aivoicelab-web:local -c 'ls -la /app && find /app -maxdepth 2 -name ".env*"'

# Verify running as non-root UID 1001
docker compose exec web id

# Verify Prisma query engine exists for Alpine musl
docker compose exec web ls -la /app/node_modules/.prisma/client

# Validate Nginx config syntax inside container
docker compose exec nginx nginx -t
```
