# Architecture Overview

## 1. Purpose

This document describes the network architecture for the AWS Bastion and Private EC2 Terraform project.

The project is a proof of concept (POC) designed to demonstrate network segmentation, controlled administrative access, and private-instance isolation. It also establishes a foundation for future improvements involving security, scalability, and operational practices.

## 2. Architecture Overview

The infrastructure is deployed in a dedicated VPC with separate public and private subnets.

The public subnet hosts the bastion EC2 instance, which provides the designated SSH entry point. The private subnet hosts an EC2 instance without a public IP address.

The public subnet has a default route to the Internet Gateway. The private subnet has no internet default route, and no NAT Gateway or VPC endpoints are currently configured.

## 3. Network Addressing

| Component | CIDR | Purpose |
|---|---|---|
| VPC | `10.20.0.0/16` | Dedicated project network |
| Public subnet | `10.20.1.0/24` | Bastion host |
| Private subnet | `10.20.2.0/24` | Private EC2 workload |

The VPC CIDR was selected to avoid overlapping with the identified existing VPCs and to provide room for future subnet allocations.

See [ADR-0001: VPC CIDR Allocation](adr/0001-network-cidr-allocation.md).

## 4. Architecture Diagram

```mermaid
flowchart TB
    Admin["Administrator workstation"]
    Internet["Internet"]
    IGW["Internet Gateway"]

    subgraph VPC["VPC: 10.20.0.0/16"]
        subgraph Public["Public subnet: 10.20.1.0/24"]
            Bastion["Bastion EC2<br/>Public IP<br/>SSH ingress: admin CIDR"]
        end

        subgraph Private["Private subnet: 10.20.2.0/24"]
            PrivateEC2["Private EC2<br/>No public IP<br/>SSH ingress: bastion SG"]
        end
    end

    Admin -->|"SSH TCP/22"| Internet
    Internet --> IGW
    IGW --> Bastion
    Bastion -->|"SSH TCP/22"| PrivateEC2
```

The diagram illustrates the intended administrative path. It is a logical representation and does not depict every AWS routing or security-group evaluation detail.

## 5. Components

### VPC

The VPC provides the project's network boundary and address space. Its CIDR is `10.20.0.0/16`.

### Public subnet

The public subnet uses `10.20.1.0/24` and hosts the bastion EC2 instance.

Its route table includes a default route to the Internet Gateway. Internet reachability also depends on the instance's public addressing and applicable network security controls.

### Private subnet

The private subnet uses `10.20.2.0/24` and hosts the private EC2 instance.

The instance does not receive a public IP address. The private subnet has no configured internet default route, and the design does not currently include a NAT Gateway or VPC endpoints.

### Internet Gateway

The Internet Gateway provides the VPC's internet connectivity path for resources configured with suitable routing, addressing, and security controls. The public subnet's default route points to this gateway.

### Security groups

The security groups enforce the intended SSH access boundaries:

- Bastion ingress allows TCP port 22 from the configured administrator CIDR.
- Private-instance ingress allows TCP port 22 from the bastion security group.
- Bastion egress explicitly allows TCP port 22 to the private-instance security group.
- Neither security group has unrestricted egress configured.

Security groups are stateful, allowing response traffic for permitted connections.

### EC2 instances

Both instances use the configured Amazon Linux 2023 AMI lookup and are configured to require IMDSv2, use encrypted `gp3` root volumes, and enable EC2 API termination protection.

The bastion receives a public IP address. The private instance does not.

## 6. Traffic Flows

### Administrative SSH to the bastion

1. The administrator initiates an SSH connection to the bastion's public IP.
2. The public subnet's routing and Internet Gateway provide the internet connectivity path.
3. The bastion security group permits inbound SSH only from the configured administrator CIDR.
4. The administrator must also possess valid SSH credentials.

### SSH from the bastion to the private instance

