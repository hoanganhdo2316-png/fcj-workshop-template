---
title: "AWS Secrets Manager"
weight: 1
chapter: false
pre: " <b> 5.7.1. </b> "
---

Macket sẽ quản lý các thông tin xác thực sau trong **AWS Secrets Manager**:

- OpenAI API key
- Apify API key
- Mật khẩu cơ sở dữ liệu **Amazon RDS**

Tạo các secret trong **Secrets Manager**, rồi cấp quyền đọc qua **IAM** cho thành phần cần sử dụng từng secret.
