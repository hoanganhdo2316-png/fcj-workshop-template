---
title: "Chuẩn bị môi trường và các dịch vụ ngoài"
weight: 2
chapter: false
pre: " <b> 5.2.2. </b> "
aliases:
  - /5-workshop/5.1-workshop-overview/5.1.2-services-used/
---

### Chuẩn bị môi trường
1. Chọn **Asia Pacific (Singapore)** (`ap-southeast-1`) và tạo **VPC** theo cấu hình bên dưới.
2. Gắn **Internet Gateway** vào **VPC** và thêm default route cho các public subnet. Tạo security group riêng cho **EC2** và **RDS**. **RDS** chỉ nhận TCP 5432 từ security group **EC2**. Nếu dùng SSH, giới hạn cổng 22 theo IP quản trị.

### Cấu hình VPC thực tế của Macket

Tạo một **VPC** trải trên **3 Availability Zone (AZ)** với **6 subnet**, gồm 3 public subnet và 3 private subnet. Hiện Macket chỉ triển khai trên **1 AZ**. Các private subnet dành cho **Amazon RDS**. Các public subnet dành cho **Amazon EC2** và dùng bảng định tuyến có đường tới **Internet Gateway** và **S3 Gateway Endpoint**.

![Resource map của VPC Macket với các subnet, bảng định tuyến, Internet Gateway và S3 Gateway Endpoint](/images/5-Workshop/5.2-Prerequisite/macket-vpc-resource-map.png)

### Chuẩn bị Actor trên Apify

Chọn [Facebook Groups Scraper của Monkey D. Scraping](https://apify.com/monkey.d.scraping/facebook-groups-scraper), mã Actor `monkey.d.scraping/facebook-groups-scraper`, để thu thập bài đăng từ các nhóm Facebook công khai về MacBook mà bạn được phép sử dụng.

Trong tab **Input**, nhập URL của một nhóm mẫu và đặt giới hạn số bài thấp cho lần chạy đầu. Tại thời điểm chụp, Apify Console hiển thị giá tham chiếu **từ 0,69 USD / 1.000 bài đăng**. Kiểm tra giá áp dụng trong tài khoản trước khi chạy.

![Actor Facebook Groups Scraper của Monkey D. Scraping và giá hiển thị trên Apify Console](/images/5-Workshop/5.2-Prerequisite/macket-apify-actor.png)

## Dịch vụ AWS

| Dịch vụ | Vai trò trong Macket |
| --- | --- |
| **Amazon EC2** | Chạy backend FastAPI và Nginx. |
| **AWS Systems Manager** | Cho phép mở phiên dòng lệnh để quản trị **Amazon EC2** qua Session Manager khi đã cấu hình. |
| **AWS Lambda** | Tài nguyên gọi API Apify. Luồng cập nhật `Skip Author` được mô tả trong kiến trúc mục tiêu. |
| **Amazon RDS for PostgreSQL** | Lưu bài đăng, kết quả phân loại và danh sách `Skip Author`. |
| **Amazon S3** | Lưu ảnh của bài đăng. |
| **Amazon Route 53** | Quản lý DNS cho tên miền Macket trong kiến trúc mục tiêu. |
| **Amazon CloudFront** | Phân phối ứng dụng qua origin Nginx trên **Amazon EC2**, theo tài liệu triển khai. |
| **AWS WAF** | Đã gắn với **CloudFront** ở chế độ giám sát tại thời điểm kiểm tra trong tài liệu. |
| **Amazon VPC** | Tách subnet công khai của ứng dụng khỏi subnet riêng của cơ sở dữ liệu. |
| **Amazon Bedrock** | Phương án chạy mô hình phân loại dự kiến khi dự án có quyền truy cập mô hình phù hợp. |
| **AWS Secrets Manager** | Phương án quản lý thông tin bí mật cần xác minh trước khi đưa vào phạm vi demo. |
| **Amazon ECR** | Lưu ảnh container cho hàm thu thập **AWS Lambda**. |
| **Amazon EventBridge** | Đã tạo lịch gọi **AWS Lambda**. Lịch ở trạng thái `DISABLED` tại lần kiểm tra được ghi trong tài liệu. |
| **AWS CloudTrail** | Tài liệu ghi nhận đã xem được sự kiện quản lý AWS trong Event History. |
| **AWS IAM** | Quản lý quyền truy cập của ứng dụng và các dịch vụ đối với tài nguyên AWS. |
| **Amazon CloudWatch** | Dashboard theo dõi chỉ số **EC2** và **RDS**, gồm RAM và dung lượng đĩa EC2 qua CloudWatch Agent. |

## Dịch vụ bên ngoài

| Dịch vụ | Vai trò trong Macket |
| --- | --- |
| OpenAI API | Phân loại người bán theo system prompt và trả nhãn cho từng bài dưới dạng JSON. |
| Apify | Thu thập bài đăng từ các nhóm Facebook công khai đã cấu hình và gửi thông báo kết quả qua webhook. |
| Zalo OAuth | Phương thức đăng nhập dự kiến cho người dùng Macket. |
