# CI/CD with Agent + CD (Short Notes)

## What is an Agent?
An agent is the **machine that executes pipeline steps**.
- Runs build, test, scan, deploy commands
- Can be GitHub-hosted or self-hosted
- Acts as the worker for CI/CD jobs

---

## Agent Types
### GitHub-hosted Agent
- Managed by GitHub
- Fresh VM per run
- No infra maintenance
- Limited customization

### Self-hosted Agent
- Runs on your own VM/server
- Full control over tools & network
- Required for private infra (VMs, clusters)
- Needs patching & monitoring

---

## Why Add an Agent?
- Access private servers or clusters
- Deploy to on-prem / cloud VMs
- Reuse cached tools & images
- Control runtime environment

---

## Agent in GitHub Actions
- Register agent with repo/org
- Label agent (e.g., `prod-runner`)
- Use in workflow:
  - `runs-on: self-hosted`

---

## What is CD?
CD = **Continuous Delivery / Deployment**
- Automatically deploys verified artifacts
- Triggered after CI passes
- Uses the same pipeline or a separate one

---

## CI vs CD (Quick)
- CI → build, test, scan
- CD → deploy, verify, promote
- CI creates artifacts
- CD ships artifacts

---

## CD Architecture (Simple)
- CI builds Docker image
- Image pushed to registry
- CD agent pulls image
- App deployed to target env

---

## CD Trigger Options
- On successful CI workflow
- On image tag push
- Manual approval (prod)
- Environment-based rules

---

## CD Targets
- VM (Docker run / systemd)
- Kubernetes (kubectl / helm)
- Cloud services (ECS, EKS, GKE)

---

## CD with Agent (VM Example)
Steps:
- Agent runs on target VM
- Pull latest Docker image
- Stop old container
- Start new container
- Verify app health

---

## CD with Agent (Kubernetes Example)
Steps:
- Agent has kubeconfig
- Pull image from registry
- Update Deployment image
- Kubernetes handles rollout
- Health checks ensure safety

---

## CD Safety Controls
- Environment approvals
- Manual gates for prod
- Rollback support
- Health checks
- Canary / rolling updates

---

## DevSecOps in CD
- Deploy only scanned images
- Use least-privilege creds
- No secrets in code
- Audit logs via pipeline

---

## End-to-End Flow
- Code push
- CI runs (build + scan)
- Image pushed
- CD agent deploys
- App verified
- Traffic served

---