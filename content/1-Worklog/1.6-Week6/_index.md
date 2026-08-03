---
title: "Week 6 Worklog"
date: 2026-07-27
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

## Data & Analytics – Modern Data Platform Engineering

### Overview

During the sixth week of my internship, I studied how a modern data platform supports the complete data lifecycle on AWS. The topics covered ingestion, storage, processing, analysis, governance, and visualization. I focused on the relationship between Amazon S3-based data lakes, ETL/ELT pipelines, batch and streaming workloads, analytical services, and Amazon QuickSight. The objective was to understand the main architectural decisions rather than claim that an enterprise-scale platform had already been implemented.

### Tasks to Be Carried Out This Week

| Day | Task | Start Date | Completion Date |
| --- | --- | --- | --- |
| 2 | - Review the stages of a modern data journey: ingestion, storage, processing, analysis, and visualization.<br>- Identify the differences between operational data sources and analytical workloads. | 07/27/2026 | 07/27/2026 |
| 3 | - Study an Amazon S3-based data lake architecture.<br>- Review data organization, partitioning, formats, cataloging, access control, and governance considerations. | 07/28/2026 | 07/28/2026 |
| 4 | - Explore ETL and ELT pipeline patterns for batch processing.<br>- Compare batch workflows with streaming and event-driven data processing. | 07/29/2026 | 07/29/2026 |
| 5 | - Review AWS analytics services for querying, cataloging, transformation, streaming, and data warehousing.<br>- Consider scalability, data quality, security, and cost. | 07/30/2026 | 07/30/2026 |
| 6 | - Learn the role of business intelligence and self-service analytics.<br>- Study datasets, analyses, dashboards, and visualization with Amazon QuickSight. | 07/31/2026 | 07/31/2026 |

### Tasks Completed

* Reviewed the [Building a Data Lake on AWS](https://000035.awsstudygroup.com/) workshop to understand the role of Amazon S3 as the storage foundation of a data lake.
* Studied [Build a Data Lake with Your Data](https://000070.awsstudygroup.com/) to examine how source data can be organized, cataloged, transformed, and prepared for analysis.
* Explored [Data Analytics Services on AWS](https://000072.awsstudygroup.com/) and compared the responsibilities of services used for ingestion, ETL, querying, streaming, warehousing, and governance.
* Reviewed [Getting Started with Amazon QuickSight](https://000073.awsstudygroup.com/) to understand how datasets and analyses are transformed into dashboards for business users.
* Compared batch and real-time processing requirements, including latency, throughput, operational complexity, and cost.
* Considered data access control, encryption, cataloging, lineage, quality checks, and retention as important governance requirements.

### Results Achieved

By the end of the week, I could describe the main layers of a modern AWS data platform and the flow of data between them. I understood why a data lake requires more than object storage, how ETL/ELT prepares data for analysis, and when batch or streaming processing may be appropriate. I also recognized the role of business intelligence tools in making analytical results accessible to users.

### Lessons Learned

A useful data platform depends on reliable and well-governed data, not only on the number of services it includes. Storage layout, metadata, access policies, data quality, and expected query patterns should be considered early. The architecture should then select the simplest processing and visualization tools that satisfy latency, scale, security, and cost requirements.
