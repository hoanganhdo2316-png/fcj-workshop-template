---
title: "Macket là gì?"
weight: 1
chapter: false
pre: " <b> 5.1.1. </b> "
aliases:
  - /5-workshop/5.1-workshop-overview/5.1.3-architecture/
---

Macket là công cụ tìm nguồn MacBook đã qua sử dụng dành cho cửa hàng máy tính và người thu mua. Hệ thống tập hợp bài đăng từ các nhóm Facebook công khai về MacBook và dùng AI để nhận diện những bài có khả năng đến từ người bán cá nhân. Người thu mua có thể lọc theo mẫu máy rồi mở bài đăng gốc để liên hệ với người bán.


### a. Vấn đề thực tế

Để tìm một chiếc MacBook phù hợp, người thu mua thường phải theo dõi nhiều nhóm Facebook, dành nhiều giờ mỗi ngày để lướt Facebook. Và 90% số bài là của các cửa hàng khác spam.

Tên máy, cấu hình, giá và tình trạng thường nằm rải rác trong nội dung bài viết. Một bài có thể xuất hiện ở nhiều nhóm, còn bài của người bán cá nhân dễ lẫn với bài của cửa hàng và reseller.

Trong lúc người thu mua lọc qua các bài đó, một chiếc máy giá tốt có thể đã bị bán mất.

### b. Ý tưởng giải pháp

Macket gom bài đăng về một chỗ, kiểm tra trùng lặp và phân loại người bán. Nhờ vậy, người thu mua có thể tập trung đọc những bài phù hợp với mẫu máy đang tìm.


Đối với cửa hàng thu mua thường xuyên, việc dò bài là công việc lặp lại mỗi ngày. Giá trị của Macket nằm ở hai chỗ:

- **Tiết kiệm thời gian tìm nguồn**. Người thu mua có thể xem một danh sách đã sàng lọc thay vì mở từng nhóm và đọc lại các bài trùng lặp.
- **Tiếp cận nguồn hàng sớm hơn**. Khi thấy một bài phù hợp sớm, cửa hàng có thêm thời gian liên hệ, hỏi tình trạng máy và quyết định có thu mua hay không.

Mức sẵn lòng trả tiền phụ thuộc vào lượng thời gian thực tế tiết kiệm được và số cơ hội thu mua hữu ích mà công cụ mang lại. Đây là hai tiêu chí có thể dùng để đánh giá giá trị của Macket khi thử nghiệm với cửa hàng.

### c. Kiến trúc giải pháp

Dự án Macket có 2 luồng dữ liệu chính:

**Luồng Crawl và xử lý bài đăng**

1. **Amazon EventBridge Scheduler** kích hoạt **AWS Lambda** theo tần suất đã cấu hình. **Lambda** gọi API của Apify để khởi chạy lượt crawl.
2. Khi crawl xong, Apify gửi thông báo qua webhook.
3. Backend trên **Amazon EC2** lấy dữ liệu từ Apify và gọi OpenAI API.
4. LLM phân loại bài đăng.
5. Bài đăng và dữ liệu liên quan được lưu trong **Amazon RDS for PostgreSQL**. Hình ảnh được lưu trong **Amazon S3**.

**Luồng phục vụ người dùng**

1. Người dùng truy cập Macket qua HTTPS. **Amazon CloudFront** chuyển yêu cầu đến Nginx trên **Amazon EC2**, với **AWS WAF** gắn vào CloudFront để kiểm tra lưu lượng.
2. Nginx phục vụ giao diện web và chuyển các yêu cầu `/api/` đến FastAPI.
3. FastAPI truy xuất các bài đăng đủ điều kiện hiển thị từ **Amazon RDS for PostgreSQL** và trả dữ liệu bài đăng kèm URL ảnh ký sẵn có thời hạn 15 phút.
4. Trình duyệt dùng URL ký sẵn để tải ảnh trực tiếp từ **Amazon S3**.
5. Người dùng lọc bài theo mẫu MacBook và mở bài đăng Facebook gốc để liên hệ người bán.

Trong kiến trúc mục tiêu, người dùng có thể đăng nhập bằng Zalo OAuth. FastAPI xử lý callback sau khi người dùng cấp quyền trên Zalo.

![Sơ đồ kiến trúc giải pháp Macket trên AWS](/images/2-Proposal/macket-aws-architecture.png)

Xem thêm [Proposal Macket](../../../2-proposal/) và phần [chuẩn bị môi trường AWS](../../5.2-prerequiste/).
