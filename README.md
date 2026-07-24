# DevOps Pipeline

CI/CD pipeline templates and infrastructure automation for modern applications.

## Features

- **GitHub Actions** — Build, test, deploy workflows
- **Docker** — Multi-stage builds, optimization
- **Terraform** — Infrastructure as code for AWS
- **Monitoring** — Prometheus + Grafana dashboards
- **Security** — SAST scanning, dependency checks

## Pipelines

### Web App Pipeline
```yaml
# .github/workflows/web-app.yml
name: Web App CI/CD
on:
  push:
    branches: [main]
jobs:
  build-test-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build
        run: docker build -t app:${{ github.sha }} .
      - name: Test
        run: docker run --rm app:${{ github.sha }} pytest
      - name: Deploy
        if: github.ref == 'refs/heads/main'
        run: echo "Deploy to production"
```

### Python API Pipeline
- Lint with ruff
- Type check with mypy
- Test with pytest
- Build Docker image
- Deploy to AWS ECS/EKS

### Infrastructure Pipeline
- Terraform plan on PR
- Terraform apply on merge
- Drift detection daily

## Project Structure

```
├── pipelines/
│   ├── web-app.yml
│   ├── python-api.yml
│   └── infrastructure.yml
├── docker/
│   ├── Dockerfile.python
│   ├── Dockerfile.node
│   └── docker-compose.prod.yml
├── terraform/
│   ├── modules/
│   │   ├── vpc/
│   │   ├── ecs/
│   │   └── rds/
│   └── environments/
│       ├── dev/
│       ├── staging/
│       └── prod/
├── monitoring/
│   ├── prometheus.yml
│   └── grafana/
│       └── dashboards/
└── scripts/
    ├── deploy.sh
    ├── rollback.sh
    └── health-check.sh
```

## Usage

```bash
# Deploy infrastructure
cd terraform/environments/dev
terraform init
terraform plan
terraform apply

# Run pipeline locally
act -j build-test-deploy
```

## License

MIT
