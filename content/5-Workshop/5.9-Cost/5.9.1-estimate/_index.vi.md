---
title: "Dự toán và ngân sách"
weight: 1
chapter: false
pre: " <b> 5.10.1. </b> "
aliases:
  - /5-workshop/5.9-cost/5.9.2-november-costs/
---

Dự toán cho cấu hình demo Macket là **29,36 USD**, theo bản dự toán đã lưu trên **AWS Pricing Calculator** ngày **28/11/2026**. Dấu **—** ở cột dự toán cho biết ảnh chụp chưa hiển thị số tiền riêng của dịch vụ đó. Tổng lấy trực tiếp từ mục **Estimated cost** trong ảnh.

Cột ngân sách giữ mức dự phòng đã lập từ số liệu **AWS Cost Explorer**. Dấu **—** ở cột này cho biết dịch vụ chưa có mức ngân sách riêng.

| Dịch vụ hoặc nhóm chi phí | Dự toán tham chiếu (USD) | Ngân sách (USD) |
| --- | ---: | ---: |
| **Amazon RDS for PostgreSQL** | — | 23,26–30,10 |
| **Amazon EC2** | 7,74 | 12,02–15,55 |
| **AWS WAF** | 2,82 | 4,03–5,21 |
| **Amazon VPC** | — | 3,67–4,75 |
| **Amazon Route 53** | 0,50 | 0,85–1,10 |
| **Amazon ECR** | — | 0,02–0,02 |
| **Amazon S3** | 0,00 | 3,00–10,00 |
| **Amazon CloudFront** | 0,09 | 5,00–20,00 |
| **AWS Secrets Manager** | 0,00 | 2,00–5,00 |
| **AWS Lambda** | 0,00 | 3,00–12,00 |
| **Amazon CloudWatch** | 0,86 | — |
| **Tổng** | **29,36** | **56,86–103,76** |

Ngân sách có thêm phần dự phòng vì chi phí ghi nhận phản ánh giai đoạn demo. Lượng truy cập còn thấp nên **Amazon EC2** chỉ chạy với cấu hình tối thiểu. Các lượt thu thập còn giới hạn nên dung lượng lưu trữ trên **Amazon S3** chưa đáng kể, và **Amazon RDS** hiện chạy Single-AZ. Khoản dự phòng dành cho lúc lưu lượng và dữ liệu tăng, hoặc khi cần triển khai Multi-AZ.

![Bản dự toán đã lưu trong AWS Pricing Calculator hiển thị tổng 29,36 USD](/images/2-Proposal/macket-aws-pricing-calculator-nov-2026.png)

*Bản dự toán đã lưu trên **AWS Pricing Calculator**.*
