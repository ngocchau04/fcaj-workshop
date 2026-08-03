---
title: "Week 2 Worklog"
date: 2026-06-29
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

## Migrate to AWS – Seamless Cloud Migration Strategies

### Overview

During the second week of my internship, I explored how traditional data center workloads can be migrated to AWS. I focused on the stages of a migration—from assessment and planning to execution, validation, and optimization—and reviewed how different workload types require different approaches. The objective was to understand practical migration decisions while considering downtime, connectivity, risk, and rollback options.

### Tasks to Be Carried Out This Week

| Day | Task | Start Date | Completion Date |
| --- | --- | --- | --- |
| 2 | - Learn the purpose and common phases of cloud migration.<br>- Identify workload requirements, dependencies, risks, and expected outcomes before migration. | 06/29/2026 | 06/29/2026 |
| 3 | - Compare server and application migration approaches.<br>- Study how AWS VM Import/Export supports the migration of virtual machine images to AWS. | 06/30/2026 | 06/30/2026 |
| 4 | - Explore database migration with AWS Database Migration Service (AWS DMS).<br>- Learn the role of AWS Schema Conversion Tool (AWS SCT) when source and target database engines use different schemas. | 07/01/2026 | 07/01/2026 |
| 5 | - Review network connectivity requirements during migration.<br>- Consider data synchronization, cutover planning, and methods for minimizing service downtime. | 07/02/2026 | 07/02/2026 |
| 6 | - Study post-migration validation and optimization.<br>- Review risk mitigation, rollback planning, and checks required before completing a migration. | 07/03/2026 | 07/03/2026 |

### Tasks Completed

* Reviewed how workload assessment supports migration scope, service selection, scheduling, and risk identification.
* Compared migration approaches for servers, applications, and databases instead of treating every workload in the same way.
* Studied the [AWS VM Import/Export workshop](https://000014.awsstudygroup.com/) to understand the workflow for importing virtual server images into AWS.
* Reviewed the [AWS DMS and AWS SCT workshop](https://000043.awsstudygroup.com/) to understand database data migration and schema conversion.
* Examined the importance of maintaining network connectivity and data consistency during migration phases.
* Considered validation, optimization, rollback, and operational readiness as necessary post-migration activities.

### Results Achieved

By the end of the week, I understood that cloud migration is a controlled process rather than a single data-transfer task. I could explain the general roles of AWS VM Import/Export, AWS DMS, and AWS SCT, as well as why migration plans must account for dependencies, downtime, connectivity, validation, and rollback. I also gained a clearer view of how the selected migration approach depends on workload characteristics and business constraints.

### Lessons Learned

The main lesson was that a successful migration begins with careful assessment and a realistic cutover plan. Moving a workload to AWS does not automatically make it cloud-native or optimized. Each migration requires appropriate tools, measurable validation criteria, and a recovery path if the expected result is not achieved.
