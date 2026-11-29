---
title: "AWS WAF, CloudFront & Route 53"
weight: 2
chapter: false
pre: " <b> 5.7.2. </b> "
---

**Amazon Route 53** phụ trách DNS trong kiến trúc mục tiêu.

Nếu dựng lớp CDN, cấu hình **CloudFront** trỏ tới Nginx qua HTTPS và gắn **AWS WAF** ở chế độ Count để quan sát ban đầu.

**FastAPI** kiểm tra header `X-Webhook-Token` tại endpoint nhận webhook Apify.
