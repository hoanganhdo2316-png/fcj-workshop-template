---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9 </b> "
aliases:
  - /vi/1-worklog/1.12-week12/
---

**Thời gian:** 09/11/2026 – 15/11/2026

## Kiểm thử tích hợp, hạ tầng và tài liệu

### Nội dung thực hiện trong tuần

| STT | Nội dung thực hiện | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| ---: | --- | --- | --- | --- |
| 1 | Kiểm thử tích hợp giữa Apify, mô-đun nhập dữ liệu, **Amazon RDS** for PostgreSQL, AI Worker và ứng dụng web. Qua nhật ký xử lý, phát hiện bài đăng mới vẫn ở trạng thái chờ vì AI Worker chưa được kích hoạt tự động sau khi nhập dữ liệu. | 09/11/2026 | 09/11/2026 | [**AWS Lambda**](https://docs.aws.amazon.com/lambda/) |
| 2 | Rà soát tài nguyên AWS đã triển khai và kiểm tra kết nối giữa **EC2**, **Amazon RDS** for PostgreSQL và **S3**. Kiểm tra security group và quyền truy cập tài nguyên. | 10/11/2026 | 10/11/2026 | [**Amazon VPC**](https://docs.aws.amazon.com/vpc/) |
| 3 | Cấu hình gateway endpoint cho **Amazon S3** trong **Amazon VPC** để cải thiện kết nối giữa **EC2** và **S3**. Rà soát các bảng định tuyến liên quan và kiểm tra đường đi của yêu cầu **S3**. | 11/11/2026 | 11/11/2026 | [Gateway Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html) |
| 4 | Rà soát nhật ký ứng dụng, kết quả nhập dữ liệu và vấn đề tích hợp AI Worker còn mở. Đánh giá chi phí hạ tầng và xác định hướng tăng độ tin cậy và tự động hóa. | 12/11/2026 | 12/11/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 5 | Cập nhật sơ đồ kiến trúc đám mây theo tài nguyên đã triển khai, cấu hình subnet và kết nối giữa các dịch vụ. | 13/11/2026 | 13/11/2026 | — |
| 6 | Tổng kết kết quả triển khai, ghi lại các giới hạn kỹ thuật và hướng cải thiện, đồng thời chuẩn bị báo cáo thực tập cuối kỳ. | 14/11/2026 | 15/11/2026 | — |

### Kết quả đạt được trong tuần

Phát hiện bài mới còn ở trạng thái chờ sau khi nhập dữ liệu. Cấu hình gateway endpoint cho **S3** và cập nhật tài liệu kiến trúc.
