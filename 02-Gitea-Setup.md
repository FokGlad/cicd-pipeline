# 02 — Gitea Setup

## Repository Structure

```
my-app/
├── .github/
│   └── workflows/
│       └── ci.yml          # GitHub Actions workflow
├── src/                    # Application source code
├── tests/                  # Test files
├── Dockerfile              # Container build
├── docker-compose.yml      # Local development
└── README.md
```

## Webhook Configuration

### Gitea → GitHub Actions

Gitea mirrors to GitHub (or use GitHub as primary with Gitea as backup).

### GitHub Actions → Gitea Runner

GitHub Actions triggers a Gitea webhook after successful build:

```yaml
# In GitHub Actions workflow
- name: Trigger Gitea webhook
  run: |
    curl -X POST "https://gitea.local/api/v1/repos/${{ secrets.GITEA_REPO }}/hooks/${{ secrets.HOOK_ID }}/test" \
      -H "Authorization: token ${{ secrets.GITEA_TOKEN }}"
```

## Gitea Configuration

| Setting | Value |
|---------|-------|
| Repository | `my-app` |
| Default Branch | `main` |
| Webhook URL | GitHub Actions endpoint |
| Mirror to GitHub | Yes (optional) |

## Access Control

| Role | Permissions |
|------|------------|
| Admin | Full access |
| Developer | Push, create branches |
| CI Bot | Read-only, trigger webhooks |
