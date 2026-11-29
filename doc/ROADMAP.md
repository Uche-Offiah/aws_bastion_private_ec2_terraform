# Terraform Bastion and Private EC2 — Iteration Roadmap

- **Status:** Proposed roadmap
- **Last updated:** 2026-11-07
- **Repository:** `urch/aws_bastion_private_ec2_terraform`
- **Primary branch:** `main`
- **AWS region:** `us-east-2`

## 1. Purpose

This roadmap defines the remaining project iterations, their scope, acceptance criteria, branching policy, and release requirements.

The project will progress from a secure, locally runnable Terraform implementation to a modular, team-ready infrastructure configuration with remote Terraform state.

Local execution must remain supported where practical. Remote state will be introduced deliberately in Iteration 7 rather than being a prerequisite for the local-ready release in Iteration 5.

**No infrastructure deployment is authorized by this roadmap.** A reviewed Terraform plan is not permission to run `terraform apply`.

## 2. Iteration overview

| Iteration | Scope | Target release |
|---|---|---|
| 3 | CI, security scanning, and infrastructure security improvements | `v3.0.0` |
| 4 | Documentation and audit completion | No standalone release required |
| 5 | Local-ready verification and release | `v5.0.0` |
| 6 | Configuration and modular architecture review | `v6.0.0` |
| 7 | Terraform state strategy, remote backend implementation, and final release | `v7.0.0` |

Each iteration will have its own feature branch and documented scope. Iterations will be merged into `main` only after their acceptance criteria pass.

The release tags above are targets, not permission to create tags before the corresponding release is accepted.

## 3. Iteration 3 — CI and infrastructure security

**Feature branch:** `feature/iteration-3-enterprise-iac`

**Target tag:** `v3.0.0`

### Scope

1. Implement automated Terraform formatting and validation checks for pull requests and relevant pushes.
2. Integrate infrastructure-as-code security scanning.
3. Review security findings and implement appropriate remediations.
4. Document intentional exceptions, residual risks, and conditions that require reassessment.

The broader configuration/module review is moved to Iteration 6. Terraform state strategy and remote backend implementation are moved to Iteration 7.

### Acceptance criteria

- [ ] CI runs Terraform formatting and validation.
- [ ] Security scanning runs automatically and produces reviewable results.
- [ ] Findings are remediated or have documented, justified exceptions.
- [ ] Intentional exceptions identify their rationale and when reassessment is required.
- [ ] Terraform configuration passes formatting and validation.
- [ ] Documentation accurately reflects implemented security controls and limitations.
- [ ] All changes are committed atomically by logical change and pushed to the feature branch.
- [ ] The final review and applicable CI checks pass before merging.
- [ ] The accepted branch is merged into `main` and tagged `v3.0.0`.

### Release restrictions

Do not apply infrastructure as part of the release process unless separately requested and explicitly approved.

## 4. Iteration 4 — Documentation and audit completion

**Feature branch:** `feature/iteration-4-documentation-audit`

### Scope

Complete the documentation and audit evidence needed for a maintainable, reviewable Terraform project.

Review and reconcile:

- `README.md`
- `doc/ARCHITECTURE.md`
- `doc/SECURITY.md`
- `doc/adr/`
- `doc/runbooks/terraform-deployment.md`
- `doc/runbooks/terraform-destruction.md`
- `doc/runbooks/bastion-access-troubleshooting.md`

### Acceptance criteria

- [ ] Architecture documentation matches the actual Terraform resources and traffic flows.
- [ ] Security documentation describes implemented controls, limitations, and accepted risks.
- [ ] ADRs follow the existing project template and record accepted decisions accurately.
- [ ] Deployment and destruction runbooks provide safe, ordered procedures with explicit review and approval gates.
- [ ] The documentation distinguishes current implementation from deferred or proposed functionality.
- [ ] No documentation claims that infrastructure was deployed or tested when that has not occurred.
- [ ] Cross-references, filenames, resource names, and commands are verified.
- [ ] Documentation changes are reviewed and committed in logical units.
- [ ] The Iteration 4 completion review passes before Iteration 5 begins.

Iteration 4 does not need a standalone version tag unless a separately useful release is justified.

## 5. Iteration 5 — Local-ready verification and release

**Feature branch:** `feature/iteration-5-local-ready-release`

**Target tag:** `v5.0.0`

### Objective

Deliver a stable version that an individual developer can clone and use without provisioning a remote Terraform backend.

### Scope

- Complete end-to-end local workflow verification.
- Verify Terraform initialization, formatting, validation, and planning.
- Complete the final security and documentation review.
- Confirm that the repository does not require an S3 backend to initialize and inspect a plan.
- Establish a reproducible release from `main`.

### Acceptance criteria

