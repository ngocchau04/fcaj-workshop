---
title: "Workshop"
date: 2026-08-05
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

This workshop deploys a **demo-ready MVP** from a local environment to Amazon EC2. Kotaemon runs in Docker, application data persists on the root EBS volume, manual backups are copied to Amazon S3, Amazon CloudWatch exposes basic EC2 metrics, and AWS Budgets tracks cost. Gemini API supplies the chat and embedding models outside AWS.

{{% notice warning %}}
This is a single-server demo architecture, not a production-ready system. The workshop does not present ALB, ECS, ECR, EFS, CloudWatch Logs, CloudWatch Agent, SNS, Systems Manager Parameter Store, Amazon Bedrock, or Cohere as deployed components.
{{% /notice %}}

## Learning path

1. [Introduction](5.1-introduction/)
2. [Architecture](5.2-architecture/)
3. [Prerequisites and local validation](5.3-prerequisites-and-local/)
4. [Cost controls and EC2 launch](5.4-cost-and-ec2/)
5. [Deployment and persistent data](5.5-deploy-and-persist/)
6. [Backup and restore](5.6-backup-and-restore/)
7. [Monitoring and security](5.7-monitoring-and-security/)
8. [Operations and troubleshooting](5.8-operations-and-troubleshooting/)
9. [Cost, cleanup, and future work](5.9-cost-cleanup-and-future/)

## Workshop outcome

You will have a repeatable procedure to build and run Kotaemon, open `http://PUBLIC_IP`, verify the EBS bind mount, back up data to S3 through an IAM Role, monitor EC2, and clean up resources in a safe order.

Steps without complete evidence are marked **Evidence TODO** and are not treated as verified.
