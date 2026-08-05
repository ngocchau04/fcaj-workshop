---
title: "Cost, cleanup, and future work"
date: 2026-08-05
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

## Cost estimate

The following values are internal estimates from the report, not current AWS quotations. The reconciled column uses approximately 30 GiB of root EBS, excludes CloudWatch Logs because they are not deployed, retains EC2/Public IPv4/S3/one Alarm assumptions from the planning file, and adds a 15% contingency. Recheck the AWS Pricing Calculator on the deployment date.

| Scenario | Excel estimate: 60 GiB EBS + Logs | Reconciled: ~30 GiB EBS, no Logs | Assessment against 15 USD budget |
|---|---:|---:|---|
| 60 hours/month | 11.36 USD | about 7.48 USD | Below budget |
| 120 hours/month | 15.35 USD | about 11.47 USD | Excel estimate is slightly over |
| 24/7 | 55.89 USD | about 52.00 USD | Unsuitable for the demo budget |

Stopping EC2 when idle reduces compute cost, but root EBS and S3 still incur storage charges. Public IPv4/Elastic IP and other resources must also be checked against pricing applicable at the time of use.

## Cleanup

**Objective:** preserve evidence and backup before removing billable resources.

1. Save redacted screenshots and submission artifacts.
2. Run the final backup; verify objects, file count, and size.
3. Stop EC2 for a temporary pause; terminate only after confirming it is no longer needed.
4. Review root EBS/detached volumes and delete unused volumes after backup.
5. Delete unnecessary snapshots and release any Elastic IP.
6. Keep S3 private; when no longer required, empty and delete the bucket.
7. Delete the CloudWatch Alarm and any experimental log group if one was created.
8. Delete the custom Security Group after no resource references it.
9. Detach/delete the project-specific IAM Role and policy.
10. Remove `.env` from decommissioned hosts and rotate the Gemini API key if exposure is possible.
11. Recheck Billing and Cost Explorer after cleanup.

{{% notice warning %}}
Cleanup is **not yet performed** because resources are still needed for the report. Do not mark it complete until resource-state evidence and a post-cleanup billing check exist.
{{% /notice %}}

## Conclusion

The workshop defines a **demo-ready MVP** deployment: Kotaemon runs on one EC2 instance, its root EBS volume holds bind-mounted data, S3 keeps a private backup, an IAM Role supplies temporary permissions, CloudWatch provides basic metrics/Alarm, and AWS Budgets tracks cost. Gemini chat and embedding remain external to AWS.

The single-EC2 architecture is easy to understand, quick, and economical for a demo, but it has a single point of failure, a changeable Public IPv4, unencrypted HTTP, and no automatic scaling. It is therefore not production-ready.

## Future improvements

Priorities are:

1. Complete persistence, restore, and cleanup evidence.
2. Add HTTPS and a stable domain.
3. Add an SNS/email Alarm action and test notification receipt.
4. Collect memory, disk, and application logs with CloudWatch Agent/Logs and suitable retention.
5. Automate backups, retention, and periodic restore testing.
6. Build a benchmark set for top-10 retrieval, groundedness, citations, P50/P95 latency, and indexing time.
7. Add CI/CD after the build/deployment procedure is stable.
8. Consider ALB, ECS, ECR, and EFS only when multiple instances, an SLA, and budget justify them.
9. Describe Amazon Bedrock/Cohere Multilingual as integrated only after configuration, build, deployment, re-indexing, and successful testing.
10. Treat GraphRAG as future research, not a current system feature.
