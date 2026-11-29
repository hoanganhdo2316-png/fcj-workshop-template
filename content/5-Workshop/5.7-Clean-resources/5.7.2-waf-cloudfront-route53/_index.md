---
title: "AWS WAF, CloudFront & Route 53"
weight: 2
chapter: false
pre: " <b> 5.7.2. </b> "
---

**Amazon Route 53** handles DNS in the target architecture.

For the optional CDN layer, point **CloudFront** at Nginx over HTTPS and attach **AWS WAF** in Count mode for initial observation.

**FastAPI** validates the `X-Webhook-Token` header at the Apify webhook endpoint.
