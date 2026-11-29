---
title: "Cấu hình Lambda"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

Xem [5.4 – Luồng Developer](../5.6-cleanup/) để biết vai trò của Docker và **Amazon ECR**.

1. **Chuẩn bị.** Tạo private repository `macket-apify-collector` trên **Amazon ECR** tại Singapore. Dùng cùng Region khi tạo hàm **AWS Lambda**.

2. **Build và đẩy image.** Từ thư mục gốc của repo, chạy trong Bash hoặc Git Bash với Docker Buildx và AWS CLI đã đăng nhập.

   ```bash
   REGION=ap-southeast-1
   ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
   REGISTRY="$ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com"
   IMAGE_URI="$REGISTRY/macket-apify-collector:lab-$(git rev-parse --short HEAD)"

   aws ecr get-login-password --region "$REGION" |
     docker login --username AWS --password-stdin "$REGISTRY"
   docker buildx build --platform linux/amd64 --provenance=false --load \
     -f apify/Dockerfile.lambda -t "$IMAGE_URI" apify
   docker push "$IMAGE_URI"
   printf '%s\n' "$IMAGE_URI"
   ```

3. **Tạo hàm Lambda.** Chọn **Container image**, dùng `IMAGE_URI` vừa in, chọn `x86_64` và gắn role có quyền ghi log, ví dụ với policy `AWSLambdaBasicExecutionRole`. Hàm cần truy cập backend Macket và Apify qua HTTPS. Trong **Environment variables**, đặt:

   - `COLLECTOR_CONFIG_URL` là `https://your-domain.example/api/collector/config`.
   - `COLLECTOR_CONFIG_TOKEN` trùng với token cấu hình của backend.

4. **Kiểm tra.** Bật một nhóm Facebook mẫu rồi chạy test với `{"dry_run": true}`. Kết quả `DRY_RUN` xác nhận hàm đọc được cấu hình mà chưa khởi chạy Apify. Sau khi thiết lập webhook ở [5.6 – Thiết lập luồng dữ liệu](../5.5-policy/), chạy test với `{}`, giữ giới hạn bài thấp và lịch tắt. Mở `/aws/lambda/<tên-hàm>` trong **CloudWatch Logs** và đối chiếu `run_id` với **Apify → Runs**.

[Tạo hàm Lambda từ container image](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html).

<!-- ẢNH 07: Nguồn image Lambda, target Scheduler hoặc log lượt chạy. -->
