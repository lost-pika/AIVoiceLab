# Day 4 — Monitoring, Logging and Resource Optimization

## 1. Objectives

The objective of Day 4 was to understand how to monitor a Dockerized application running on AWS EC2, inspect application and reverse-proxy logs, monitor server resources, identify unnecessary Docker resources, and verify application health after cleanup.

## 2. Docker Container Monitoring

Command:

```bash
sudo docker stats --no-stream
```

This command provides a snapshot of container resource utilization.

Metrics inspected:

- CPU usage: percentage of CPU currently consumed.
- Memory usage: memory consumed relative to the container's limit.
- Network I/O: bytes received and transmitted.
- Block I/O: disk read and write activity.
- PIDs: number of processes running inside the container.

The EC2 instance has approximately 913 MiB of usable memory available to Docker.

The Cloudflare Tunnel container was also identified during this inspection. Since the temporary tunnel was no longer required, it was stopped.

## 3. Application and Nginx Logs

### Next.js application logs

```bash
sudo docker logs --tail 50 aivoicelab-web-1
```

The application startup logs showed:

```text
Next.js 16.2.1
Local: http://localhost:3000
Network: http://0.0.0.0:3000
Ready
```

No startup errors were observed in the inspected output.

### Nginx logs

```bash
sudo docker logs --tail 30 aivoicelab-nginx-1
```

Nginx access logs showed successful application requests, including:

- Homepage requests.
- Dashboard API requests.
- Authentication redirects.
- Audio file requests.

HTTP 206 responses indicate partial-content responses, commonly used for media streaming. HTTP 304 indicates that a cached resource has not changed.

A favicon request returned HTTP 404, indicating that the requested favicon resource was unavailable.

### Search for Nginx errors and warnings

```bash
sudo docker logs --since 1h aivoicelab-nginx-1 2>&1 | grep -iE 'error|warn|crit|alert|emerg'
```

No matching entries were returned during the inspected period.

Docker logs were used instead of directly tailing the Nginx log file because container logs are available through Docker's logging interface.

## 4. Host Memory Monitoring

Command:

```bash
free -h
```

Observed snapshot:

| Metric | Value |
|---|---:|
| Total RAM | 913 MiB |
| Used RAM | 330 MiB |
| Free RAM | 105 MiB |
| Available RAM | 438 MiB |
| Total swap | 2 GiB |
| Used swap | 18 MiB |

Linux uses otherwise-unused RAM for filesystem cache and buffers. Therefore, `available` is generally more useful than `free` when assessing whether the system has memory available for new workloads.

A 2 GiB swap file had previously been configured to provide additional virtual memory and reduce the risk of immediate memory exhaustion on the small EC2 instance.

Swap is slower than RAM and should not be treated as a replacement for sufficient physical memory.

## 5. Disk Utilization

Command:

```bash
df -h /
```

Before cleanup, root filesystem usage was approximately 78%.

After Docker build-cache cleanup and unused image removal:

| Metric | Final value |
|---|---:|
| Total disk | 8.0 GB |
| Used disk | 4.6 GB |
| Available disk | 3.4 GB |
| Utilization | 58% |

## 6. Docker Storage Analysis

Command:

```bash
sudo docker system df
```

Before cleanup, Docker reported approximately 2.198 GB of build cache.

The EC2 deployment now pulls prebuilt images from GitHub Container Registry rather than building the application image locally.

Therefore, unused Docker build cache could be safely reclaimed.

Command:

```bash
sudo docker builder prune -f
```

Result: approximately 2.198 GB of build cache reclaimed.

### Unused image cleanup

The following resources were also reviewed and cleaned up:

- `aivoicelab-web:local`: old manually transferred local image.
- `cloudflare/cloudflared:latest`: unused tunnel image.
- `ghcr.io/lost-pika/aivoicelab-web:latest`: old image tag that was not needed for the current deployment or rollback.

The currently deployed SHA-tagged image and previous SHA-tagged deployment image were retained.

The active Nginx image was also retained.

### Final Docker storage snapshot

```text
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          3         2         396MB     257.9MB
Containers      2         2         2B        0B
Local Volumes   0         0         0B        0B
Build Cache     5         0         0B        0B
```

The reclaimable image space was left untouched because image layers may be shared with active images.

## 7. Final Container Health Verification

Command:

```bash
sudo docker compose ps
```

Final state:

| Container | Image | Status |
|---|---|---|
| aivoicelab-web-1 | GHCR SHA-tagged application image | Healthy |
| aivoicelab-nginx-1 | nginx:1.27-alpine | Healthy |

The application container uses the image associated with commit:

```text
9988b27
```

The previous deployment image was retained for rollback.

## 8. Application Health Endpoint Verification

### Homepage

```bash
curl -I http://localhost/
```

Result:

```text
HTTP/1.1 200 OK
Server: nginx
X-Powered-By: Next.js
```

### Application health endpoint

```bash
curl -i http://localhost/api/health
```

Result:

```json
{
  "status": "ok",
  "service": "frontend",
  "timestamp": "2026-12-19T21:57:47.734Z",
  "uptimeSeconds": 684
}
```

HTTP status: `200 OK`.

Both the homepage and health endpoint were successfully served through Nginx.

## 9. Important Docker Monitoring and Cleanup Commands

| Command | Purpose |
|---|---|
| `docker stats` | Monitor live container resource usage |
| `docker logs` | Inspect container logs |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker images` | List local images |
| `docker system df` | Inspect Docker storage usage |
| `docker builder prune` | Remove unused build cache |
| `docker image inspect` | Inspect image metadata |
| `docker compose ps` | Check Compose service status |
| `df -h` | Monitor filesystem usage |
| `free -h` | Monitor memory and swap |

## 10. Key Learnings

1. Container health checks help verify whether a service is operational.
2. Docker logs provide a centralized way to inspect application and reverse-proxy output.
3. Linux's available-memory metric is more useful than free memory alone.
4. Docker build cache can consume substantial disk space.
5. Unused images should be inspected before removal.
6. Deployment-specific image tags provide traceability and support rollback.
7. Resource cleanup should never remove images or containers currently required by production.
8. Health endpoints provide a simple way to verify application availability.
9. Monitoring must be performed regularly because small EC2 instances have limited memory and storage.

## 11. Final Day 4 Outcome

Day 4 monitoring and resource optimization were completed.

- Both application containers remained healthy.
- Homepage returned HTTP 200.
- Application health endpoint returned HTTP 200.
- Approximately 2.198 GB of Docker build cache was reclaimed.
- Disk utilization decreased from approximately 78% to 58%.
- Unnecessary images were removed.
- Current and previous deployment images were retained.

**Result:** The Dockerized application was verified after monitoring and cleanup, with 3.4 GB of disk space available.