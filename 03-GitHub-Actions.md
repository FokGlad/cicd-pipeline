# 03 — GitHub Actions

## Workflow File

`.github/workflows/ci.yml`:

```yaml
name: CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Build Docker image
        run: |
          docker build -t my-app:${{ github.sha }} .
          docker tag my-app:${{ github.sha }} my-app:latest

      - name: Run tests
        run: |
          docker run --rm my-app:${{ github.sha }} npm test

      - name: Push to registry
        if: github.ref == 'refs/heads/main'
        run: |
          echo "${{ secrets.REGISTRY_PASSWORD }}" | docker login registry.local -u ${{ secrets.REGISTRY_USER }} --password-stdin
          docker push registry.local/my-app:${{ github.sha }}
          docker push registry.local/my-app:latest

      - name: Trigger deployment
        if: github.ref == 'refs/heads/main'
        run: |
          curl -X POST "${{ secrets.PORTAINER_WEBHOOK }}" \
            -H "Content-Type: application/json" \
            -d '{"image": "registry.local/my-app:${{ github.sha }}"}'
```

## Secrets

| Secret | Description |
|--------|-------------|
| `REGISTRY_USER` | Container registry username |
| `REGISTRY_PASSWORD` | Container registry password |
| `PORTAINER_WEBHOOK` | Portainer stack webhook URL |

## Build Matrix (Optional)

```yaml
strategy:
  matrix:
    node-version: [18, 20]
```
