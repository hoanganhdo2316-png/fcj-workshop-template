---
title: "Crawling log và classification log"
weight: 1
chapter: false
pre: " <b> 5.8.1. </b> "
---

**Scan History** cho biết thời gian, mã và trạng thái của từng lượt crawl, số bài thu thập, tiến độ phân loại và trích xuất, số bài hiển thị, chi phí AI và lỗi nếu có.

![Scan History trên Macket Admin với trạng thái và tiến độ từng lượt crawl](/images/5-Workshop/5.5-Policy/macket-admin-scan-history.png)

**AI Classification Logs** ghi kết quả phân loại của từng bài đã qua AI. Tìm theo **Post ID** hoặc lọc theo **Seller Type** để xem bài được gán loại người bán nào.

![AI Classification Logs trên Macket Admin với bộ lọc loại người bán và ô tìm mã bài](/images/5-Workshop/5.5-Policy/macket-admin-ai-classification-logs.png)

Sau vài lượt quét, Macket đã ghi nhận **62 tài khoản được hệ thống phân loại là reseller** trong **Author Skip List**. Ở các lượt quét sau, Macket có thể bỏ qua bài đăng mới từ những tài khoản này trước khi gọi API AI. Khi danh sách mở rộng, hệ thống có thể tiết kiệm thêm chi phí API bằng cách giảm số lượt phân loại và phân tích lặp lại.

![Author Skip List trên Macket Admin hiển thị 62 tài khoản đang được bỏ qua](/images/5-Workshop/5.5-Policy/macket-admin-author-skip-list.png)
