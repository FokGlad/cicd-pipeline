# 04 — Gitea Runner

## Why Gitea Runner?

- Runs on-prem (no cloud dependency)
- Executes tasks in your network
- Can access internal services (Portainer, registries)
- Free and open-source

## Installation

```bash
# Download the runner
wget -O act_runner https://gitea.com/gitea/act_runner/releases/latest/download/act_runner-linux-amd64
chmod +x act_runner
sudo mv act_runner /usr/local/bin/

# Register with Gitea
act_runner register --instance https://gitea.local --token <registration-token>

# Start the runner
act_runner daemon
```

## Runner Configuration

```toml
# /etc/act_runner/config.yaml
container:
  network: host
  privileged: true

cache:
  enabled: true
  dir: /cache
```

## Triggering Portainer Deployment

After GitHub Actions completes, the Gitea Runner:

1. Pulls the new image from the registry
2. Calls the Portainer API to redeploy the stack
3. Verifies the deployment health

```bash
#!/bin/bash
# deploy.sh (run by Gitea Runner)

IMAGE=$1
PORTAINER_URL="https://portainer.local"
STACK_ID=1
API_KEY="${PORTAINER_API_KEY}"

# Call Portainer webhook to redeploy
curl -X POST "${PORTAINER_URL}/api/stacks/webhooks/${WEBHOOK_ID}"
```
