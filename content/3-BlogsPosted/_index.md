---
title: "Blogs Posted"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---



### [Blog 1 - EC2 Seems Simple, but It Is Not](3.1-Blog1/)
This blog shares practical lessons from Amazon EC2 labs, including the difference between Stop and Terminate, EC2 Free Tier hour usage, cost awareness, and automatic instance shutdown with Amazon EventBridge and AWS Lambda.

### [Blog 2 - Handling HTTP 429 from the Gemini API on AWS](3.2-Blog2/)
This blog explains why the Gemini API returned HTTP 429 under higher EC2 load and how the team used exponential backoff, jitter, batching, chunking, an Amazon Bedrock fallback, and Amazon CloudWatch monitoring.

### [Blog 3 - Do not hardcode a Gemini API key in an ECS Task Definition](3.3-Blog3/)
This blog explains the risk of storing an API key directly in an ECS Task Definition and shows how a Task Execution Role can reference a SecureString from AWS Systems Manager Parameter Store with least-privilege access.
