---
title: "Monitoring and security"
date: 2026-08-05
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

## Monitor EC2 with CloudWatch

**Objective:** observe available default signals without presenting CloudWatch Agent or Logs as deployed.

In the **EC2 Console**, select the instance → Monitoring and inspect:

- `CPUUtilization`
- `NetworkIn`
- `NetworkOut`
- `StatusCheckFailed`

Perform one upload/index and chat session, then adjust the graph time range to expose traffic. Expected result: the graphs contain datapoints. Default EC2 metrics do not include memory, disk usage, or application logs.

## Create an Amazon CloudWatch Alarm

From the `CPUUtilization` graph, choose Create alarm and configure **Greater than 70%**. Give it a clear name, verify the target instance, and create it.

{{% notice warning %}}
The current alarm has **no SNS or email action**. It changes state in the AWS Console but sends no proactive notification. SNS/email remains an optional improvement until receipt is configured and tested.
{{% /notice %}}

**Expected result:** the Alarm shows the correct metric, threshold, and instance, while Actions shows no action. `Insufficient data` immediately after creation can be normal while waiting for datapoints.

## Verify security

**Objective:** confirm implemented controls and document the HTTP limitation.

**EC2 Ubuntu, inside the repository:**

```bash
cd ~/fcaj-rag-chat
git check-ignore .env
git status --short
git ls-files | grep -E '(^|/)(\.env|.*\.pem)$' && echo "Review tracked secret files" || true
stat -c '%a %n' .env
```

Expected result: `.env` is ignored, no PEM/`.env` file is tracked, and `.env` has mode `600`. Never print the API key value.

**AWS Console:**

1. S3 Block Public Access is enabled with no public bucket policy or ACL.
2. SSH 22 is limited to `YOUR_IP/32`.
3. HTTP 80 is open only for the required demo window/audience.
4. EC2 uses an IAM Role; no long-term Access Key exists in `.env` or `~/.aws/credentials`.
5. S3 permissions contain only required actions for the target bucket/prefixes.

HTTP over a Public IPv4 does not protect data in transit. Do not use sensitive documents, change Kotaemon's default credentials, and restrict port 80 after the demo.

## Evidence rules

Before publishing screenshots, redact account ID, Public IPv4, ARN, username, email, instance ID, API key, and password. Keep the image clear enough to read metric or rule names without exposing sensitive values.

{{% notice note %}}
**Evidence TODO:** add the four metric graphs, CPU >70% Alarm with empty Actions, `.env` checks, private S3 settings, Security Group, and IAM Role. The report verifies basic monitoring/security, but the supplied DOCX contains no individual screenshots.
{{% /notice %}}
