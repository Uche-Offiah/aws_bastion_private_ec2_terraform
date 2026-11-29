# Runbook: Terraform Destruction

## 1. Purpose

This runbook describes how to review and execute Terraform destruction for the AWS Bastion and Private EC2 project.

Destroying infrastructure is a potentially destructive operation. The AWS account is shared with other projects, so scope and impact must be confirmed before any destructive action.

**Do not run `terraform destroy` without explicit approval.**

## 2. Preconditions

Before considering destruction:

- Confirm the AWS account, region, and Terraform workspace.
- Confirm that the Terraform state belongs to this project and does not manage unrelated resources.
- Review dependencies and identify any data or resources that must be retained.
- Confirm that destroying the infrastructure is intentional and approved.
- Ensure that required backups or other recovery measures exist.

## 3. Review the Planned Destruction

Generate a destroy plan:

```bash
terraform plan -destroy -out=tfplan-destroy
```

Inspect it:

```bash
terraform show -no-color tfplan-destroy
```

Verify that every resource proposed for destruction belongs to the intended project and that no unrelated resources will be affected.

If the plan includes unexpected resources, stop. Do not proceed until the scope has been understood and corrected.

## 4. EC2 Termination Protection

The EC2 instances in this project have API termination protection enabled.

Termination protection may prevent an instance from being terminated through the normal EC2 termination API until protection is disabled. Terraform destruction can therefore fail if this setting remains enabled.

Do not disable termination protection automatically as part of an unreviewed cleanup.

`modules/compute/main.tf` sets `disable_api_termination = true` on both the bastion and the private instance. It is not a variable. A destroy plan that runs while this setting is `true` fails when it reaches the instances.

If destruction is approved, disable protection through Terraform so that configuration and deployed state stay aligned. Run the following steps from the repository root:

1. Record the instance IDs so that you can verify termination later:

   ```bash
   terraform -chdir=environments/development output bastion_instance_id
   terraform -chdir=environments/development output private_instance_id
   ```

2. Confirm that the termination is intended and that required data is retained.
3. In your working copy only, change both occurrences of `disable_api_termination = true` in `modules/compute/main.tf` to `false`.
4. Plan and review the change:

   ```bash
   terraform -chdir=environments/development plan -out=tfplan-unprotect
   terraform -chdir=environments/development show -no-color tfplan-unprotect
   ```

   The plan must show **exactly two in-place updates** (`~`), both changing `disable_api_termination` from `true` to `false` on `module.compute.aws_instance.bastion` and `module.compute.aws_instance.private`. If it proposes anything else, especially a replacement, stop.

5. After approval, apply the reviewed plan:

   ```bash
   terraform -chdir=environments/development apply tfplan-unprotect
   ```

6. Continue with Sections 3 and 5 to generate, review, and apply the destroy plan.
7. After destruction, discard the local edit. **Never commit the unprotected configuration.**

   ```bash
   git restore modules/compute/main.tf
   ```

Saved plan files are created in `environments/development/` and are excluded by `.gitignore`. Delete them after use.

## 5. Execute Destruction

After the destroy plan has been reviewed and explicit approval obtained, execute the reviewed saved plan:

```bash
terraform apply tfplan-destroy
```

If the plan is stale or Terraform reports a state or dependency error, stop and investigate. Do not bypass the failure by issuing an unreviewed destroy command.

## 6. Verify the Result

After approved destruction, verify the intended resources have been removed.

```bash
terraform state list
```

An empty state list indicates that no resources remain in the current Terraform state, but it does not prove that all AWS resources associated with the project have been removed.

Check the AWS console or appropriate AWS CLI commands for residual resources and review any costs or data-retention obligations.

For the EC2 instances, use the IDs recorded in Section 4:

```bash
aws ec2 describe-instances \
  --instance-ids <bastion-instance-id> <private-instance-id> \
  --query "Reservations[].Instances[].[InstanceId,State.Name]" \
  --output table
```

Both instances must report `terminated`.

## 7. Destroying the Terraform State Bucket (Bootstrap Root)

The S3 state bucket is a critical dependency. Normal project operations do not destroy it. Destroy it only when the whole project is being decommissioned, and only with explicit approval.

**Preconditions:**

- Every environment whose state is stored in the bucket has already been destroyed, and `terraform state list` returns nothing for each one. After the bucket is deleted, Terraform can no longer manage any resource whose state was stored there.
- No other project stores state in the bucket.
- The local bootstrap state is backed up (see the [Terraform State Bootstrap Runbook](terraform-state-bootstrap.md), Section 10).

`bootstrap/terraform-state/main.tf` protects the bucket in two ways:

- `lifecycle { prevent_destroy = true }` makes Terraform refuse to plan the destruction.
- `force_destroy = false` makes AWS refuse to delete a bucket that still contains objects. The bucket is versioned, so it still holds every previous version of each state file and every lockfile.

Run the following steps from the repository root:

1. In your working copy only, edit `bootstrap/terraform-state/main.tf`. Set `force_destroy = true`, and set `prevent_destroy = false`.
2. Plan and apply the protection change:

   ```bash
   terraform -chdir=bootstrap/terraform-state plan -out=bootstrap-unprotect.tfplan
   terraform -chdir=bootstrap/terraform-state show -no-color bootstrap-unprotect.tfplan
   ```

   The plan must show **exactly one in-place update**: `force_destroy` changing to `true` on `aws_s3_bucket.state`. (`prevent_destroy` is a Terraform-only setting and does not appear in the plan.) After approval:

   ```bash
   terraform -chdir=bootstrap/terraform-state apply bootstrap-unprotect.tfplan
   ```

3. Generate, review, and apply the destroy plan:

   ```bash
   terraform -chdir=bootstrap/terraform-state plan -destroy -out=bootstrap-destroy.tfplan
   terraform -chdir=bootstrap/terraform-state show -no-color bootstrap-destroy.tfplan
   terraform -chdir=bootstrap/terraform-state apply bootstrap-destroy.tfplan
   ```

   With `force_destroy = true`, Terraform deletes every object version and delete marker before it deletes the bucket. **This permanently removes all stored state history.**

4. Verify that the bucket no longer exists:

   ```bash
   aws s3api head-bucket --bucket <state-bucket-name>
   ```

   Expected result: an error reporting `Not Found` (HTTP 404).

5. Discard the local edit. **Never commit the unprotected configuration.**

   ```bash
   git restore bootstrap/terraform-state/main.tf
   ```

6. Remove the stale Terraform working directories. The development root's cached backend settings refer to the deleted bucket.

   ```bash
   rm -rf environments/development/.terraform bootstrap/terraform-state/.terraform
   ```

7. Keep the bootstrap state backups and the pre-migration state backups as a record of the decommissioning.

Delete the saved `.tfplan` files in `bootstrap/terraform-state/` after use. They are excluded by `.gitignore`.

## 8. Important Considerations

- Do not manually delete resources without understanding the effect on Terraform state.
- Do not delete Terraform state as a way to clean up resources.
- Do not assume that deleting an EC2 instance removes every related resource.
- Root EBS volumes are configured for deletion on instance termination, but independently managed volumes, snapshots, or other resources may have different retention behavior.
- Preserve required data and evidence before destruction.
- Record the outcome of the cleanup and any resources intentionally retained.