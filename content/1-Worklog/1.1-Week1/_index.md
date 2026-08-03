---
title: "Week 1 Worklog"
date: 2026-06-22
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

## Explore AWS Services – Building Your AWS Foundation

### Overview

During the first week of my internship, I focused on building a foundation in cloud computing and core AWS services. The goal was to understand how the main components of AWS work together before making architecture decisions for the Kotaemon RAG project in the following weeks. At this stage, I concentrated on concepts and service roles rather than implementing the main project.

### Tasks to Be Carried Out This Week

| Day | Task | Start Date | Completion Date |
| --- | --- | --- | --- |
| 2 | - Review the basic concepts of AWS and cloud computing.<br>- Learn how cloud resources are provisioned and managed on demand.<br>- Become familiar with the AWS Management Console and AWS Regions. | 06/22/2026 | 06/22/2026 |
| 3 | - Study basic AWS account management and cost-control considerations.<br>- Compare IAM Users, IAM Groups, and IAM Roles.<br>- Learn the principle of least privilege. | 06/23/2026 | 06/23/2026 |
| 4 | - Explore the basic components of AWS networking:<br>&emsp;+ VPC<br>&emsp;+ Subnet<br>&emsp;+ Route table<br>&emsp;+ Security group | 06/24/2026 | 06/24/2026 |
| 5 | - Learn the role of Amazon EC2 and the factors involved in selecting an instance type.<br>- Compare Amazon S3 object storage with Amazon EBS block storage. | 06/25/2026 | 06/25/2026 |
| 6 | - Study Amazon CloudWatch metrics, logs, and alarms.<br>- Review how identity, networking, compute, storage, and monitoring services work together.<br>- Prepare the foundation for evaluating the Kotaemon RAG architecture. | 06/26/2026 | 06/26/2026 |

### Tasks Completed

* Reviewed the basic concepts of AWS and cloud computing, including how cloud resources can be provisioned and managed on demand.
* Became familiar with the AWS Management Console and learned why selecting an appropriate AWS Region matters for latency, service availability, compliance, and cost.
* Studied basic AWS account management and cost-control considerations, such as monitoring usage and avoiding unnecessary resources.
* Compared IAM Users, IAM Groups, and IAM Roles, and learned the importance of applying the principle of least privilege.
* Explored the basic building blocks of AWS networking: VPCs, subnets, route tables, and security groups.
* Learned the role of Amazon EC2 and the main factors involved in choosing an instance type, such as workload requirements and cost.
* Compared Amazon S3 object storage with Amazon EBS block storage and identified common use cases for each service.
* Studied Amazon CloudWatch metrics, logs, and alarms as the foundation for monitoring AWS resources.
* Reviewed how identity, networking, compute, storage, and monitoring services can be combined in a practical AWS architecture.

### Results Achieved

By the end of the week, I understood the basic responsibilities of several core AWS services. I could distinguish an IAM User from an IAM Group and an IAM Role, and explain the basic purposes of VPC, EC2, S3, EBS, and CloudWatch. I also recognized that choosing an AWS service should not depend only on its features. Cost, security, operational effort, and architecture complexity must also be considered.

### Lessons Learned

The most important lesson was that AWS services should be evaluated as parts of one system rather than as isolated tools. A suitable architecture requires clear requirements and balanced decisions across security, cost, scalability, and maintainability. This week gave me the initial foundation needed to evaluate architecture options and prepare for designing and implementing the Kotaemon RAG project in the following weeks.
