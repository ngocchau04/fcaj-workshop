---
title: "Week 7 Worklog"
date: 2026-08-03
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

## Serverless – Book Store Series

### Overview

During week 7, I started studying the serverless Book Store series to understand how a simple application can be split into frontend, API, compute, authentication, and data layers. The main goal was to see how AWS services work together in a serverless architecture rather than to claim that a complete production system had been deployed.

This week focused on the request flow from the user interface to AWS Lambda and Amazon DynamoDB, with Amazon API Gateway acting as the entry point. I also reviewed how Amazon S3 can store static assets, how Amazon Cognito supports sign-in, and how Amazon CloudWatch helps observe logs and errors. The topic gave me a practical view of pay-per-use design, stateless functions, and automatic scaling.

### Tasks to Be Carried Out This Week

| Day | Task | Start Date | Completion Date |
| --- | --- | --- | --- |
| 2 | - Review the serverless architecture of the Book Store example.<br>- Trace the flow from frontend to API Gateway and AWS Lambda. | 08/03/2026 | 08/03/2026 |
| 3 | - Explore how AWS Lambda handles business logic in a stateless way.<br>- Study IAM execution roles and basic function permissions. | 08/04/2026 | 08/04/2026 |
| 4 | - Review how Amazon DynamoDB stores application data for CRUD-style operations.<br>- Study data modeling at a basic level for books, users, or orders. | 08/05/2026 | 08/05/2026 |
| 5 | - Examine the role of Amazon S3 for static frontend assets.<br>- Review how Amazon Cognito supports user authentication. | 08/06/2026 | 08/06/2026 |
| 6 | - Study deployment with AWS SAM and basic CI/CD ideas for serverless applications.<br>- Review CloudWatch metrics, logs, and Lambda errors. | 08/07/2026 | 08/07/2026 |

### Tasks Completed

* Reviewed the overall Book Store serverless flow: frontend, Amazon API Gateway, AWS Lambda, Amazon DynamoDB, Amazon S3, Amazon Cognito, and Amazon CloudWatch.
* Studied how serverless applications reduce server management work while still relying on underlying AWS resources.
* Explored the idea of stateless Lambda functions and why each request should carry the information needed for processing.
* Became familiar with IAM execution roles and the need to limit permissions for serverless functions.
* Reviewed how Amazon S3 can store static files such as HTML, CSS, JavaScript, or images for the frontend.
* Looked at how Amazon Cognito can support sign-up and sign-in flows for a sample application.
* Studied deployment concepts with AWS SAM and the role of templates in repeatable infrastructure setup.
* Reviewed Amazon CloudWatch as the main place to inspect logs, errors, and invocation behavior for Lambda functions.

### Results Achieved

By the end of the week, I had a clearer understanding of how a simple serverless application is assembled from several managed AWS services. I could explain the request path from the frontend to the API layer, the role of Lambda in application logic, and the purpose of DynamoDB, S3, Cognito, and CloudWatch in the overall design. I also understood that serverless design is not only about convenience, but also about reducing operational burden and scaling automatically with demand.

### Lessons Learned

The main lesson was that serverless architecture works best when each part has a clear responsibility. Lambda functions should stay focused and stateless, data storage should be modeled for the access pattern, and authentication should be separated from business logic. This week helped me see how a serverless pattern can be a good fit for small to medium applications and why observability and permissions still matter even when the infrastructure is managed by AWS.
