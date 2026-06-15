# 07 — Failed Deployments

## Failure Scenarios

| Scenario | Detection | Response |
|----------|-----------|----------|
| Build fails | GitHub Actions | Stop pipeline, notify |
| Tests fail | GitHub Actions | Stop pipeline, notify |
| Image push fails | GitHub Actions | Retry, then notify |
| Deployment fails | Portainer health check | Automatic rollback |
| Health check fails | Portainer | Rollback + notify |

## Rollback Strategy

### Automatic (Portainer)

Portainer's `rollback_config` in the compose file handles automatic rollback:

```yaml
deploy:
  rollback_config:
    parallelism: 1
    delay: 10s
    order: start-first
```

### Manual Rollback

```bash
# Via Portainer API
curl -X POST "${PORTAINER_URL}/api/stacks/${STACK_ID}/rollback" \
  -H "X-API-Key: ${API_KEY}"

# Via Docker Compose
docker compose -f docker-compose.yml up -d --force-recreate
```

## Notification on Failure

```bash
# In GitHub Actions or Gitea Runner
curl -X POST "https://ntfy.local/deployments" \
  -H "Title: Deployment Failed" \
  -H "Priority: high" \
  -d "Deployment of ${IMAGE} failed. Rolling back."
```

## Post-Mortem Template

```markdown
## Deployment Failure — YYYY-MM-DD

**Image**: registry.local/my-app:abc1234
**Time**: HH:MM UTC
**Duration**: X minutes before failure

### Root Cause
_(What went wrong)_

### Impact
_(Was there downtime?)_

### Resolution
_(How was it fixed)_

### Prevention
_(How to avoid in the future)_
```