- [ ] A clean checkout of the release candidate can be initialized locally.
- [ ] Terraform formatting and validation pass.
- [ ] CI and infrastructure security scanning pass their defined acceptance requirements.
- [ ] Required configuration inputs and the example variable file are documented.
- [ ] State files, sensitive variable files, and saved plan files are excluded from Git as intended.
- [ ] The local deployment runbook accurately describes initialization, planning, and safe review.
- [ ] A Terraform plan is generated and inspected for unexpected changes.
- [ ] No infrastructure is applied as part of acceptance testing.
- [ ] All changes are reviewed and committed.
- [ ] The accepted changes are merged into `main`.
- [ ] Tag `v5.0.0` points to the accepted release commit.
- [ ] The tag and its release notes identify this as the local-ready release.

### Compatibility guarantee

A user checking out `v5.0.0` must not need a pre-existing S3 state bucket, remote backend permissions, or a backend migration to initialize and plan the project.

This release is a stable milestone, not the end of the project.

## 6. Iteration 6 — Configuration and modular architecture

**Feature branch:** `feature/iteration-6-modular-environment-architecture`

**Target tag:** `v6.0.0`

### Objective

Implement the configuration structure, reusable module boundaries, and environment separation required to move the project toward its target enterprise-ready architecture while preserving a practical local workflow.

### Scope

- Implement the modular Terraform architecture defined in ADR-0004.
- Separate networking, security, compute, and Flow Logs responsibilities into reusable modules.
- Establish the development environment root configuration.
- Define explicit module inputs, outputs, and dependencies.
- Implement independent local Terraform state for each environment.
- Preserve the existing local execution workflow.
- Update CI workflows to validate the environment root and reusable modules.
- Update architecture documentation and ADR implementation references.
- Preserve existing infrastructure and security decisions.
- Defer S3 remote state implementation to Iteration 7.

### Acceptance criteria

- [ ] A documented architecture review defines the target configuration, module boundaries, and environment separation.
- [ ] The agreed module architecture is implemented and verified; any deferred component has a documented rationale and acceptance decision.
- [ ] If modules are introduced, their inputs, outputs, responsibilities, and dependencies are documented.
- [ ] Environment separation is explicit and does not rely on assumptions about the active environment.
- [ ] Development and future environments cannot accidentally share state unintentionally.
- [ ] No environment or module change silently introduces a remote backend dependency.
- [ ] The local workflow from Iteration 5 remains supported and is revalidated.
- [ ] Formatting, initialization, validation, CI, and security scanning pass.
- [ ] Documentation and ADRs reflect the final architecture.
- [ ] A reviewed Terraform plan shows no unexpected changes.
- [ ] Changes are merged into `main` only after acceptance.
- [ ] Tag `v6.0.0` identifies the accepted release.


## 7. Iteration 7 — Terraform state strategy and final release

**Feature branch:** `feature/iteration-7-remote-state-final-release`

**Target tag:** `v7.0.0`

### Objective

Implement a secure and recoverable remote-state workflow for shared use while retaining local execution where practical.

### Scope

- Finalize the Terraform state strategy ADR.
- Design and implement the S3 backend workflow.
- Establish a dedicated `bootstrap/terraform-state/` Terraform root using local state to provision the S3 backend bucket.
- Keep bootstrap state local and securely backed up; do not store it in the bucket it provisions.
- Configure S3 versioning, SSE-S3 encryption, public-access blocking, and HTTPS-only bucket access.
- Configure Terraform's native S3 lockfile mechanism using `use_lockfile = true`.
- Configure independent S3 state keys for each environment.
- Preserve backend-disabled local initialization and validation.
- Configure and document state locking, least-privilege access control, migration, and recovery.
- Complete final project documentation and release verification.

### Acceptance criteria

#### State architecture

- [x] The ADR distinguishes local state from remote state and explains the trade-offs.
- [x] The selected backend and its operational prerequisites are documented.
- [x] The backend bootstrap process is separate from the infrastructure that consumes the backend.
- [x] The state design addresses concurrency, encryption, least-privilege access, and recovery.
- [x] The S3 design includes versioning, public-access blocking, and appropriate transport security.
- [x] Terraform's supported native S3 lockfile mechanism is evaluated and configured if the S3 backend is selected.
- [x] State and saved plan files remain excluded from version control.
- [x] No secrets or sensitive state contents are added to source control or logs.
- [x] The bootstrap configuration uses local state and is independent of the environment configurations that consume the S3 backend.
- [x] The bootstrap state is excluded from version control and has documented secure backup procedures.
- [x] The S3 backend uses SSE-S3 encryption, bucket versioning, public-access blocking, and HTTPS-only access.
- [x] The development environment uses a separate S3 state key and Terraform's native S3 lockfile.
- [x] The actual backend configuration is excluded from version control; a non-sensitive example is provided.

#### Bootstrap and migration

- [x] Backend provisioning instructions are reproducible and reviewed.
- [x] The procedure verifies that the intended bucket and key are used.
- [x] State migration, if required, includes a verified backup and a reviewed migration procedure.
- [x] Recovery instructions explain how to restore a prior state version safely.
- [x] The procedure requires a subsequent plan review after restoration or migration.
- [x] No existing state is deleted or overwritten without explicit approval.

