---
title: "Dự toán và chi phí thực tế"
weight: 1
chapter: false
pre: " <b> 5.9.1. </b> "
aliases:
  - /5-workshop/5.9-cost/5.9.2-november-costs/
---

Dự toán theo tháng dùng giá On-Demand tại Singapore cho cấu hình tham chiếu với một instance **EC2** và một instance **RDS** Single-AZ. Cột thực tế lấy từ bảng **AWS Cost Explorer** có bộ lọc cho kỳ **01–30/11/2026**, tại thời điểm chụp ngày **28/11/2026**.

| Dịch vụ hoặc nhóm chi phí | Dự toán (USD/tháng) | Thực tế ghi nhận (USD) |
| --- | ---: | ---: |
| **Amazon RDS for PostgreSQL** | 20–27 | 13,68 |
| **Amazon EC2** và **Amazon EBS** | 13–23 | 7,07 (5,69 EC2-Instances + 1,38 EC2-Other) |
| **AWS WAF** | 6–10 | 2,37 |
| **Amazon Route 53** | 0,50–1 | 0,50 |
| **Amazon ECR** | 0,50–2 | 0,01 |
| **Amazon S3** | 1–3 | 0,00 |
| **Amazon CloudFront** | 0–3 | 0,00 |
| **AWS Secrets Manager** | 1–3 | 0,00 |
| **Amazon VPC** | — | 2,16 |
| **AWS Lambda** và **Amazon EventBridge** | 0–1 | 0,00 cho **Lambda**, **EventBridge** — |
| **Amazon CloudWatch** | 1–4 | — |
| **AWS CloudTrail** | 0–2 | — |
| Public IPv4 | 3,65 | — |
| **S3 Gateway Endpoint** | 0 | — |
| **Tổng** | **46,65–82,65** | **25,80** |

Dấu **—** nghĩa là bảng dự toán hoặc ảnh báo cáo không cung cấp số riêng cho khoản đó. Dòng **EC2** thực tế cộng hai nhóm AWS hiển thị là `EC2-Instances` và `EC2-Other`. Ảnh không tách riêng **EBS** hay Public IPv4, nên chi phí **VPC** được giữ ở dòng riêng. Tổng thực tế lấy từ dòng **Total costs** của bảng Cost Explorer.

Dự toán chưa bao gồm **Amazon Bedrock**, OpenAI API, dịch vụ crawling bên ngoài, thuế và đăng ký tên miền. Chi phí thực tế phụ thuộc vào cấu hình tài nguyên và mức sử dụng.

![Bảng chi phí AWS và kỳ báo cáo tháng 11/2026](/images/2-Proposal/macket-cost-explorer-nov-2026.png)

### Vì sao chi phí ghi nhận thấp hơn dự toán?

- **Cấu hình demo tối thiểu.** Macket dùng một instance **EC2** cấu hình nhỏ cho giai đoạn demo. Hai nhóm chi phí liên quan đến **EC2** cộng lại là **7,07 USD** tại thời điểm chụp, thấp hơn khoảng dự toán **13–23 USD/tháng** cho **EC2** và **EBS**.
- **Ít dữ liệu thực và lưu lượng truy cập.** Lượng bài đăng, ảnh và yêu cầu từ người dùng trong giai đoạn demo còn thấp, nên nhu cầu lưu trữ, phân phối nội dung và xử lý theo lượt cũng thấp.
- **Thu thập có giới hạn.** Workshop ghi nhận **EventBridge Scheduler** đang tắt tại lần kiểm tra. Các lượt thử có giới hạn số bài, nên tải từ thu thập và xử lý thấp hơn khi hệ thống chạy định kỳ.
