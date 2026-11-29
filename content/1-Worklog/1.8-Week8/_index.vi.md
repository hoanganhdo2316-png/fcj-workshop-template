---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8 </b> "
---

**Thời gian:** 02/11/2026 – 08/11/2026

## Thu thập dữ liệu, AI Worker và giao diện web

### Nội dung thực hiện trong tuần

| STT | Nội dung thực hiện | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| ---: | --- | --- | --- | --- |
| 1 | Chọn Apify Actor có chi phí phù hợp hơn, lập danh sách các nhóm Facebook hoạt động tích cực và cấu hình tham số thu thập, sắp xếp, độ mới của bài đăng và quy tắc loại trừ người bán. | 02/11/2026 | 02/11/2026 | [Apify Documentation](https://docs.apify.com/) |
| 2 | Phát triển mô-đun Python để khởi chạy tác vụ thu thập, lấy dữ liệu, chuẩn hóa bài đăng và xử lý thông tin tác giả, URL ảnh và siêu dữ liệu. Bổ sung phát hiện trùng lặp và nhập dữ liệu vào cơ sở dữ liệu. | 03/11/2026 | 03/11/2026 | [Apify API](https://docs.apify.com/api/v2) |
| 3 | Cấu hình môi trường phát triển Docker và chuẩn bị đóng gói mô-đun thu thập bằng container. Xây dựng luồng chạy trên **AWS Lambda** với chu kỳ mục tiêu 10 phút, đồng thời rà soát nhật ký thực thi và cơ chế xử lý lỗi. | 04/11/2026 | 04/11/2026 | [Docker](https://docs.docker.com/), [**AWS Lambda**](https://docs.aws.amazon.com/lambda/) |
| 4 | Thiết kế luồng xử lý AI và tiêu chí phân loại. Rà soát các bài đăng đã thu thập để nhận diện bài đăng phù hợp, quảng cáo thương mại và đặc điểm của người bán cá nhân. | 05/11/2026 | 05/11/2026 | — |
| 5 | Phát triển AI Worker, xác định các bước phân loại và trạng thái xử lý. Rà soát tích hợp vector embedding và khả năng ứng dụng vào đối sánh sản phẩm. | 06/11/2026 | 06/11/2026 | [PostgreSQL](https://www.postgresql.org/docs/) |
| 6 | Xây dựng các endpoint FastAPI để truy xuất bài đăng và duyệt theo sản phẩm. Tích hợp truy vấn PostgreSQL và rà soát luồng lưu trữ tệp đa phương tiện trên **Amazon S3**. | 07/11/2026 | 07/11/2026 | [FastAPI Documentation](https://fastapi.tiangolo.com/) |
| 7 | Xây dựng frontend Macket theo dạng sàn giao dịch. Sắp xếp bài đăng theo danh mục thiết bị điện tử và mẫu MacBook, sau đó tích hợp giao diện với API backend. | 08/11/2026 | 08/11/2026 | — |

### Kết quả đạt được trong tuần

Chọn Apify Actor phù hợp hơn, triển khai mô-đun nhập dữ liệu và phát triển AI Worker, API và giao diện Macket.
