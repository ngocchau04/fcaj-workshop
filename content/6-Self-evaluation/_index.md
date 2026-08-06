---
title: "Self-Assessment"
date: 2026-08-05
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During the **First Cloud AI Journey – AWS Workforce Bootcamp**, I strengthened my cloud computing knowledge, studied the workflow of a RAG application, and applied what I learned to the project **“Deploying the Kotaemon RAG Chat System on AWS.”**

Through weekly worklogs, technical blog posts, events, and the group project, I gradually developed a more structured way of working. In addition to deploying the application, I learned to consider data persistence, permissions, backup, monitoring, cost control, and the quality of technical evidence.

## Knowledge and skills gained

### Technical knowledge

- Understood the standard Hybrid RAG workflow, including document chunking, embedding, combined retrieval, and citation-grounded answer generation.
- Distinguished the Kotaemon application/framework from the Gemini chat and embedding models.
- Understood how EC2, EBS, S3, IAM, CloudWatch, Security Groups, and AWS Budgets work together in a demo architecture on AWS.
- Recognized the difference between a demo-ready MVP and a production-ready system.

### Practical skills

- Used Git, Docker, PowerShell, and Ubuntu Bash to prepare and deploy the application.
- Built a Docker image, ran the container, and configured port mapping for Kotaemon.
- Used a bind mount on the root EBS volume to separate persistent data from the container lifecycle.
- Established an S3 backup workflow through an IAM Role instead of storing long-term Access Keys on EC2.
- Observed EC2 metrics with CloudWatch and used AWS Budgets to support cost control.
- Produced bilingual Hugo documentation with reproducible steps and verified it through Hugo builds.

### Working skills

- Proactively consulted documentation and reconciled multiple sources before drawing conclusions.
- Coordinated with team members, shared progress, and aligned the project's common content.
- Improved technical reporting, architecture presentation, and explanation of design decisions.
- Became more careful when handling API keys, AWS information, and screenshots before sharing them.

## Self-assessment table

| No. | Criterion | Comment | Good | Fair | Average |
|---:|---|---|:---:|:---:|:---:|
| 1 | AWS and RAG knowledge | I understand and can apply the main components, but need deeper knowledge of highly available architecture and advanced security. | ☐ | ✅ | ☐ |
| 2 | Learning ability | I can independently read documentation, experiment, and adjust when encountering new technology. | ✅ | ☐ | ☐ |
| 3 | Responsibility | I complete assigned work and pay attention to the accuracy of report content. | ✅ | ☐ | ☐ |
| 4 | Initiative | I actively investigate problems and suggest solutions, although selecting the best approach can still take time. | ✅ | ☐ | ☐ |
| 5 | Teamwork | I coordinate, share information, and support the completion of shared project content. | ✅ | ☐ | ☐ |
| 6 | Communication and presentation | My technical explanations have improved; I still need to be more concise and confident when presenting. | ✅ | ☐ | ☐ |
| 7 | Problem solving | I diagnose issues layer by layer and rely on evidence, but need more experience with complex incidents. | ☐ | ✅ | ☐ |
| 8 | Time management | I track progress through worklogs; testing and evidence collection should begin earlier. | ✅ | ☐ | ☐ |
| 9 | Overall completion | I completed a demo-ready MVP and its workshop documentation, with several items still requiring further verification. | ✅ | ☐ | ☐ |

## Areas for improvement

- Develop deeper knowledge of HTTPS, secret management, centralized logging, automated backup, and scalable architecture.
- Build a quantitative RAG evaluation process rather than relying only on a few manual questions.
- Complete persistence and restore tests with clear before-and-after evidence.
- Improve time estimation so that sufficient time remains for testing, review, and presentation preparation.
- Communicate more concisely, ask questions proactively, and report blockers earlier.

## Overall reflection

I believe I made clear progress in AWS knowledge, deployment skills, and operational thinking. The most important result was not only producing a demonstrable application, but also understanding the limitations of the current architecture and proposing a realistic improvement path. I will continue developing my security, automation, monitoring, and RAG evaluation skills to build more complete systems in the future.
