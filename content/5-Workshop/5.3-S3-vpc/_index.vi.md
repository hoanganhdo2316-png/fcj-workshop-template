---
title: "Dựng EC2, RDS và ứng dụng"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
aliases:
  - /5-workshop/5.3-s3-vpc/5.3.1-launch-ec2/
  - /5-workshop/5.3-s3-vpc/5.3.2-create-rds/
  - /5-workshop/5.3-s3-vpc/5.3.3-deploy-web/
---

### Bước 1. Tạo EC2
Trong **EC2 → Launch instances**, chọn Ubuntu Server 24.04 LTS x86-64 ở Singapore. Gắn public subnet, security group ứng dụng và IAM role của máy chủ. Khi status checks đạt, kết nối để cài Git, Python, PostgreSQL client và Nginx.

![Màn hình cấu hình khởi tạo EC2 với Ubuntu Server 24.04 LTS x86-64 và loại instance t3.micro](/images/5-Workshop/5.3-S3-vpc/macket-ec2-launch.png)

*Cấu hình mẫu trước khi khởi tạo: Ubuntu Server 24.04 LTS x86-64, `t3.micro` và 8 GiB lưu trữ.*

> **Lưu ý khi triển khai production.** Nếu phục vụ nhiều người dùng thực tế, nên chọn loại instance **EC2** có nhiều RAM hơn. Theo số liệu **Amazon CloudWatch** của Macket, `t3.micro` thường còn rất ít RAM khả dụng và dễ chạm giới hạn bộ nhớ.

### Bước 2. Tạo RDS PostgreSQL
Macket chọn PostgreSQL vì có thể lưu dữ liệu có cấu trúc như bài đăng và tài khoản trong các bảng, đồng thời lưu và truy vấn dữ liệu có cấu trúc linh hoạt như danh sách ảnh Apify và kết quả trích xuất của AI bằng `jsonb`. Backend hiện dùng `psycopg` và các truy vấn `jsonb` của PostgreSQL, nên đổi engine sẽ cần điều chỉnh mã nhập và truy vấn dữ liệu. [Tài liệu PostgreSQL về `jsonb`](https://www.postgresql.org/docs/current/datatype-json.html).

![Màn hình Create database của Amazon RDS với PostgreSQL được chọn](/images/5-Workshop/5.3-S3-vpc/macket-rds-postgresql-create.png)

*Ảnh minh họa bước chọn PostgreSQL trong **Amazon RDS**. Khi làm theo workshop, chọn **Full configuration** để thiết lập mạng theo hướng dẫn bên dưới.*

Tạo DB subnet group từ các private subnet. Trong **RDS → Create database**, chọn PostgreSQL và **Full configuration**, sau đó chọn Single-AZ (tạm thời demo chỉ dùng một **EC2** tại một AZ để tránh phát sinh chi phí) và đặt **Public access: No**. Gắn DB subnet group và security group của cơ sở dữ liệu. Từ **EC2**, kết nối bằng `sslmode=require`, chạy `SELECT 1;` và chuẩn bị schema theo phiên bản mã nguồn.

<!-- ẢNH 03: RDS riêng tư hoặc SELECT 1 từ EC2. -->

### Bước 3. Triển khai ứng dụng
Dùng Docker Compose đi kèm mã nguồn để chạy hai thành phần web của Macket. Bạn có thể chạy trên máy cá nhân hoặc trên **EC2** đã chuẩn bị ở Bước 1.

1. **Chuẩn bị máy chạy và cơ sở dữ liệu.** Cài Git, Docker và Docker Compose. Máy chạy ứng dụng cần kết nối được đến PostgreSQL qua TLS. Nếu dùng **RDS** riêng tư ở Bước 2, chạy ứng dụng trên **EC2** có quyền kết nối đến cơ sở dữ liệu. Nếu chạy trên máy cá nhân, dùng một PostgreSQL thử nghiệm có TLS mà container truy cập được. Để xem danh sách bài đăng, cơ sở dữ liệu thử nghiệm cần có schema tương ứng với phiên bản Macket và dữ liệu mẫu.

2. **Tải mã nguồn và tạo cấu hình riêng.** Chạy các lệnh sau trên máy sẽ chạy ứng dụng.

   ```bash
   git clone https://github.com/hoanganhdo2316-png/macket-aws.git
   cd macket-aws
   ```

   Tạo tệp `macket-backend.env` trong thư mục người dùng, bên ngoài thư mục mã nguồn. Thay các giá trị mẫu bằng cấu hình của bạn.

   ```dotenv
   DB_HOST=your-postgresql-endpoint
   DB_PORT=5432
   DB_NAME=macket
   DB_USER=your_app_user
   DB_PASSWORD=your_database_password
   AWS_DEFAULT_REGION=ap-southeast-1
   MACKET_MEDIA_BUCKET=your-media-bucket
   ```

   `MACKET_MEDIA_BUCKET` trỏ tới bucket ảnh của bạn. Để hiển thị ảnh, backend cần quyền đọc đối tượng trong bucket, chẳng hạn qua vai trò **IAM** của **EC2**. Chỉ bổ sung các thông tin xác thực cho tính năng bạn cần thử và giữ chúng trong tệp cấu hình riêng.

3. **Build và khởi động web.** Chạy các lệnh sau từ thư mục gốc của repo trong Bash. Trên PowerShell, đặt đường dẫn bằng `$env:MACKET_RUNTIME_ENV = Join-Path $HOME 'macket-backend.env'`, rồi chạy hai lệnh Docker bên dưới.

   ```bash
   export MACKET_RUNTIME_ENV="$HOME/macket-backend.env"
   docker compose up -d --build backend-api frontend
   docker compose ps
   ```

   Compose build backend chạy FastAPI qua Uvicorn. Image frontend tự cài dependency, build giao diện và dùng Nginx để phục vụ web. Nginx chuyển yêu cầu `/api/` đến backend qua mạng nội bộ của Compose. Chỉ cổng web `8080` trên loopback của máy chạy được mở cho bước kiểm tra.

4. **Kiểm tra từ ngoài vào trong.** Mở `http://127.0.0.1:8080` trên máy đang chạy Compose, rồi kiểm tra hai endpoint sau.

   ```bash
   curl -fsS http://127.0.0.1:8080/api/health
   curl -fsS http://127.0.0.1:8080/api/db-health
   ```

   `/api/health` xác nhận API đang chạy. `/api/db-health` xác nhận backend kết nối được PostgreSQL. Sau đó mở một bài mẫu trên giao diện để kiểm tra danh sách và ảnh. Nếu có lỗi, xem `docker compose logs --tail=50 backend-api frontend`. Nếu chạy trên **EC2** và muốn truy cập bằng tên miền, cấu hình Nginx trên máy chủ chuyển lưu lượng HTTPS vào `127.0.0.1:8080` và kiểm tra lại các endpoint qua tên miền.

<!-- ẢNH 04: Giao diện HTTPS và health check. -->
