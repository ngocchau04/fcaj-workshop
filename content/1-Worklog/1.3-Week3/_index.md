---
title: "Week 3 Worklog"
date: 2026-07-06
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

## Optimizing the System – Mastering Cloud Excellence

### Overview

During the third week of my internship, I studied how an AWS system can be evaluated and improved beyond its initial deployment. I organized the available optimization topics around five areas: operational excellence, security, reliability, performance efficiency, and cost optimization. The purpose was to understand the architectural decisions and AWS services associated with each area, not to claim that every advanced solution had already been implemented.

### Tasks to Be Carried Out This Week

| Day | Task | Start Date | Completion Date |
| --- | --- | --- | --- |
| 2 | - Study operational automation, monitoring, tagging, remote administration, and Infrastructure as Code.<br>- Identify how these capabilities support repeatable operations and incident response. | 07/06/2026 | 07/06/2026 |
| 3 | - Review identity controls, permissions boundaries, security assessment, application protection, and encryption.<br>- Relate these controls to least privilege and layered security. | 07/07/2026 | 07/07/2026 |
| 4 | - Explore backup strategies, high availability, fault tolerance, and connectivity between multiple VPCs.<br>- Consider recovery requirements and failure scenarios. | 07/08/2026 | 07/08/2026 |
| 5 | - Study container deployment, delivery automation, storage choices, data platforms, and scalable database design.<br>- Identify factors that affect performance and scalability. | 07/09/2026 | 07/09/2026 |
| 6 | - Review right-sizing, pricing commitments, cost visualization, and advanced spend analysis.<br>- Summarize how the five optimization areas influence architecture decisions. | 07/10/2026 | 07/10/2026 |

### Tasks Completed

* **Operational excellence:** Reviewed automation with [AWS Lambda](https://000022.awsstudygroup.com/), monitoring with [Amazon CloudWatch and Grafana](https://000029.awsstudygroup.com/), resource organization using [tags and Resource Groups](https://000027.awsstudygroup.com/), tag-based [EC2 access through IAM](https://000028.awsstudygroup.com/), management automation with [AWS Systems Manager](https://000031.awsstudygroup.com/), secure access through [Session Manager](https://000058.awsstudygroup.com/), and Infrastructure as Code with [AWS CloudFormation](https://000037.awsstudygroup.com/).
* **Security:** Studied organizational access with [AWS Single Sign-On](https://000012.awsstudygroup.com/), [IAM permissions boundaries](https://000030.awsstudygroup.com/), [conditions for limiting role transfer](https://000044.awsstudygroup.com/), assessment with [AWS Security Hub](https://000018.awsstudygroup.com/), application protection using [AWS WAF](https://000026.awsstudygroup.com/), and key management with [AWS KMS](https://000033.awsstudygroup.com/).
* **Reliability:** Reviewed backup planning with [AWS Backup](https://000013.awsstudygroup.com/), direct VPC connectivity through [VPC Peering](https://000019.awsstudygroup.com/), and centralized network connectivity with [AWS Transit Gateway](https://000020.awsstudygroup.com/).
* **Performance efficiency:** Explored [Docker](https://000015.awsstudygroup.com/), [Amazon ECS](https://000016.awsstudygroup.com/), deployment using [AWS CodePipeline](https://000017.awsstudygroup.com/), [application deployment automation](https://000023.awsstudygroup.com/), [File Storage Gateway](https://000024.awsstudygroup.com/), [Amazon FSx](https://000025.awsstudygroup.com/), [data lakes on AWS](https://000035.awsstudygroup.com/), and [advanced DynamoDB architecture](https://000039.awsstudygroup.com/).
* **Cost optimization:** Studied [Savings Plans and Reserved capacity](https://000042.awsstudygroup.com/), [Amazon EC2 resource optimization](https://000032.awsstudygroup.com/), [cost visualization](https://000034.awsstudygroup.com/), and advanced analysis with [AWS Glue and Amazon Athena](https://000040.awsstudygroup.com/).

### Results Achieved

By the end of the week, I could categorize optimization requirements and connect them with relevant AWS capabilities. I understood that monitoring and automation improve operations, layered controls strengthen security, backup and redundant connectivity support reliability, suitable compute and storage patterns affect performance, and usage analysis guides cost decisions. I also developed a clearer checklist for evaluating future architecture choices.

### Lessons Learned

Optimization is a continuous process rather than a final step after deployment. Improving one area may introduce trade-offs in another—for example, higher availability can increase cost and operational complexity. Therefore, optimization decisions should be based on measurable requirements, monitoring data, and the actual needs of the workload.
