---
title: "Cost estimate and actual costs"
weight: 1
chapter: false
pre: " <b> 5.9.1. </b> "
aliases:
  - /5-workshop/5.9-cost/5.9.2-november-costs/
---

The monthly estimate uses Singapore On-Demand pricing for a reference configuration with one **EC2** instance and one Single-AZ **RDS** instance. The actual figures come from the filtered **AWS Cost Explorer** table for **1–30 November 2026**, captured on **28 November 2026**.

| Service or cost group | Estimated (USD/month) | Recorded actual (USD) |
| --- | ---: | ---: |
| **Amazon RDS for PostgreSQL** | 20–27 | 13.68 |
| **Amazon EC2** and **Amazon EBS** | 13–23 | 7.07 (5.69 EC2-Instances + 1.38 EC2-Other) |
| **AWS WAF** | 6–10 | 2.37 |
| **Amazon Route 53** | 0.50–1 | 0.50 |
| **Amazon ECR** | 0.50–2 | 0.01 |
| **Amazon S3** | 1–3 | 0.00 |
| **Amazon CloudFront** | 0–3 | 0.00 |
| **AWS Secrets Manager** | 1–3 | 0.00 |
| **Amazon VPC** | — | 2.16 |
| **AWS Lambda** and **Amazon EventBridge** | 0–1 | 0.00 for **Lambda**, **EventBridge** — |
| **Amazon CloudWatch** | 1–4 | — |
| **AWS CloudTrail** | 0–2 | — |
| Public IPv4 | 3.65 | — |
| **S3 Gateway Endpoint** | 0 | — |
| **Total** | **46.65–82.65** | **25.80** |

A dash (**—**) means the estimate or the report screenshot does not show a separate amount for that item. The actual **EC2** figure combines the `EC2-Instances` and `EC2-Other` categories. The screenshot does not itemize **EBS** or public IPv4, so **VPC** remains on its own row. The actual total comes from the **Total costs** row in the Cost Explorer table.

The estimate excludes **Amazon Bedrock**, the OpenAI API, the external collection service, taxes, and domain registration. Actual costs depend on resource configuration and usage.

![AWS cost table and November 2026 date range](/images/2-Proposal/macket-cost-explorer-nov-2026.png)

### Why were the recorded costs lower than estimated?

- **Minimal demo setup.** Macket used one small **EC2** instance for the demo. The two **EC2** cost categories totaled **USD 7.07** at the time of capture, below the **USD 13–23 per month** estimate for **EC2** and **EBS**.
- **Low data volume and traffic.** The demo received few real listings, images, and user requests, keeping storage, content delivery, and per-run processing needs low.
- **Limited collection runs.** The Workshop records **EventBridge Scheduler** as disabled at the documented check. Trial runs capped the number of posts, so collection and processing load was lower than it would be with regular runs.
