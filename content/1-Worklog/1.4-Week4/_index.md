---
title: "Week 4 Worklog"
date: 2026-07-13
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

## Modernize the Application – Cloud-Native Application Transformation

### Overview

During the fourth week of my internship, I studied how traditional monolithic applications can be transformed into scalable cloud-native systems. The topics covered service decomposition, serverless computing, API design, asynchronous communication, deployment automation, and modern application security. I used the provided workshops to understand the role of each pattern and AWS service without assuming that a complete production system had already been implemented.

### Tasks to Be Carried Out This Week

| Day | Task | Start Date | Completion Date |
| --- | --- | --- | --- |
| 2 | - Review the limitations of monolithic applications.<br>- Study service decomposition, bounded contexts, and the gradual transition to microservices. | 07/13/2026 | 07/13/2026 |
| 3 | - Explore data and workflow restructuring.<br>- Learn asynchronous messaging, event-driven communication, and workflow orchestration with AWS Step Functions. | 07/14/2026 | 07/14/2026 |
| 4 | - Study serverless interactions among AWS Lambda, Amazon S3, and Amazon DynamoDB.<br>- Review API Gateway, AWS AppSync, and deployment with AWS SAM. | 07/15/2026 | 07/15/2026 |
| 5 | - Learn how a Single Page Application communicates with backend APIs.<br>- Review authentication with Amazon Cognito and SSL configuration for serverless applications. | 07/16/2026 | 07/16/2026 |
| 6 | - Study CI/CD, automated releases, order processing with Amazon SQS and Amazon SNS, and application monitoring.<br>- Review opportunities for integrating AWS AI services. | 07/17/2026 | 07/17/2026 |

### Tasks Completed

* **Application decomposition:** Reviewed [monolith application migration](https://000050.awsstudygroup.com/), [microservice creation](https://000052.awsstudygroup.com/), and [data and workflow restructuring](https://000053.awsstudygroup.com/) to understand how application responsibilities can be separated gradually.
* **Messaging and orchestration:** Studied [microservices messaging and eventing](https://000054.awsstudygroup.com/), [AWS Step Functions](https://000047.awsstudygroup.com/), and order processing with [Amazon SQS and Amazon SNS](https://000083.awsstudygroup.com/).
* **Serverless and APIs:** Explored AWS Lambda interactions with [Amazon S3 and DynamoDB](https://000078.awsstudygroup.com/), frontend access through [Amazon API Gateway](https://000079.awsstudygroup.com/), deployment with [AWS SAM](https://000080.awsstudygroup.com/), and GraphQL APIs with [AWS AppSync](https://000086.awsstudygroup.com/).
* **Frontend and security:** Reviewed how to [create and authenticate a Single Page Application](https://000055.awsstudygroup.com/), use [Amazon Cognito](https://000081.awsstudygroup.com/), and [configure SSL for a serverless application](https://000082.awsstudygroup.com/).
* **Delivery and operations:** Studied [automated application releases](https://000051.awsstudygroup.com/), serverless CI/CD with [AWS CodePipeline](https://000084.awsstudygroup.com/), and monitoring through [Amazon CloudWatch and AWS X-Ray](https://000085.awsstudygroup.com/).
* **Extension opportunities:** Reviewed examples of [AWS AI services](https://000056.awsstudygroup.com/) to understand how managed AI capabilities may be integrated when supported by application requirements.

### Results Achieved

By the end of the week, I understood the main differences between a monolithic application, microservices, and serverless components. I could describe how APIs expose application capabilities, how queues and events reduce direct dependencies, and how Step Functions coordinates multi-step workflows. I also recognized the roles of Cognito, SAM, CodePipeline, CloudWatch, and X-Ray across security, deployment, and operations.

### Lessons Learned

Application modernization should be driven by clear technical and business needs rather than by replacing every component at once. Decomposition introduces benefits such as independent scaling and deployment, but it also increases distributed-system complexity. A gradual approach with clear service boundaries, observable workflows, secure APIs, and automated delivery is more practical than an immediate full rewrite.
