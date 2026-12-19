# Day 2 — AWS EC2 Deployment and Free HTTPS Access

**Project:** AIVoiceLab  
**Date:** 19 December 2026  
**Branch deployed:** `devops/docker-setup`  
**Region:** AWS Mumbai (`ap-south-1`)  
**Goal:** Deploy the Dockerized Next.js application to EC2 and make it reachable over HTTPS without purchasing a domain or paid hosting service.

> **Cost constraint:** The deployment was carried out with a ₹0 personal out-of-pocket requirement. AWS promotional credits may be consumed, but credits are not a spending cap. Continue checking AWS billing and resource usage. Do not upgrade the AWS account or enable paid services without reviewing the cost first.

## 1. Final architecture

```text
Browser
  |
  | HTTPS
  v
Cloudflare Quick Tunnel (cloudflared)
  |
  | outbound tunnel connection
  v
AWS EC2 — Amazon Linux 2023
  |
  | Docker bridge network: aivoicelab_app_net
  v
Nginx container (port 80)
  |
  | internal proxy to web:3000
  v
Next.js container (port 3000)
  |
  +---- External PostgreSQL database
  +---- Modal TTS service (GPU inference remains on Modal)
  +---- S3 (where configured by the existing application)
```

The Next.js app is containerized on EC2. GPU-backed TTS inference was deliberately left on Modal; it was not moved to the small EC2 instance.

## 2. AWS resources and instance configuration

- EC2 instance name: `AIVoiceLab-Server`
- Region: `ap-south-1` (Mumbai)
- Operating system: Amazon Linux 2023, x86_64
- Instance type: `t3.micro` (1 GiB RAM)
- Root volume: 8 GiB gp3
- Security group: `AIVoiceLab-EC2-SG`
- SSH inbound: TCP 22 restricted to the operator's public IP `/32`
- Key pair: `aivoicelab-ec2-key`
- IAM role: `AIVoiceLab-EC2-Role` (created and attached; no additional permissions were attached during this deployment)

No inbound HTTP/HTTPS security-group rules were needed for the Cloudflare Quick Tunnel. The Compose Nginx service maps port 80 on the EC2 host, but Cloudflare reaches it through the Docker network from `cloudflared`.

### SSH connection

From Fedora:

```bash
ssh -i ~/.ssh/aivoicelab-ec2-key.pem ec2-user@<EC2_PUBLIC_DNS>
```

The private key was kept on the local machine with restrictive permissions:

```bash
chmod 400 ~/.ssh/aivoicelab-ec2-key.pem
```

Never commit or share the private key.

## 3. EC2 preparation

System packages were updated and Docker installed:

```bash
sudo dnf update -y
sudo dnf install docker git -y
sudo systemctl enable --now docker
sudo systemctl status docker
```

Docker Compose was installed as a Docker CLI plugin because the `docker-compose-plugin` package was not available through the configured Amazon Linux 2023 package repositories. The Compose binary was installed under the user's Docker CLI plugin directory and then copied to the system-wide CLI plugin directory so that `sudo docker compose` could find it.

Buildx was also updated as a CLI plugin.

Verify:

```bash
docker compose version
sudo docker compose version
```

The Docker daemon socket is restricted. Running Docker commands as `ec2-user` without permission can return:

```text
permission denied while trying to connect to the Docker daemon socket
```

For this deployment, use `sudo docker ...` and `sudo docker compose ...`. Do not loosen socket permissions with `chmod 666`.

## 4. Clone the deployment branch

The application was cloned into `~/aivoicelab`:

```bash
mkdir -p ~/aivoicelab
cd ~/aivoicelab
git clone -b devops/docker-setup https://github.com/lost-pika/AIVoiceLab.git .
```

The repository included the Dockerfile, Compose configuration, Nginx configuration, health endpoint, and `.env.example`.

## 5. Environment configuration

The real `.env` file was securely copied from the Fedora development machine to EC2 using SCP. It was not committed to Git.

From Fedora:

```bash
scp -i ~/.ssh/aivoicelab-ec2-key.pem \
  ~/Projects/ai-voice-studio/voice-studio/.env \
  ec2-user@<EC2_PUBLIC_DNS>:~/aivoicelab/.env
```

On EC2:

```bash
chmod 600 ~/aivoicelab/.env
```

The application requires valid `DATABASE_URL` and `MODAL_API_URL` values. Other variables are used according to the existing application configuration. Do not paste secrets into terminal screenshots, documentation, Git commits, or chat.

The Compose service loads `.env` at runtime using `env_file`. `NODE_ENV` is set to production in the Compose configuration.

## 6. Docker Compose deployment

The Compose configuration runs two services:

### `web`

- Uses the image `aivoicelab-web:local`.
- Runs the Next.js production server on port 3000.
- Exposes port 3000 only to the Compose network.
- Has a health check against `/api/health`.
- Uses restart policy `unless-stopped`.
- Applies container hardening, including `no-new-privileges` and dropped capabilities.
- Uses bounded JSON-file logs.

### `nginx`

