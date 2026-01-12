# Terraform in Action — Short Notes

## What does “Terraform in Action” mean?
Using Terraform to **actually create, update, and manage real infrastructure**
—not just writing `.tf` files.

---

## Typical Use Case
- Create cloud resources
- Modify infra safely
- Destroy infra cleanly
- Do all of this via code

---

## Real-World Flow
1. Write Terraform config
2. Initialize providers
3. Preview changes
4. Apply changes
5. Infra is live

---

## Core Commands (In Practice)
- `terraform init`  
  - Downloads provider plugins  
  - Sets up backend & state

- `terraform validate`  
  - Syntax + basic checks

- `terraform plan`  
  - Shows **what will change**
  - No infra touched

- `terraform apply`  
  - Creates/updates infra
  - Requires approval (unless `-auto-approve`)

- `terraform destroy`  
  - Deletes everything Terraform created

---

## Example: Provision an EC2

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "web" {
  ami           = "ami-0abcd1234"
  instance_type = "t2.micro"
}
```

Run:

- `init` → `plan` → `apply`
- EC2 instance gets created.

---

## Terraform State (In Action)

- State tracks real infra
- Terraform compares:
  - Desired state (code)
  - Actual state (cloud)

If mismatch:

- Terraform fixes it

---

## Updating Infrastructure

Change code:

```hcl
instance_type = "t2.small"
```

Run:

- `terraform plan` → shows update
- `terraform apply` → resizes instance

No recreation if not needed.

---

## Destroying Infrastructure

```bash
terraform destroy
```

- Clean teardown
- No orphan resources
- Saves cost

---

## Handling Multiple Environments

Common patterns:

- Separate folders (dev / stage / prod)
- Variables for env-specific values
- Same code, different inputs

---

## Variables in Action

```hcl
variable "instance_type" {}

resource "aws_instance" "web" {
  instance_type = var.instance_type
}
```

Run with:

```bash
terraform apply -var="instance_type=t2.micro"
```

---

## Outputs (Using Created Infra)

```hcl
output "public_ip" {
  value = aws_instance.web.public_ip
}
```

Used by:

- CI/CD
- App deployment
- Debugging

---

## Terraform + CI/CD (Action View)

- Pipeline runs `terraform plan`
- Review changes
- Approve
- `terraform apply`
- Infra ready for app deploy

---

## Common Real-World Uses

- VPC + Subnets
- EC2 / VM creation
- Kubernetes clusters
- Load balancers
- Databases
- IAM roles & policies

---

## Terraform Safety Features

- Plan before apply
- State locking (remote backend)
- Idempotent runs
- Drift detection

---

## Common Mistakes

- Editing infra manually (state drift)
- Storing state locally in teams
- Hardcoding secrets
- Skipping plan step