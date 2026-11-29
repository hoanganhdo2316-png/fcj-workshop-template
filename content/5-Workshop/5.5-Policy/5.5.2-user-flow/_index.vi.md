---
title: "Luồng phục vụ người dùng"
weight: 2
chapter: false
pre: " <b> 5.6.2. </b> "
---

### a. Zalo Login

Trong kiến trúc mục tiêu, người dùng chọn **Đăng nhập với Zalo** trên Macket rồi được chuyển đến Zalo để cấp quyền. Zalo chuyển người dùng về Macket qua callback. Backend xác thực phản hồi và tạo phiên đăng nhập cho người dùng.

![Màn hình Đăng nhập Zalo trên Zalo Developers với các trường Home URL và Callback URL](/images/5-Workshop/5.5-Policy/macket-zalo-developers-login.png)

**Thiết lập trên Zalo Developers**

1. Mở ứng dụng của bạn trong **Zalo Developers**, vào **Đăng nhập bằng Zalo → Thiết lập chung** và chọn tab **Web**.
2. Điền **Home URL** là địa chỉ trang chủ của ứng dụng, ví dụ `https://macket.io.vn`.
3. Điền **Callback URL** là địa chỉ xử lý đăng nhập, ví dụ `https://macket.io.vn/login/zalo` như trong ảnh. Nhấn **Add URL**, rồi **Lưu thay đổi**. Khi tích hợp đăng nhập, dùng đúng URL đã lưu làm `redirect_uri`. [Tài liệu Zalo OAuth V4](https://docs.zaloplatforms.com/docs/Social/social-api/tham-khao/user-access-token-v4).

### b. FastAPI

1. **Tải danh sách.** Người dùng mở Macket qua HTTPS. Nginx trên **Amazon EC2** phục vụ giao diện và chuyển yêu cầu `GET /api/products` đến FastAPI. Giao diện gửi `page` và `limit` để tải từng trang kết quả.
2. **Chọn bài đủ điều kiện.** FastAPI đọc kết quả phân loại mới nhất trong **Amazon RDS for PostgreSQL**. Danh sách chỉ gồm bài bán từ người dùng cá nhân, đã trích xuất được ít nhất một sản phẩm và chưa bị ẩn.
3. **Xem chi tiết và ảnh.** Khi người dùng mở một bài, giao diện gọi `GET /api/products/{post_id}`. FastAPI trả thông tin bài, liên kết Facebook gốc và URL ảnh ký sẵn có thời hạn 15 phút. Trình duyệt dùng URL đó để tải ảnh trực tiếp từ **Amazon S3**.
4. **Tìm bài và liên hệ.** Người dùng lọc theo mẫu MacBook trên giao diện, xem chi tiết máy và mở bài Facebook gốc để liên hệ người bán.

#### Kiểm tra bằng một bài mẫu

Kiểm tra `/api/health` qua tên miền HTTPS. Chạy một lượt thu thập có giới hạn rồi đối chiếu một bài đã phân loại và trích xuất xong trong **RDS** với kết quả từ `/api/products`. Mở bài trên giao diện, kiểm tra ảnh tải được từ **S3** và liên kết dẫn đến đúng bài Facebook gốc.

<!-- ẢNH 08: Bài mẫu trên giao diện hoặc trạng thái thực tế. -->
