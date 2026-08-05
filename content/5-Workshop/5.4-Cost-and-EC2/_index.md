---
title: "Cost controls and EC2 launch"
date: 2026-08-05
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

## Create an AWS Budget first

**Objective:** expose budget risk before deploying resources.

In the **AWS Console**, open Billing and Cost Management → Budgets → Create budget:

1. Select a monthly cost budget.
2. Set the budget to `15 USD`.
3. Add `80%` (`12 USD`) and `100%` (`15 USD`) thresholds.
4. Enter recipient addresses only in the Console and redact them in evidence.

**Expected result:** Budgets shows a 15 USD budget and two thresholds. Billing data is delayed, and a budget only alerts; it does not stop or terminate EC2.

## Launch EC2

**Objective:** create a server that matches the verified architecture.

In the **EC2 Console**, select **Asia Pacific (Singapore) — `ap-southeast-1`**, then launch an instance with:

| Setting | Value |
|---|---|
| Operating system | An AWS-supported Ubuntu LTS image |
| Instance type | `t3.medium` — 2 vCPU, 4 GiB RAM |
| Key pair | The team's key pair; download and protect the PEM file |
| Network | A VPC and public subnet used for the demo |
| Public IPv4 | Enable |
| Root EBS | Approximately 30 GiB in the report's reconciled configuration |

Do not expose the account ID, instance ID, Public IPv4, or real key name in public evidence. Wait for `Running` and Status checks `2/2`.

## Configure the Security Group

**Objective:** expose only the two ports used by the current architecture.

| Type | Port | Source | Purpose |
|---|---:|---|---|
| SSH | 22 | `YOUR_IP/32` | Administration from one address |
| HTTP | 80 | Demo audience; use `0.0.0.0/0` only for a necessary public demo | Kotaemon access |

Do not open port `7860`; Docker maps EC2 port 80 to container port 7860. HTTP is unencrypted, so do not upload sensitive documents, and close or restrict the rule after the demo.

**Local PowerShell — connection checks:**

```powershell
ssh -i "KEY_FILE" ubuntu@PUBLIC_IP
Test-NetConnection PUBLIC_IP -Port 80
```

The port 80 check succeeds only after the container starts. For an SSH timeout, obtain the current Public IPv4, verify your network IP, and confirm that the Security Group is attached to the instance.

{{% notice note %}}
**Evidence TODO:** capture the `Running`/`2/2` instance, root EBS configuration, and two inbound rules after redacting account ID, instance ID, IP, username, and key-pair name. The report verifies these steps, but the DOCX does not contain the individual screenshots.
{{% /notice %}}