1. The administrator establishes an SSH session to the bastion.
2. From the bastion, the administrator initiates SSH to the private instance's private IP.
3. The bastion security group's egress rule permits TCP port 22 to the private-instance security group.
4. The private-instance security group permits inbound TCP port 22 from the bastion security group.
5. The private subnet's local VPC routing supports communication between the two subnets.

This design avoids exposing the private instance directly to the internet.

### Outbound traffic from the private instance

The private instance has no internet default route and no explicitly configured security-group egress rules.

Consequently, general outbound internet access is not provided by the current design. Additional connectivity must be designed and reviewed if future workloads require it.

## 7. Current Limitations

- The architecture was deployed and verified in November 2026 (`us-east-2`), then fully destroyed. No deployment currently exists.
- SSH through the bastion is the designed administrative access method.
- AWS Systems Manager Session Manager is not configured.
- There is no NAT Gateway or VPC endpoint configuration.
- The design includes one public subnet and one private subnet; multi-AZ resilience has not been established.
- VPC Flow Logs delivery to CloudWatch Logs was observed on the November 2026 deployment. Detailed EC2 monitoring has not been verified.
- Alerting, incident-response procedures, and operational recovery capabilities are not fully established.

These limitations are intentional POC boundaries, not claims that the architecture is production-ready.

## 8. Terraform Configuration Architecture

The Terraform configuration uses separate environment root configurations and reusable infrastructure modules.

The initial environment is `development`, located at:

`environments/development/`

The development environment root is responsible for:
- AWS provider configuration and region selection.
- Environment-specific input variables and configuration values.
- Composing the reusable infrastructure modules.
- Centrally applying provider-level default tags.
- Exposing relevant infrastructure outputs.

Infrastructure responsibilities are separated into the following modules:

| Module | Responsibility |
|---|---|
| `modules/networking/` | VPC, subnets, Internet Gateway, route tables, and routing |
| `modules/security/` | Bastion and private EC2 security groups and access rules |
| `modules/compute/` | Amazon Linux 2023 lookup and EC2 instances |
| `modules/flow-logs/` | CloudWatch log group, IAM permissions, and VPC Flow Logs |

Each environment maintains an independent Terraform state. The state architecture separates the bootstrap root from the environment roots that consume the remote backend.

The `bootstrap/terraform-state/` root uses Terraform's default local backend. It is responsible for provisioning the S3 bucket intended to hold environment state. Its own state must remain outside that bucket and must be protected and backed up securely.

The `environments/development/` root declares an S3 backend with a separate state key: `environments/development/terraform.tfstate`. The backend uses native S3 lockfile-based locking through `use_lockfile = true`. The actual `backend.hcl` configuration is local and excluded from version control; `backend.hcl.example` provides a non-sensitive template.

The development backend declaration and bootstrap configuration have been implemented, locally validated, and validated in CI. In November 2026, the following were verified against live AWS resources:

- the S3 bucket was provisioned
- the development state was migrated from local state to S3
- remote locking blocked a concurrent plan
- `terraform plan` reported no changes after the migration

The environment and the bucket were then destroyed. State recovery has not been verified. Local validation remains available through `terraform init -backend=false`. For short-lived runs, local-state mode is available through a gitignored `backend_override.tf` (see the [Terraform Deployment Runbook](runbooks/terraform-deployment.md)).

The modular configuration preserves the network architecture and security decisions documented in this document and the associated architecture decision records.

## 9. Related Documentation

- [Security Design](SECURITY.md)
- [ADR-0001: VPC CIDR Allocation](adr/0001-network-cidr-allocation.md)
- [ADR-0002: Bastion-Based SSH Access](adr/0002-bastion-ssh-access.md)
- [ADR-0003: Private Instance Isolation](adr/0003-private-instance-isolation.md)
- [ADR-0004: Modular Architecture and Environment Isolation](adr/0004-modular-architecture-and-environment-isolation.md)
- [Project Roadmap](ROADMAP.md)