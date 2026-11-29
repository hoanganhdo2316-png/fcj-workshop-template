---
title: "AWS Secrets Manager"
weight: 1
chapter: false
pre: " <b> 5.7.1. </b> "
---

The architecture uses **AWS Secrets Manager** for API keys, the webhook token, and database credentials. The workshop keeps backend environment variables in a separate configuration. Verify the **Secrets Manager** integration before including it in the demo and scope secret access to each component’s **IAM** role.
