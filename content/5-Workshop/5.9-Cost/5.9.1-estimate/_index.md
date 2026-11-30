---
title: "Cost estimate and budget"
weight: 1
chapter: false
pre: " <b> 5.10.1. </b> "
aliases:
  - /5-workshop/5.9-cost/5.9.2-november-costs/
---

The estimate for the Macket demo is **USD 29.36**, based on the saved **AWS Pricing Calculator** estimate captured on **28 November 2026**. A dash (**—**) in the estimate column indicates that the screenshot does not show a separate amount for that service. The total comes from the screenshot’s **Estimated cost** summary.

The budget column retains the allowances previously planned from **AWS Cost Explorer** figures. A dash (**—**) indicates that no separate budget was set for the service.

| Service or cost group | Reference estimate (USD) | Budget (USD) |
| --- | ---: | ---: |
| **Amazon RDS for PostgreSQL** | — | 23.26–30.10 |
| **Amazon EC2** | 7.74 | 12.02–15.55 |
| **AWS WAF** | 2.82 | 4.03–5.21 |
| **Amazon VPC** | — | 3.67–4.75 |
| **Amazon Route 53** | 0.50 | 0.85–1.10 |
| **Amazon ECR** | — | 0.02–0.02 |
| **Amazon S3** | 0.00 | 3.00–10.00 |
| **Amazon CloudFront** | 0.09 | 5.00–20.00 |
| **AWS Secrets Manager** | 0.00 | 2.00–5.00 |
| **AWS Lambda** | 0.00 | 3.00–12.00 |
| **Amazon CloudWatch** | 0.86 | — |
| **Total** | **29.36** | **56.86–103.76** |

The budget includes a contingency because the recorded costs reflect demo usage. Low traffic allows **Amazon EC2** to run on a minimal configuration. Limited collection runs keep **Amazon S3** storage usage low, and **Amazon RDS** currently runs in Single-AZ mode. The contingency covers growth in traffic and data or a future Multi-AZ deployment.

![Saved AWS Pricing Calculator estimate showing a total of USD 29.36](/images/2-Proposal/macket-aws-pricing-calculator-nov-2026.png)

*Saved estimate in **AWS Pricing Calculator**.*
