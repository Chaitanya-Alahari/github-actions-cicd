# github-actions-cicd

A **CI/CD pipeline with GitHub Actions** for a small Python (Flask) service: test, code-quality gate, container build, vulnerability scan, image push and a GitOps hand-off to dev and production.

> Demo / learning project. The app is a tiny sample service so the focus stays on the pipeline.

## Pipeline flow

```mermaid
flowchart LR
  A[Push / Pull request] --> B[Unit tests + coverage]
  B --> C[SonarQube scan + quality gate]
  C --> D[Docker build]
  D --> E[Trivy scan<br/>fails on HIGH/CRITICAL]
  E --> F[Push image to GHCR]
  F --> G[Update dev image tag in Git]
  G --> H{Manual approval}
  H --> I[Promote to production]
```

## What it demonstrates

- **Quality gates:** pytest with coverage, optional SonarQube quality gate
- **DevSecOps:** Trivy image scan that fails the build on HIGH or CRITICAL fixable vulnerabilities
- **Immutable images:** every image is tagged with the commit SHA, so the same artifact is promoted between environments
- **GitOps hand-off:** the pipeline commits the new tag to `deploy/values-dev.yaml`, and ArgoCD deploys it (see the `argocd-helm-gitops` project)
- **Controlled releases:** the `production` job uses a GitHub Environment with required reviewers
- **Safe defaults:** least-privilege `permissions`, non-root container, no secrets in the code

## Repository layout

```
app/                 Flask app (/ and /health)
tests/               pytest unit tests
Dockerfile           Slim, non-root image served by gunicorn
deploy/              Image tag file updated by the pipeline
.github/workflows/   ci-cd.yml pipeline
sonar-project.properties
```

## Run locally

```bash
pip install -r requirements-dev.txt
pytest
docker build -t demo-app .
docker run --rm -p 8080:8080 demo-app
curl localhost:8080/health
```

## Setup in GitHub

1. Push the repo to GitHub. The workflow runs automatically.
2. **Container registry:** images are pushed to GitHub Container Registry using the built-in `GITHUB_TOKEN`. No extra secret is needed.
3. **SonarQube (optional):** add the secret `SONAR_TOKEN` and the repository variable `SONAR_HOST_URL`. Without them the Sonar steps are skipped.
4. **Production approval:** go to Settings > Environments > `production` and add **Required reviewers**.
5. **Branch protection:** require the `test` and `build-scan-push` checks before merging to `main`.

## Notes

- **Supply-chain safety:** the Trivy action is pinned to a full commit SHA, not a tag. In March 2026 attackers force-pushed malicious code over most `trivy-action` version tags, so tags alone are not a safe way to pin third-party actions. Other actions use major version tags. Check for newer releases before reuse.
- The `deploy-prod` job is a placeholder that shows the promotion step. In a real setup it would update the production values file the same way as dev.