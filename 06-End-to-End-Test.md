# 06 — End-to-End Test

## Test Procedure

1. Make a code change
2. Commit and push to `main`
3. Observe the pipeline
4. Verify deployment
5. Measure total time

## Expected Timeline

| Step | Tool | Duration |
|------|------|----------|
| git push | — | <1s |
| GitHub Actions trigger | GitHub | ~5s |
| Build image | GitHub Actions | ~30-60s |
| Run tests | GitHub Actions | ~10-30s |
| Push to registry | GitHub Actions | ~10-20s |
| Trigger webhook | GitHub Actions | ~5s |
| Gitea Runner picks up | Gitea | ~10s |
| Pull image | Gitea Runner | ~10-30s |
| Portainer redeploy | Portainer | ~15-30s |
| Health check | Portainer | ~30s |
| **Total** | | **~2-4 minutes** |

## Verification Steps

```bash
# Check the running image
docker ps | grep my-app

# Check the application
curl -f http://localhost:8080/health

# Check logs
docker logs my-app
```

## Success Criteria

- [ ] Code change is live within 5 minutes of push
- [ ] No downtime during deployment
- [ ] Health check passes after deployment
- [ ] Rollback works if health check fails
