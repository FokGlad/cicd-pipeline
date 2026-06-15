# CI/CD Pipeline

> End-to-end GitOps pipeline: push → build → test → deploy.

## Goal

Build a complete CI/CD pipeline using Gitea, GitHub Actions, Gitea Runner, and Portainer. Deploy a service end-to-end and document every step.

## Tech Stack

| Stage | Tool | Purpose |
|-------|------|---------|
| Source Control | Gitea | Git hosting (on-prem) |
| CI | GitHub Actions | Build & test |
| Runner | Gitea Runner | On-prem execution |
| CD | Portainer | Container deployment |
| Notification | ntfy | Deployment alerts |

## Pipeline Diagram

```
┌──────────┐    ┌──────────────┐    ┌─────────────┐    ┌────────────┐
│  git push │───►│ GitHub Actions│───►│ Gitea Runner │───►│  Portainer │
│  (Gitea)  │    │  (build/test) │    │  (on-prem)   │    │  (deploy)  │
└──────────┘    └──────────────┘    └─────────────┘    └────────────┘
```

## Documentation Index

| # | Document | Description |
|---|----------|-------------|
| 01 | [Automation Overview](./01-Automation-Overview.md) | Full pipeline diagram, tool choices |
| 02 | [Gitea Setup](./02-Gitea-Setup.md) | Repository structure, webhooks |
| 03 | [GitHub Actions](./03-GitHub-Actions.md) | Workflow files, build steps, tests |
| 04 | [Gitea Runner](./04-Gitea-Runner.md) | Runner setup, triggers, Portainer API call |
| 05 | [Portainer Deployment](./05-Portainer-Deployment.md) | Stack config, webhook redeploy |
| 06 | [End-to-End Test](./06-End-to-End-Test.md) | Walkthrough: push → deploy in X minutes |
| 07 | [Failed Deployments](./07-Failed-Deployments.md) | Rollback strategy, health checks |
| 30 | [Lessons Learned](./30-Lessons-Learned.md) | What broke, debugging pipeline issues |

## Status

- [ ] Week 3 — CI/CD Pipeline
