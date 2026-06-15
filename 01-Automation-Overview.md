# 01 — Automation Overview

## Pipeline Flow

```
Developer                 GitHub                    On-Prem
─────────                 ──────                    ───────
git push ──────────────► GitHub Actions
                          │
                          ├─► Build container image
                          ├─► Run tests
                          ├─► Push image to registry
                          │
                          └─► Trigger Gitea webhook
                                                     │
                                                     ▼
                                               Gitea Runner
                                                     │
                                                     ├─► Pull new image
                                                     └─► Call Portainer API
                                                          │
                                                          ▼
                                                    Portainer
                                                          │
                                                          ├─► Redeploy stack
                                                          └─► Health check
```

## Tool Choices

| Tool | Why |
|------|-----|
| Gitea | Lightweight, on-prem, already running |
| GitHub Actions | Free for public repos, familiar, good ecosystem |
| Gitea Runner | On-prem execution, no cloud dependency |
| Portainer | Already deployed, API-driven, supports webhooks |
| ntfy | Simple push notifications for deployment status |

## Alternatives Considered

| Tool | Pros | Cons |
|------|------|------|
| Jenkins | Powerful, plugins | Heavy, complex |
| GitLab CI | Integrated, powerful | Resource-heavy |
| Drone CI | Lightweight, container-native | Smaller ecosystem |
| ArgoCD | GitOps-native, K8s-focused | K8s only |

## Security Considerations

- GitHub Actions uses secrets for credentials
- Gitea Runner runs on-prem (no code leaves the network)
- Portainer API token is scoped to deployment only
- Webhook endpoints are authenticated
