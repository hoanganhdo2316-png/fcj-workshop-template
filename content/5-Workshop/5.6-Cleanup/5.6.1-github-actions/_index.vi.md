---
title: "GitHub Actions CI/CD"
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

Workflow frontend build image, chạy kiểm thử và quét bảo mật, sau đó đẩy image đã kiểm tra lên **Amazon ECR** và xác minh digest. Workflow triển khai nhận digest đó và đi qua bước phê duyệt production trước khi gọi **AWS Systems Manager**. Luồng nối tự động từ publish sang deploy trong mã nguồn dành cho frontend.
