---
title: "Architecture"
date: 2026-08-05
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

## Deployed AWS architecture

Before reading the diagram, note that the current deployment boundary contains only VPC/Security Group, EC2, the root EBS volume, S3, IAM, CloudWatch, and Budgets. Gemini is outside AWS.

![AWS architecture for Kotaemon RAG Chat](/images/2-Proposal/rag-aws-architecture.png)

*Figure 5.2-1 — Deployment architecture: a browser reaches EC2, EBS holds live data, S3 holds backups, CloudWatch monitors the instance, and Budgets tracks cost. The expected result is a clear separation of web, data, and management flows before resources are created.*

Main flows:

- Web: browser → Public IPv4 → Security Group → EC2 port 80 → container port 7860.
- Data: Kotaemon `/app/ktem_app_data` → bind mount → `/opt/fcaj/ktem_app_data` on the root EBS volume.
- Backup: EC2 → AWS CLI → IAM Role → `s3://BUCKET_NAME/ktem_app_data/`.
- Monitoring: EC2 metrics → CloudWatch → CPU Alarm; the operator checks the Console.
- Cost: billing data → AWS Budgets → 80% and 100% thresholds.
- Models: Kotaemon on EC2 → Gemini API outside AWS.

## Hybrid RAG flow

![Hybrid RAG processing flow](/images/2-Proposal/rag-processing-flow.png)

*Figure 5.2-2 — Processing flow reconciled with the report and the previously inspected source. After this step, the reader should understand that Kotaemon is a framework, not an AI model.*

The indexing flow is PDF/URL → load and normalize → 1,024-token chunks with 256-token overlap → Gemini embedding → Chroma for vectors, LanceDB for document/full-text data, and SQLite for metadata/configuration. For a question, the system creates a query embedding, combines vector and full-text search, retrieves 10 passages by default, builds context, calls Gemini chat, and displays citations. This is **standard Hybrid RAG**, not GraphRAG; the reranker list is currently empty.

## Service status

| Group | Component | Actual status |
|---|---|---|
| Core | EC2, EBS, S3 | Deployed |
| Supporting | IAM Role, VPC, Security Group, AWS Budgets | Deployed |
| Partial | CloudWatch metrics and CPU Alarm | Metrics/alarm exist; no action, Agent, or Logs |
| External | Gemini chat and embedding | Configured outside AWS |
| Not used | ALB, ECS, ECR, EFS, NAT Gateway | Not part of the current architecture |
| Future | SNS, Parameter Store, Bedrock/Cohere, GraphRAG | Not integrated or tested |

The report also distinguishes deployed and missing components explicitly:

![Current architecture and gaps](/images/2-Proposal/rag-current-architecture.png)

*Figure 5.2-3 — This status diagram prevents future components from being mistaken for active services. The expected result is to keep them out of the mandatory deployment path.*