- Uses `nginx:1.27-alpine`.
- Publishes host port 80 to container port 80.
- Proxies requests to the `web` service.
- Uses the Nginx configuration mounted read-only.
- Waits for the web service health check.
- Has an Nginx health check.

The Nginx service overrides its entrypoint:

```yaml
entrypoint: ["nginx", "-g", "daemon off;"]
```

This avoids the official image entrypoint trying to modify the read-only mounted configuration.

Validate Compose:

```bash
cd ~/aivoicelab
sudo docker compose config --quiet
sudo docker compose config --services
```

Expected services:

```text
web
nginx
```

## 7. Problem: EC2 became unresponsive during the Next.js build

### What happened

The first attempt to build the application directly on the `t3.micro` instance ran for more than 20 minutes at the Next.js optimized production build step. The terminal and SSH connection became unresponsive. The EC2 instance was rebooted from the AWS Console.

The instance's AWS status checks passed, but the operating system was temporarily unresponsive.

### Likely cause

The `t3.micro` has only 1 GiB of RAM. A Next.js production build can require considerably more memory than serving an already-built application. Resource pressure was the likely cause, although an OOM event was not confirmed: no matching OOM messages were found in the checks performed after reboot.

### Mitigation

A 2 GiB swap file was created:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

It was made persistent across reboots by adding this line to `/etc/fstab`:

```text
/swapfile swap swap defaults 0 0
```

Verify:

```bash
free -h
tail -n 5 /etc/fstab
```

Swap provides additional virtual memory but is much slower than RAM. It does not turn a `t3.micro` into a suitable machine for heavy builds.

### Better deployment approach used

Instead of retrying the memory-intensive build on EC2, the already-built image was exported from Fedora and transferred to EC2.

On Fedora, verify the local image architecture and size:

```bash
sudo docker image inspect aivoicelab-web:local \
  --format 'Architecture={{.Architecture}} Size={{.Size}}'
```

The image was `amd64`, matching the x86_64 EC2 instance.

Export and compress the image on Fedora:

```bash
sudo docker save aivoicelab-web:local | gzip > /tmp/aivoicelab-web.tar.gz
ls -lh /tmp/aivoicelab-web.tar.gz
```

The resulting archive was approximately 89 MB.

Transfer it to EC2:

```bash
scp -i ~/.ssh/aivoicelab-ec2-key.pem \
  /tmp/aivoicelab-web.tar.gz \
  ec2-user@<EC2_PUBLIC_DNS>:~/aivoicelab/
```

Load it on EC2:

```bash
cd ~/aivoicelab
gunzip -c aivoicelab-web.tar.gz | sudo docker load
```

Docker confirmed:

```text
Loaded image: aivoicelab-web:local
```

Start the stack without building on EC2:

```bash
sudo docker compose up -d --no-build
```

Docker pulled `nginx:1.27-alpine`, created the application network, and started both containers. The `web` container became healthy and Nginx started successfully.

**Lesson:** Build resource-intensive images on a machine with sufficient resources or in CI, then deploy the resulting image to a small EC2 host. Avoid repeatedly compiling a large Next.js app on a 1 GiB instance.

## 8. Verification

Check container state:

```bash
sudo docker compose ps
```

Observed result:

- `aivoicelab-web-1`: Up and healthy
- `aivoicelab-nginx-1`: Up and healthy
- Nginx published port 80; Next.js port 3000 remained internal to the Docker network.

Test Nginx and the homepage locally on EC2:

```bash
curl -I http://localhost/
```

Test the health endpoint:

```bash
curl -i http://localhost/api/health
```

The health endpoint returned HTTP 200 and a JSON response similar to:

```json
{
  "status": "ok",
  "service": "frontend",
  "timestamp": "..."
}
```

The public homepage and sign-in page were also opened successfully through the HTTPS tunnel.

## 9. Free HTTPS using Cloudflare Quick Tunnel

No Cloudflare account or custom domain was needed for this temporary test tunnel.

The `cloudflared` container was run on the same Docker network as Nginx:

```bash
sudo docker run --rm \
  --network aivoicelab_app_net \
  cloudflare/cloudflared:latest \
  tunnel --no-autoupdate \
  --url http://nginx:80
```

Cloudflare printed a temporary URL ending in:

```text
.trycloudflare.com
```

The tunnel's connectivity pre-checks passed, and the public website loaded over HTTPS.

### How it works

1. The `cloudflared` process on EC2 initiates an outbound connection to Cloudflare.
2. Cloudflare provides a public HTTPS hostname for the Quick Tunnel.
3. A visitor connects to that HTTPS hostname.
4. Cloudflare sends the request through the established tunnel to `cloudflared`.
5. `cloudflared` forwards it to `http://nginx:80` on the Docker network.
6. Nginx proxies the request to the Next.js `web` container on port 3000.

The tunnel avoids the need to expose EC2 port 80 or 443 publicly in the security group. The connection from `cloudflared` to Nginx is internal to the Docker network.

### Important limitations

