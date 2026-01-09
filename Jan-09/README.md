# Infrastructure Provisioning & Terraform — Short Notes

## What is Infrastructure Provisioning?
Provisioning = **creating and managing infrastructure** using automation.
- Servers, networks, storage, load balancers
- Done before apps are deployed
- Foundation for DevOps & CI/CD

---

## Traditional Provisioning (Old Way)
- Manual server setup
- SSH into machines
- Clicks in cloud console
- Error-prone, slow, not repeatable

Problems:
- No consistency
- No version history
- Hard to scale
- Hard to rollback

---

## Infrastructure as Code (IaC)
IaC = **define infrastructure using code**
- Infra described in files
- Same infra every time
- Version controlled (Git)
- Automated creation & deletion

Examples:
- Terraform
- CloudFormation
- ARM Templates
- Pulumi

---

## Why IaC Matters
- Reproducible environments
- Faster provisioning
- Fewer human errors
- Easy scaling
- Disaster recovery friendly

---

## What is Terraform?
Terraform is an **open-source IaC tool** by HashiCorp.
- Declarative (you define *what*, not *how*)
- Cloud-agnostic
- Uses a simple language: HCL

Terraform can manage:
- AWS, Azure, GCP
- Kubernetes
- Databases
- Networking
- SaaS tools (GitHub, Datadog)

---

## Key Terraform Concepts
- **Provider** → cloud/service (AWS, Azure, GCP)
- **Resource** → actual infra (EC2, VPC, S3)
- **State** → tracks real infra vs code
- **Plan** → preview of changes
- **Apply** → create/update infra
- **Destroy** → delete infra

---

## Terraform Workflow
1. Write `.tf` files
2. `terraform init` → setup provider
3. `terraform plan` → see changes
4. `terraform apply` → create infra
5. `terraform destroy` → cleanup

---

## Declarative Model
You say:
> “I want 3 servers”

Terraform figures out:
- What exists
- What needs to change
- What to create or delete

---

## Terraform State
State file:
- Maps code → real infrastructure
- Stored locally or remotely (S3, GCS, Terraform Cloud)
- Critical file — must be protected

Why state matters:
- Detects drift
- Enables updates
- Prevents duplicate resources

---

## Example (Very Simple)

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "demo" {
  bucket = "my-demo-bucket"
}
```

---

## Terraform vs Scripts

Terraform:

    Knows infra state

    Safe updates

    Idempotent

    Rollbacks possible

Shell scripts:

    Blind execution

    No state

    Hard to debug

    Easy to break infra

Where Terraform Fits in DevOps

- Before app deployment
- Before Kubernetes
- Used in CI/CD pipelines
- Enables environment creation (dev/stage/prod)

---

## Terraform + CI/CD

Typical flow:

- Pipeline runs `terraform plan`
- Manual approval
- `terraform apply`
- Infra ready for deployment