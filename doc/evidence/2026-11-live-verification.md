# Evidence: Live Verification, November 2026

- **Date:** 2026-11-28 to 2026-11-29
- **Region:** `us-east-2`
- **Environment:** `environments/development`
- **Status:** Deployed, verified, and destroyed after testing to control cost

This document records what was checked against running AWS resources, and how. The README's [Live verification](../../README.md#live-verification-november-2026-us-east-2) section summarizes the results.

**Redaction:** the AWS account ID and the administrator's public IP address are covered with solid boxes in the screenshots below. Everything else shown (public IPs, instance, VPC, and ENI IDs) belonged to resources that have since been destroyed or released.

## 1. Administrative access path: workstation → bastion → private instance

The bastion was reachable over SSH from the approved administrator CIDR only. From the bastion, SSH to the private instance (`10.20.2.20`) succeeded. This is the only permitted path, because the private security group accepts port 22 solely from the bastion security group.

![SSH from the workstation to the bastion, then from the bastion to the private instance](img/01-ssh-via-bastion-to-private.png)

**Note:** this session used SSH agent forwarding (`ssh -A`). The runbook now recommends `ssh -J` (ProxyJump) instead, so the private key and agent are never exposed on the bastion. See [bastion-access-troubleshooting.md](../runbooks/bastion-access-troubleshooting.md).

## 2. Private instance cannot reach the internet

From the private instance:

```bash
curl -m 5 https://aws.amazon.com
# curl: (28) Connection timed out after 5002 milliseconds
```

The timeout reflects two independent controls, either of which would block the traffic on its own:

| Control | Configuration |
|---|---|
| Route table | The private route table has only the `local` route: no internet gateway route and no NAT. |
| Security group | The private security group has no egress rules, so outbound packets are dropped at the network interface. |

The request times out instead of failing immediately because security groups drop packets silently and never send a reject. DNS still resolves, because traffic to the Amazon-provided VPC resolver isn't filtered by security groups.

**Limitation:** this test shows the combined result. It doesn't show which of the two controls blocked the packet. Checking each control separately (the route table on its own, then the security group on its own) is a follow-up item. See the roadmap.

## 3. VPC Flow Logs record rejected traffic

Flow logs were delivered to the CloudWatch log group `/aws/vpc/aws-bastion-private-ec2/flow-logs`. Filtering for `REJECT` returned records such as:

| Direction | Source → Destination | Protocol / port | Meaning |
|---|---|---|---|
| Inbound | `185.223.235.50` → bastion `10.20.1.49` | TCP `36673` | An internet scan rejected by the bastion security group, which allows only SSH from the administrator CIDR |
| Inbound | `172.234.21.101` → bastion `10.20.1.49` | TCP `5910` | Another internet scan, rejected |
| Outbound | bastion `10.20.1.49` → `52.207.222.50`, `3.94.91.31` | UDP `123` (NTP) | The bastion trying to reach public NTP pool servers, rejected because its only egress rule is SSH to the private security group |

The outbound NTP rejects are expected with this egress design. Amazon Linux 2023 also uses the link-local Amazon Time Sync Service (`169.254.169.123`), which security groups don't filter, so these rejects don't mean the clock was out of sync. They do show that the hosts have no general outbound path, which also means they have no patching path. See the known limitations in [SECURITY.md](../SECURITY.md).

![curl timing out from the private instance, and CloudWatch Logs returning REJECT flow-log records](img/02-private-egress-blocked-and-flow-log-rejects.png)

Command used from Git Bash. `MSYS_NO_PATHCONV=1` stops Git Bash from rewriting the leading `/` of the log-group name into a Windows path:

```bash
MSYS_NO_PATHCONV=1 aws logs filter-log-events \
  --log-group-name /aws/vpc/aws-bastion-private-ec2/flow-logs \
  --filter-pattern REJECT --max-items 5 --region us-east-2
```

## 4. Teardown

All environment resources were destroyed after verification. A read-only check afterwards found no instances, no project VPC, and no flow-log group remaining in `us-east-2`. The S3 state bucket was intentionally kept, because it has `prevent_destroy` enabled. See [terraform-destruction.md](../runbooks/terraform-destruction.md).
