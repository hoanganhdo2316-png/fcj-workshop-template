---
title: "AWS Secrets Manager"
weight: 1
chapter: false
pre: " <b> 5.7.1. </b> "
---

Macket will manage the following credentials in **AWS Secrets Manager**:

- OpenAI API key
- Apify API key
- **Amazon RDS** database password

Create the secrets in **Secrets Manager**, then use **IAM** to grant each component read access to the secrets it needs.
