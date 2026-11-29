---
title: "Worklog Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7 </b> "
---

**Thời gian:** 26/10/2026 – 01/11/2026

## Hạ tầng Macket và thử nghiệm Apify

### Nội dung thực hiện trong tuần

| STT | Nội dung thực hiện | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| ---: | --- | --- | --- | --- |
| 1 | Thiết kế kiến trúc trên AWS, chọn **EC2**, **RDS**, **S3** và **Lambda**, sau đó rà soát phương án hạ tầng và ước tính chi phí vận hành. | 26/10/2026 | 26/10/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 2 | Cấu hình **Amazon VPC**, subnet, bảng định tuyến và security group. Khởi tạo máy chủ **EC2** chạy Ubuntu và thiết lập truy cập từ xa qua SSH. | 27/10/2026 | 27/10/2026 | [**Amazon VPC**](https://docs.aws.amazon.com/vpc/) |
| 3 | Triển khai **Amazon RDS** for PostgreSQL, cấu hình quyền truy cập cơ sở dữ liệu và thiết lập kết nối mã hóa giữa **EC2** và **RDS**. | 28/10/2026 | 28/10/2026 | [**Amazon RDS**](https://docs.aws.amazon.com/rds/) |
| 4 | Khởi tạo backend FastAPI, cấu hình SQLAlchemy và trình điều khiển PostgreSQL, đồng thời xây dựng endpoint kiểm tra trạng thái. Phân tích và khắc phục lỗi tích hợp cơ sở dữ liệu và thử nghiệm embedding. | 29/10/2026 | 29/10/2026 | [FastAPI Documentation](https://fastapi.tiangolo.com/) |
| 5 | Cấu hình **Amazon S3** để lưu trữ tệp đa phương tiện. Thiết lập Nginx làm reverse proxy và chạy backend dưới dạng dịch vụ systemd. | 30/10/2026 | 30/10/2026 | [**Amazon S3**](https://docs.aws.amazon.com/s3/) |
| 6 | Trỏ tên miền `macket.io.vn` về máy chủ và bật HTTPS bằng Certbot. | 30/10/2026 | 30/10/2026 | [Certbot](https://certbot.eff.org/) |
| 7 | Nghiên cứu các thư viện mã nguồn mở để thu thập bài đăng Facebook. Thử nghiệm crawler ban đầu, gặp lỗi phụ thuộc và phân tích JSON, rồi đánh giá các phương án thay thế. | 31/10/2026 | 31/10/2026 | [GitHub](https://github.com/) |
| 8 | Đánh giá các Apify Actor dành cho nhóm Facebook. Thử nghiệm Actor ban đầu và ghi nhận hạn chế về chi phí cùng tỷ lệ cao bài đăng từ người bán thương mại. | 01/11/2026 | 01/11/2026 | [Apify Store](https://apify.com/store) |

### Kết quả đạt được trong tuần

Thiết lập hạ tầng, kết nối backend với PostgreSQL và truy cập được giao diện cơ bản qua `macket.io.vn`. Các thử nghiệm đầu tiên giúp xác định hạn chế của phương án thu thập.
