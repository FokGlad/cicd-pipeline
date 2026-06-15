# 05 — Portainer Deployment

## Stack Configuration

```yaml
# docker-compose.yml (managed by Portainer)
version: "3.8"
services:
  my-app:
    image: registry.local/my-app:latest
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      - NODE_ENV=production
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:80/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    deploy:
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
      rollback_config:
        parallelism: 1
        delay: 10s
```

## Webhook Setup

1. In Portainer, go to **Stacks** → **my-app** → **Webhooks**
2. Copy the webhook URL
3. Add it to GitHub Actions secrets as `PORTAINER_WEBHOOK`

## Deployment Strategy

| Setting | Value | Reason |
|---------|-------|--------|
| Update order | start-first | Zero-downtime |
| Parallelism | 1 | One container at a time |
| Delay | 10s | Wait for health check |
| Rollback | Automatic | On failure |

## Health Check

Portainer checks the container health status after deployment:
- **Healthy**: Deployment successful
- **Unhealthy**: Automatic rollback to previous version
