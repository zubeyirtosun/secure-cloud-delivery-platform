# ADR-001: Terraform AWS VPC and IAM baseline

- **Status:** Accepted
- **Date:** 2026-12-16 (recorded 2026-12-23)
- **Project:** `terraform-aws-secure-baseline`
- **Related docs:** `docs/design.md`, `docs/runbook.md`, `docs/architecture.md`

## Context

The job analysis shows Terraform and IaC as the top gap, with IAM/RBAC next. I need a small, repeatable AWS baseline that:

- can be built and removed with one Terraform workflow on a new AWS Free plan account (region `eu-north-1`);
- stays inside the free/credit limits, so no NAT Gateway, EKS or long-running EC2;
- keeps state out of git and shared between machines and CI;
- gives CI a read-only way to run `terraform plan` without stored AWS keys;
- shows least-privilege IAM and network segmentation in code.

## Decision

Use a modular Terraform configuration in `zubeyirtosun/terraform-aws-secure-baseline` with three modules and a separate bootstrap:

1. **`modules/network`:** VPC `10.0.0.0/16`; two public subnets (`10.0.1.0/24`, `10.0.2.0/24`) and two private subnets (`10.0.11.0/24`, `10.0.12.0/24`) across two Availability Zones (`eu-north-1a`, `eu-north-1b`); Internet Gateway; one public route table with `0.0.0.0/0 -> IGW`; private subnets on the main route table (local only); a security group with no ingress and HTTPS-only egress (TCP 443). No NAT Gateway.
2. **`modules/storage`:** one S3 bucket with versioning, SSE-S3 (AES256) encryption and all four public access block settings.
3. **`modules/iam`:** an EC2 trust role (`ec2.amazonaws.com`), an inline policy that allows only `s3:ListBucket` and `s3:GetObject` on that bucket, and an instance profile.
4. **Remote state:** `backend "s3"` with `encrypt = true` and `use_lockfile = true` (S3 native lock) instead of a DynamoDB lock table. A small `bootstrap/` configuration creates the state bucket once; it stays after `terraform destroy` because it cannot delete the bucket that holds its own state.
5. **CI access:** `bootstrap/oidc.tf` creates a GitHub OIDC provider and a read-only role `secure-baseline-ci-plan` scoped to this repository. GitHub Actions assumes it with `id-token: write`; no static AWS keys are stored.

The root configuration only calls the modules and exposes outputs.

## Alternatives considered

| Alternative | Why not chosen |
| :--- | :--- |
| One flat root `main.tf` | Worked in Weeks 1–3, but repeated values spread out; modules make limits and reuse clear. |
| CloudFormation / CDK | Terraform is the skill in demand and the one I want to show. |
| DynamoDB lock table | Extra service and cost; S3 native lock (`use_lockfile`) is GA in Terraform 1.11+ and simpler. |
| Public S3 state bucket | State can contain sensitive values; bucket stays private with versioning, encryption and public access block. |
| NAT Gateway for private subnets | About 30 USD/month, not safe for the Free plan credits. Private subnets stay local-only for now. |
| Static IAM user with access keys for CI | Long-lived secrets; OIDC gives short-lived credentials and repo-scoped trust. |

## Consequences

- **Positive:** `terraform plan` shows 19 resources (network 12, storage 4, IAM 3); `apply` and `destroy` were verified with AWS CLI checks; the baseline costs nothing when destroyed; CI has a green `fmt`/`validate`/`plan` workflow.
- **Negative:** private subnets have no outbound internet path without NAT; there are no compute resources in the baseline; the bootstrap directory has local state and is applied once; the S3 lock needs Terraform 1.11 or newer.
- **Operational note:** the first CI `plan` failed because the GitHub OIDC `sub` uses immutable numeric owner/repo IDs (`repo:zubeyirtosun@107881139/terraform-aws-secure-baseline@1498082541:ref:refs/heads/main`). The trust policy was updated to match (`7678605`).
- **Cleanup:** every lab ends with `terraform destroy`; only the state bucket and bootstrap OIDC resources stay.

## Verification

- `terraform fmt -check -recursive`, `terraform validate`, `plan` (19 to add), `apply` and AWS CLI checks, then `destroy` (no resources left) — recorded in `repo/upskill/progress_log.md` Weeks 2–4.
- GitHub Actions runs #1–#3: final run Success 54 s with OIDC `plan` — Week 5.