- Quick Tunnels are for testing and experimentation, not production uptime.
- The command runs in the foreground. Keep its terminal/process running.
- Pressing `Ctrl+C`, stopping the container, or stopping EC2 terminates the tunnel.
- After starting EC2 again, the tunnel does not automatically resume. Run the command again.
- A newly created Quick Tunnel generally receives a new random hostname. Do not rely on the old URL being reused.
- The URL is public. Keep application authentication enabled and do not treat the random URL as access control.
- The `cloudflared:latest` image was used for this exercise. For repeatable production deployments, pin and manage versions deliberately.

## 10. What happens when EC2 is stopped and started?

| Action | Expected result |
|---|---|
| Stop EC2 | Website becomes unavailable; the running Quick Tunnel ends |
| Start EC2 later | EC2 starts, but the old Quick Tunnel is not restored |
| Start/check Docker Compose | App and Nginx should run according to their restart policy; verify with `sudo docker compose ps` |
| Run the Quick Tunnel command again | A new temporary hostname is generally issued |
| Open the previous URL | Do not expect it to work; use the newly printed URL |

After restarting EC2:

```bash
cd ~/aivoicelab
sudo docker compose ps
```

If needed:

```bash
sudo docker compose up -d --no-build
```

Then start a new Quick Tunnel using the command in Section 9.

Stopping EC2 reduces compute usage, but it does not eliminate every possible AWS charge. EBS storage remains allocated and may continue to incur charges. Public IPv4 and other resources can also have separate costs. Monitor AWS billing and credits; a budget alert is not a spending cap.

## 11. Issues encountered and fixes — summary

| Issue | Cause / finding | Fix |
|---|---|---|
| `docker-compose-plugin` package unavailable | Package not available in configured AL2023 repositories | Installed Compose as a Docker CLI plugin manually |
| `sudo docker compose` could not find Compose initially | Plugin was only in the user's home directory | Copied plugin to the system-wide Docker CLI plugin directory |
| Buildx version was old | Existing plugin version was outdated | Installed a newer Buildx plugin manually |
| Docker command permission denied | `ec2-user` did not have access to Docker daemon socket | Used `sudo docker` / `sudo docker compose` |
| EC2 became unresponsive during Next.js build | Likely memory pressure on 1 GiB `t3.micro`; OOM was not confirmed | Rebooted, configured 2 GiB swap, then avoided remote build |
| Next.js build on EC2 was too resource-intensive | Small instance not suitable for this build | Exported the already-built amd64 image from Fedora, copied it to EC2, loaded it and ran Compose with `--no-build` |
| Nginx official entrypoint could conflict with read-only config mount | Entrypoint scripts may attempt config changes | Overrode entrypoint with `nginx -g 'daemon off;'` |
| Public website needed HTTPS without buying a domain | No custom domain/account available and no spending allowed | Used an account-less Cloudflare Quick Tunnel for temporary HTTPS |

## 12. Interview concepts learned

Be prepared to explain:

1. **EC2:** A virtual server in AWS. Instance type determines compute and memory capacity.
2. **Security groups:** Stateful virtual firewalls controlling inbound and outbound traffic for an instance.
3. **SSH key pair:** Public-key authentication used to connect securely to EC2.
4. **IAM role:** An identity attached to an AWS service such as EC2 so it can obtain temporary AWS credentials for authorized actions. A role only grants access when suitable permissions are attached.
5. **Docker image vs container:** An image is the packaged template; a container is a running instance of that image.
6. **Docker Compose:** Defines and runs multiple related containers and their networks, dependencies, health checks and configuration.
7. **Reverse proxy:** Nginx receives requests and forwards them to the internal Next.js service.
8. **Container health check:** A recurring test used to determine whether a container is healthy, not merely whether its process exists.
9. **Swap:** Disk-backed virtual memory used when RAM is insufficient; it is slower than RAM.
10. **Cloudflare Tunnel:** An outbound tunnel from an origin machine to Cloudflare, allowing Cloudflare to route public requests to an internal service without opening an inbound origin port.
11. **CI/CD lesson:** Build the image in CI or on a capable machine, then deploy the same tested artifact to the server.

## 13. Day 2 completion checklist

- [x] EC2 instance provisioned in Mumbai
- [x] SSH access configured with a private key
- [x] Docker and Docker Compose installed
- [x] Repository deployment branch cloned
- [x] Runtime `.env` copied securely and permission-restricted
- [x] Persistent swap configured
- [x] Docker image transferred from Fedora to EC2
- [x] Compose stack started without rebuilding on EC2
- [x] Nginx and Next.js containers healthy
- [x] Local homepage and health endpoint returned HTTP 200
- [x] Public homepage and sign-in page tested over HTTPS
- [x] Free temporary Cloudflare Quick Tunnel established

**Day 2 outcome:** AIVoiceLab was deployed successfully to AWS EC2 using Docker Compose, with Nginx as a reverse proxy and temporary HTTPS access through Cloudflare Quick Tunnel. The Next.js image was built on Fedora and transferred to EC2 to avoid resource exhaustion on the small instance.

**Next:** Day 3 — CI/CD with GitHub Actions. Automate image build, validation and deployment while preserving the ₹0 personal spending constraint.
