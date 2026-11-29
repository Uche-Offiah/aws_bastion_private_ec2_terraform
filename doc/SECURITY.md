# Security Design

## 1. Purpose

This document describes the security controls, network access boundaries, and known limitations of the AWS Bastion and Private EC2 Terraform project.

The design prioritizes least-privilege access and isolation of the private EC2 instance.

## 2. Network Access Controls

### Bastion host

- Deployed in the public subnet with a public IP address.
- Inbound SSH on TCP port 22 is restricted to the administrator CIDR configured through `admin_cidr`.
- The CIDR validation requires a valid IPv4 CIDR with a prefix between `/1` and `/32`; `/0` is rejected.
- The example CIDR is documentation-only and must be replaced with an approved administrator CIDR before deployment.

### Private EC2 instance

- Deployed in the private subnet without a public IP address.
- Inbound SSH on TCP port 22 is permitted only from the bastion security group.
- The private subnet has no configured internet default route.
- The private security group has no explicitly configured egress rules.

### Security group egress

- Bastion egress permits SSH to the private EC2 security group on TCP port 22.
- No other outbound traffic is explicitly permitted by the configured security group rules. Actual connectivity also depends on routing, network ACLs, and other applicable controls.
- Security groups are stateful, so response traffic for permitted connections is allowed automatically.

## 3. Instance Hardening

Both EC2 instances are configured with:

- IMDSv2 required for instance metadata access.
- Encrypted `gp3` root EBS volumes.
- Root volumes configured for deletion when the associated instances are terminated.
- EC2 API termination protection enabled.

Termination protection helps prevent accidental termination through supported EC2 API and console operations. It does not replace appropriate IAM permissions, backups, or reviewed infrastructure changes.

## 4. Management Access and Connectivity

The intended management path is SSH through the bastion host.

AWS Systems Manager (SSM) access is not currently configured. No SSM management path has been implemented or tested.

The private instance has no configured internet default route and no security-group egress rules. Outbound connectivity requirements must therefore be assessed before introducing workloads that need package downloads or AWS service access.

NAT Gateway and VPC endpoints are deferred until a concrete requirement justifies their implementation and associated costs.

### Known limitations (confirmed in the November 2026 live verification)

- **No patching path.** Neither instance can reach operating-system package repositories. The private instance has no outbound route or egress rules, and the bastion's only egress rule is TCP 22 to the private security group. Security updates (`dnf upgrade`) therefore can't be applied in place. Mitigation options in order of preference: an S3 gateway endpoint for Amazon Linux 2023 repository access (no hourly cost; confirm repository hosting in the target region first), replacing instances from an updated AMI, or a tightly scoped egress path. This is tracked for Iteration 8.
- **Outbound NTP to public time servers is rejected.** VPC Flow Logs show the bastion's UDP 123 attempts to public NTP pool servers being rejected. Time sync is still expected to work through the link-local Amazon Time Sync Service (`169.254.169.123`), which security groups don't filter. The rejects are expected noise with this egress design, not a fault.
- **SSH depends on a long-lived key pair and a public bastion.** SSM Session Manager over interface VPC endpoints would remove the inbound SSH exposure, the public IP, and the key-pair dependency. This is tracked for Iteration 8.

Evidence for these findings: [doc/evidence/2026-11-live-verification.md](evidence/2026-11-live-verification.md).

## 5. Deployment Preconditions

Before deploying:

1. Replace the example administrator CIDR with an approved public IPv4 CIDR.
2. Confirm that the EC2 key pair exists in the selected AWS region and that the authorized administrator has access to its private key.
3. Confirm the intended AWS account and region.
4. Run formatting and validation checks.
5. Generate and review the Terraform plan for unexpected changes.
6. Obtain the required approval before applying changes in a shared AWS account.

## 6. Known Limitations

- SSH is the only management path currently designed for this project.
- Outbound connectivity for the private instance is intentionally restricted.
- Termination protection must be disabled through a reviewed Terraform change before intentional instance destruction (see the [Terraform Destruction Runbook](runbooks/terraform-destruction.md)).
- The configuration was deployed and verified in November 2026, then fully destroyed. Controls that are not listed as verified in the README's live-verification section have not been checked against deployed AWS resources.

## 7. Deferred Decisions

The following items require further evaluation before implementation:

- SSM management access and its IAM and network requirements.
- Alerting and operational response requirements for VPC Flow Logs and EC2 monitoring.
- Review of Flow Logs access permissions and retention. Delivery was observed once, on the November 2026 deployment.
- Additional Terraform safeguards and input validation.
- Whether future workloads require controlled outbound connectivity.

## 8. Terraform State Security

Terraform state can contain sensitive infrastructure information and must be treated as sensitive data. The following controls and operational requirements apply to the state architecture:

- The bootstrap root uses local state and does not store its own state in the S3 bucket it provisions.
- Bootstrap state files and backups must be kept in an access-controlled, protected location and must not be committed to version control.
- The intended S3 bucket configuration enables versioning, SSE-S3 encryption, all S3 Block Public Access settings, `BucketOwnerEnforced` ownership controls, and a bucket policy that denies non-TLS requests. These settings were verified with `aws s3api` on the bucket provisioned in November 2026. That bucket has since been destroyed, so any new bucket must be verified again.
- The development backend uses a separate state key and native S3 lockfile-based locking through `use_lockfile = true`.
- The actual backend configuration file is excluded from version control. Credentials must be supplied through the approved AWS credential chain, not embedded in backend configuration.
- Access to state objects and lockfiles must follow least-privilege principles. Required IAM permissions must be reviewed for the intended operators and automation; this project has not created or modified shared-account IAM policies.
- S3 versioning supports recovery of prior object versions but does not replace secure backups, access controls, or a reviewed recovery procedure.
- State migration and restoration require a verified backup, confirmation of the intended account, bucket, region, and key, and explicit approval.

In November 2026, the following were verified against a live bucket in `us-east-2`:

- encryption
- versioning
- public-access blocking
- object ownership
- transport enforcement
- remote locking

The bucket was then destroyed. State recovery from object versions has not been exercised.

## 9. Terraform Security Configuration Organization

Security-related Terraform resources are maintained in the following modules:

- `modules/security/` — Security groups and explicit ingress and egress rules.
- `modules/compute/` — EC2 instance hardening, including IMDSv2, encrypted root volumes, and termination protection.
- `modules/networking/` — VPC boundaries, subnet isolation, and route table configuration.
- `modules/flow-logs/` — VPC Flow Logs, CloudWatch logging, and the associated IAM permissions.

The development environment composes these modules through `environments/development/`.

Environment-specific configuration, including the administrator CIDR and EC2 key pair, remains separate from reusable module implementation.

Each environment maintains independent Terraform state. The bootstrap root uses local state, while the development root declares an S3 backend with its own state key. Migration of the development state to S3 was verified in November 2026, before the environment and the bucket were destroyed. Local validation uses backend-disabled initialization so that it does not require the remote bucket.

Modularization must not introduce broader network access, unrestricted security-group rules, or changes to the security decisions documented above.