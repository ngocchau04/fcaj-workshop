---
title: "Week 5 Worklog"
date: 2026-07-20
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

## Container Services – Container Orchestration Mastery

### Overview

During the fifth week of my internship, I studied the AWS container services ecosystem and the considerations involved in running containerized applications at different levels of complexity. I reviewed container fundamentals, lightweight deployment with Amazon Lightsail, orchestration with Amazon ECS and Amazon EKS, serverless execution through AWS Fargate, and CI/CD integration. I also considered security, monitoring, traffic management, and operational complexity when selecting a container platform.

### Tasks to Be Carried Out This Week

| Day | Task | Start Date | Completion Date |
| --- | --- | --- | --- |
| 2 | - Review Docker images, containers, registries, and image optimization.<br>- Explore lightweight container deployment with Amazon Lightsail Containers. | 07/20/2026 | 07/20/2026 |
| 3 | - Study Amazon ECS concepts such as clusters, task definitions, services, and scaling.<br>- Review how AWS Fargate runs containers without directly managing servers. | 07/21/2026 | 07/21/2026 |
| 4 | - Learn Amazon EKS fundamentals, Kubernetes workloads, cluster networking, and add-ons.<br>- Compare the operational responsibilities of ECS, EKS, and Fargate. | 07/22/2026 | 07/22/2026 |
| 5 | - Study container delivery workflows with AWS CodePipeline.<br>- Review image management, security scanning, deployment controls, and rollback considerations. | 07/23/2026 | 07/23/2026 |
| 6 | - Explore CI/CD for EKS with CodePipeline and GitHub.<br>- Review service mesh, observability, runtime security, and monitoring requirements for container workloads. | 07/24/2026 | 07/24/2026 |

### Tasks Completed

* Reviewed the container lifecycle and the role of images, registries, configuration, resource limits, and health checks.
* Studied [Amazon Lightsail Containers](https://000046.awsstudygroup.com/vi/) as a simpler option for deploying containerized workloads with limited orchestration requirements.
* Reviewed the process of moving from a monolith to microservices using [Docker and AWS Fargate](https://000067.awsstudygroup.com/vi/), including the separation of services and serverless container execution.
* Explored [Amazon EKS fundamentals](https://000126.awsstudygroup.com/vi/) to understand Kubernetes-based deployment, networking, scaling, and cluster responsibilities.
* Studied a general [CI/CD workflow with AWS CodePipeline](https://000152.awsstudygroup.com/vi/) and how automated build and deployment stages support consistent releases.
* Reviewed [CI/CD on Amazon EKS with CodePipeline and GitHub](https://000062.awsstudygroup.com/vi/) to understand source integration and automated delivery to Kubernetes.
* Considered image scanning, least-privilege access, secrets handling, logs, metrics, and traffic visibility as important container security and operations requirements.

### Results Achieved

By the end of the week, I could explain the basic roles of Docker, Amazon ECS, Amazon EKS, AWS Fargate, and Amazon Lightsail Containers. I understood that each option provides a different balance between control and operational effort. I also gained a clearer view of how CI/CD, monitoring, image security, scaling, and networking contribute to a reliable container platform.

### Lessons Learned

Containerization improves application portability, but orchestration introduces additional decisions around networking, security, observability, deployment, and capacity. The most feature-rich platform is not always the most suitable choice. A container service should be selected according to workload requirements, team experience, expected scale, and the amount of operational responsibility the team can manage.
