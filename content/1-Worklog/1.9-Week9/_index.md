---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9 </b> "
aliases:
  - /1-worklog/1.12-week12/
---

**Period:** 09/11/2026 – 15/11/2026

## Integration testing, infrastructure, and documentation

### Tasks carried out this week

| No. | Task | Start Date | Completion Date | Reference |
| ---: | --- | --- | --- | --- |
| 1 | Perform integration testing across Apify, the ingestion module, **RDS** PostgreSQL, the AI Worker, and the web application. Review processing logs and identify a workflow issue where newly collected posts remain pending because the AI Worker is not automatically triggered after ingestion. | 09/11/2026 | 09/11/2026 | [**AWS Lambda**](https://docs.aws.amazon.com/lambda/) |
| 2 | Review the deployed AWS resources and verify connectivity between **EC2**, **RDS** PostgreSQL, and **S3**. Review Security Groups and resource access permissions. | 10/11/2026 | 10/11/2026 | [**Amazon VPC**](https://docs.aws.amazon.com/vpc/) |
| 3 | Configure an **S3** Gateway **VPC** Endpoint to improve connectivity between **EC2** and **S3**. Review the associated route tables and investigate the network path used by **S3** requests. | 11/11/2026 | 11/11/2026 | [Gateway Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html) |
| 4 | Review application logs, data ingestion results, and outstanding AI Worker integration issues. Evaluate infrastructure costs and identify potential improvements to system reliability and automation. | 12/11/2026 | 12/11/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 5 | Update the cloud architecture diagram to accurately reflect the deployed resources, subnet configuration, and service connections. | 13/11/2026 | 13/11/2026 | — |
| 6 | Summarize the project implementation results, document technical limitations and future improvements, and prepare the final internship report. | 14/11/2026 | 15/11/2026 | — |

### Achievements this week

Found that new posts remained pending after ingestion. Configured an **S3** gateway endpoint and updated the architecture documentation.
