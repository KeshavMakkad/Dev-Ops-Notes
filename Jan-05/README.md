# CI Tutorial — GitHub Actions DevSecOps (Java + Docker)

## What this CI pipeline does
- Automates build, test, scan, and image publish
- Follows **DevSecOps** (security before shipping)
- Produces a **trusted Docker image**

---

## Pipeline flow
- Code push → GitHub Actions runner
- Checkout → Build → Test
- SAST → SCA
- Docker build → Image scan
- Container test → Push image

---

## Prerequisites
- Java Maven project
- Dockerfile (app on port 8080)
- DockerHub account
- GitHub secrets:
  - DOCKERHUB_USERNAME
  - DOCKERHUB_TOKEN

---

## Trigger
- Runs on push to `master`
- Can be run manually
- Ensures continuous integration

---

## Runner & permissions
- Runs on `ubuntu-latest`
- Read repo contents
- Write security scan results

---

## Pipeline stages

### Checkout
- Downloads source code
- Required for all next steps

### Setup Java
- Installs Java + Maven
- Uses cache for faster builds

### Linting (Checkstyle)
- Enforces coding standards
- Does not fail pipeline
- Helps control tech debt

### SAST (CodeQL)
- Scans source code
- Finds OWASP Top 10 issues
- Prevents insecure code

### SCA (Dependency Check)
- Scans Maven dependencies
- Detects vulnerable libraries
- Protects supply chain

### Unit Tests
- Runs `mvn test`
- Fails pipeline on test failure
- Ensures correctness

### Build Artifact
- Builds JAR/WAR
- Skips tests (already done)
- Prepares for Docker

### Docker Image Build
- Creates immutable image
- Ensures env consistency

### Image Scan (Trivy)
- Scans OS + app libs
- Fails on high/critical CVEs
- Stops insecure images

### Upload Scan Results
- Sends reports to GitHub Security
- Centralized visibility

### Runtime Test
- Runs container
- Tests app with curl
- Confirms container health

### Docker Login
- Uses GitHub secrets
- No hardcoded creds

### Push Image
- Pushes verified image
- Ready for CD

---

## What happens on every push
- Code validated
- Security checked
- Image verified
- Only safe images pushed

---

## DevOps concepts shown
- CI automation
- Shift-left security
- DevSecOps
- Immutable artifacts
- Quality gates
- Secure secrets handling

---

## Why this is industry-grade
- Multi-layer security
- Fail-fast on vulnerabilities
- Runtime verification
- Registry-ready artifacts
- GitHub security integration