#### Compatibility and testing

- [x] The remote-state workflow is verified using the documented bootstrap prerequisites.
- [x] The local workflow remains available and is tested independently.
- [x] Backend-specific configuration does not force local users to provision remote infrastructure.
- [x] Formatting, initialization, validation, CI, security scanning, and documentation checks pass.
- [x] The final Terraform plan is reviewed and contains no unexpected changes.
- [x] No infrastructure deployment is performed without separate explicit approval.
- [x] The bootstrap root can be initialized and validated locally without a remote backend.
- [x] The development root can be initialized and validated locally using `terraform init -backend=false`.
- [x] CI initializes and validates both the bootstrap and development roots without requiring AWS credentials or a remote state bucket.

#### Final release

- [x] All Iteration 7 changes are reviewed and committed.
- [ ] All required acceptance criteria are satisfied.
- [ ] Changes are merged into `main`.
- [ ] Tag `v7.0.0` points to the accepted final release commit.
- [ ] Release notes describe supported workflows, backend prerequisites, migration considerations, and known limitations.
- [x] Documentation identifies `v7.0.0` as the final planned project milestone.

## 8. Branch and commit policy

1. Create one feature branch per iteration, with its scope and acceptance criteria documented.
2. Keep changes on the branch limited to the iteration's agreed scope.
3. Use multiple atomic commits for logically distinct changes.
4. Run relevant formatting, validation, tests, security scanning, and plan review before requesting a merge.
5. Review the complete diff and the final Git status before committing or merging.
6. Merge accepted work into `main`.
7. Create release tags only after acceptance criteria pass.
8. Never move or reuse an existing release tag to point at different code.
9. Preserve prior releases as reproducible reference points.
10. Do not treat a successful plan as approval to apply infrastructure.

## 9. Release verification checklist

Before any release tag is created:

- [ ] Confirm the feature branch and target release scope.
- [ ] Confirm that the working tree is clean.
- [ ] Confirm the expected commits and review the final diff.
- [ ] Run `terraform fmt -check -recursive`.
- [ ] Initialize Terraform using the workflow appropriate to the release.
- [ ] Run `terraform validate`.
- [ ] Confirm CI and security scanning results.
- [ ] Review the documentation and ADRs.
- [ ] Generate and inspect a Terraform plan where the required configuration and credentials are available.
- [ ] Investigate unexpected changes rather than bypassing them.
- [ ] Confirm that no apply or destructive action is implied by the release process.
- [ ] Merge the accepted branch into `main`.
- [ ] Create the release tag on the accepted commit.
- [ ] Verify the tag and record release notes.

If a check cannot be run, document the reason and obtain an explicit acceptance decision rather than silently treating the check as passed.

## 10. Change control

This roadmap is the planning baseline for Iterations 3–7. Changes to scope, acceptance criteria, or release numbering must be documented and reviewed before implementation.

Existing release tags remain immutable. The new roadmap does not retroactively change the contents or meaning of any previously created tag.

Any deployment, state migration, resource destruction, or other consequential AWS operation requires separate review and explicit approval.

## 11. Proposed: Iteration 8 — Session Manager access and private AWS connectivity

**Status:** Proposed. This was raised by the November 2026 live verification; see [the evidence](evidence/2026-11-live-verification.md) and the known limitations in [SECURITY.md](SECURITY.md).

**Target tag:** `v8.0.0`

### Objective

Replace SSH-through-a-bastion with AWS Systems Manager Session Manager over interface VPC endpoints (AWS PrivateLink), and give the instances a controlled path to AWS services and OS patches, without adding internet egress.

### Proposed scope

- Add an EC2 instance role and instance profile with the minimum SSM permissions (for example, `AmazonSSMManagedInstanceCore`).
- Add interface VPC endpoints for `ssm`, `ssmmessages`, and `ec2messages` in the private subnet, with an endpoint security group that allows HTTPS only from the instance security groups.
- Add an S3 gateway endpoint for Amazon Linux 2023 repository access and patching, after confirming repository hosting in the target region.
- Retire the bastion's public IP and inbound SSH, or remove the bastion entirely once Session Manager is verified.
- Remove the `CKV2_AWS_41` and `CKV_AWS_88` Checkov skips that exist only because of the current bastion and no-role design.
- Record the decision as a new ADR that supersedes the relevant parts of ADR-0002.

### Proposed acceptance criteria

- [ ] `aws ssm start-session` reaches the private instance with no inbound security-group rules and no public IP.
- [ ] The private instance can run `dnf check-update` through the S3 gateway endpoint while still failing `curl` to the public internet.
- [ ] The route table and security groups are verified separately, so each isolation control is shown to work on its own.
- [ ] Endpoint hourly costs are documented, and the environment is destroyed after verification.
