---
title: "CloudWatch & CloudTrail"
weight: 2
chapter: false
pre: " <b> 5.8.2. </b> "
---

Mở **CloudWatch → Dashboards → Macket-Monitoring** để xem CPU, RAM và mức sử dụng đĩa của **Amazon EC2**, cùng CPU, bộ nhớ khả dụng, số kết nối, dung lượng trống và độ trễ đọc/ghi của **Amazon RDS**. Dashboard cũng hiển thị số lượt gọi, lỗi và thời gian chạy của **AWS Lambda**. Để xem dung lượng bucket và số đối tượng của **Amazon S3**, vào **Metrics → All metrics → S3**. [Chỉ số Amazon S3 trong CloudWatch](https://docs.aws.amazon.com/AmazonS3/latest/userguide/metrics-dimensions.html).

![Dashboard Macket-Monitoring trong Amazon CloudWatch](/images/5-Workshop/5.5-Policy/macket-cloudwatch-dashboard.png)

**Log kỹ thuật.** Vào **Logs → Log groups** và mở `/aws/lambda/<function-name>` để kiểm tra log thực thi của **AWS Lambda**. Log backend và AI Worker có trong **CloudWatch Logs** nếu đã cấu hình chuyển log từ **Amazon EC2**. [Hướng dẫn ghi log cho Lambda](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html).

Mở **AWS CloudTrail → Event history** để xem các sự kiện quản lý tài nguyên AWS.
