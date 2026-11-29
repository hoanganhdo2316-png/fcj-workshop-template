---
title: "GitHub Actions CI/CD"
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

The frontend workflow builds, tests, and scans the image, then publishes it to **Amazon ECR** and verifies its digest. The deployment workflow takes that digest and runs **AWS Systems Manager** after production approval. The automatic publish-to-deploy chain in the source applies to the frontend.
