---
title: "Week 8 Worklog"
date: 2026-08-10
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

## Serverless – Document Management System Series

### Overview

During week 8, I continued the serverless learning path with the Document Management System series. The goal was to understand how a document-oriented application can separate file storage, metadata, authentication, search, and observability into different AWS services. This topic is useful because it shows a more complete serverless pattern than a simple CRUD demo.

The architecture I reviewed centers on the flow from the frontend to Amazon API Gateway, then AWS Lambda, Amazon DynamoDB, and Amazon S3. I also studied how Amazon CloudFront can distribute static content, how Amazon Cognito or AWS Amplify can support authentication, and how Amazon CloudWatch and AWS X-Ray help troubleshoot requests across multiple managed services. I kept the focus on architecture understanding and basic practice rather than claiming a production deployment.

### Tasks to Be Carried Out This Week

| Day | Task | Start Date | Completion Date |
| --- | --- | --- | --- |
| 2 | - Review the document management system architecture.<br>- Separate document content, metadata, and access control concerns. | 08/10/2026 | 08/10/2026 |
| 3 | - Study CRUD operations with AWS Lambda and Amazon DynamoDB.<br>- Review how DynamoDB stores document metadata and status information. | 08/11/2026 | 08/11/2026 |
| 4 | - Explore Amazon S3 as the storage layer for document files.<br>- Review the concept of pre-signed URLs for controlled file access. | 08/12/2026 | 08/12/2026 |
| 5 | - Study frontend integration with Amazon API Gateway and basic authentication with Amazon Cognito or AWS Amplify.<br>- Review Amazon CloudFront for content delivery. | 08/13/2026 | 08/13/2026 |
| 6 | - Review deployment with AWS SAM, search functionality, and basic DevOps ideas for the system.<br>- Study Amazon CloudWatch and AWS X-Ray for tracing and troubleshooting. | 08/14/2026 | 08/14/2026 |

### Tasks Completed

* Reviewed the serverless document management flow from frontend to Amazon API Gateway, AWS Lambda, Amazon DynamoDB, Amazon S3, and Amazon CloudFront.
* Studied the difference between document content and document metadata, and why each one should be stored in a different service.
* Explored how Amazon S3 fits as the file storage layer for documents, while DynamoDB is better suited for metadata, status, and lookup data.
* Looked at the concept of pre-signed URLs as a way to control access to private files without exposing buckets publicly.
* Reviewed how Amazon Cognito or AWS Amplify can support authentication for a document application.
* Considered how search functionality can be added at a basic level without making the architecture overly complex.
* Studied deployment with AWS SAM and the value of keeping infrastructure definitions repeatable.
* Reviewed how Amazon CloudWatch and AWS X-Ray support logging, metric collection, and distributed tracing across the request path.

### Results Achieved

By the end of the week, I had a better understanding of how a document management system can be designed in a serverless style. I could distinguish the role of file storage, metadata storage, authentication, and tracing, and I understood why a clean separation of responsibilities makes the application easier to maintain. This week also reinforced the idea that serverless design still needs careful attention to permissions, observability, and data access control.

### Lessons Learned

The main lesson was that a document-centric application should store each type of data in the service that matches its access pattern. S3 is suitable for files, DynamoDB is suitable for metadata, and API Gateway plus Lambda can handle request processing without exposing unnecessary infrastructure details. I also learned that troubleshooting becomes much easier when CloudWatch logs and X-Ray traces are part of the design from the beginning.
