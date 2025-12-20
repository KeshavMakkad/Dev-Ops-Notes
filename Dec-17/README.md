# CI/CD — Short Introduction Notes

## What is CI/CD?
CI/CD is a set of practices that **automate building, testing, and deploying code**.  
It helps teams ship software **faster, safer, and more frequently**.

- CI → Continuous Integration
- CD → Continuous Delivery / Continuous Deployment

---

## Continuous Integration (CI)
CI focuses on **code integration and testing**.

What happens in CI:
- Developers push code frequently
- Code is merged into a shared branch
- Automated build runs
- Automated tests run

Why CI?
- Catch bugs early
- Avoid “works on my machine” issues
- Keep main branch always stable

Typical CI steps:
- Code checkout
- Build
- Unit tests
- Static analysis / linting

---

## Continuous Delivery (CD)
CD ensures code is **always deployable**.

What happens:
- After CI passes, artifacts are created
- Artifacts are pushed to a registry
- Deployment is ready but needs manual approval

Goal:
- Release anytime with one click

---

## Continuous Deployment
A step beyond Continuous Delivery.

What happens:
- Every successful change is **automatically deployed**
- No manual approval
- Fully automated pipeline

Used when:
- High confidence in tests
- Fast feedback needed

---

## CI/CD Pipeline
A pipeline is an **automated workflow**.

Common stages:
- Source
- Build
- Test
- Package
- Deploy

Pipelines are defined as:
- YAML / config files
- Code (Pipeline as Code)

---

## Why CI/CD is Important
- Faster releases
- Fewer production bugs
- Consistent deployments
- Easy rollback
- Better developer productivity

---

## Common CI/CD Tools
- GitHub Actions
- GitLab CI/CD
- Jenkins
- CircleCI
- Argo CD (Kubernetes CD)

---

## CI/CD in DevOps
CI/CD is a **core DevOps practice**.

It enables:
- Automation
- Continuous feedback
- Reliable deployments
- Infrastructure as Code workflows