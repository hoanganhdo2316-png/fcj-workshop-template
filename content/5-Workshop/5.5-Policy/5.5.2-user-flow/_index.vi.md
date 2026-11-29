---
title: "Luồng phục vụ người dùng"
weight: 2
chapter: false
pre: " <b> 5.6.2. </b> "
---

### a. Zalo Login

**Zalo OAuth** là phương thức đăng nhập trong kiến trúc mục tiêu. Người dùng cấp quyền trên Zalo và backend xử lý callback đăng nhập. Workshop hiện hướng dẫn kiểm tra phần hiển thị bài đăng qua FastAPI.

### b. FastAPI

Nginx chuyển yêu cầu `/api/` sang FastAPI. Backend truy xuất sản phẩm đủ điều kiện từ **RDS** và trả URL ảnh ký sẵn. Người dùng lọc theo mẫu máy, xem ảnh và mở bài đăng gốc.

Mở trang qua HTTPS và kiểm tra `/api/health`. Chạy một lượt thu thập có giới hạn, đối chiếu bài mẫu trong RDS, kết quả AI, ảnh S3 và giao diện.

<!-- ẢNH 08: Bài mẫu trên giao diện hoặc trạng thái thực tế. -->
