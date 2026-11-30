---
title: "Cost optimization"
weight: 2
chapter: false
pre: " <b> 5.10.2. </b> "
aliases:
  - /5-workshop/5.9-cost/5.9.3-cost-optimization/
---

Use one **EC2** instance and Single-AZ **RDS** for the demo. Cap posts per run, remove duplicates, and use the `Skip Author` list to reduce AI calls. Track Apify and OpenAI API costs separately.

### Clean up lab resources

Disable the lab schedule and save the evidence. Identify the lab's EC2, RDS, S3 data, and other temporary resources. Check backup needs before cleanup and preserve shared Macket resources.
