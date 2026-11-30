---
title: "Bản đề xuất"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## Macket

Nền tảng dùng AI để giúp cửa hàng và reseller tìm nguồn MacBook đã qua sử dụng trên Facebook.

[Mã nguồn Macket trên GitHub](https://github.com/hoanganhdo2316-png/macket-aws)

## 1. Tóm tắt dự án

Cửa hàng và reseller muốn thu mua thiết bị trực tiếp từ người dùng cá nhân thường phải liên tục lướt Facebook nhiều giờ, mà chủ yếu là các bài đăng bán spam của các cửa hàng khác. Nhưng bài đăng bán với giá tốt lại có thể xuất hiện bất kỳ lúc nào và dễ bị bỏ sót. Macket tập trung vào thị trường Apple MacBook đã qua sử dụng và giúp người thu mua tìm các bài đăng có khả năng đến từ người bán máy chính chủ.

Hệ thống thu thập bài đăng từ các nhóm Facebook, phát hiện nội dung trùng lặp và dùng mô hình ngôn ngữ lớn (LLM) để phân loại người bán. Người thu mua có thể lọc kết quả và mở bài đăng gốc để liên hệ.

Macket được thiết kế cho AWS Region Singapore. Dự án hiện dùng OpenAI API để phân loại và sẽ xem xét **Amazon Bedrock** khi có quyền truy cập mô hình phù hợp.

## 2. Vấn đề cần giải quyết

**Khó khăn hiện tại**

- Bài đăng phân tán trong nhiều nhóm Facebook, với số lượng lớn và không được phân loại. Trong khi các bài đăng với giá tốt có thể xuất hiện và bị thu mua nhanh chóng bởi các cửa hàng khác.
- Model, cấu hình, giá và tình trạng máy thường được viết dưới dạng văn bản tự do. Cùng một bài đăng có thể xuất hiện ở nhiều nhóm.
- Bài đăng của reseller có thể giống bài thanh lý của cá nhân, khiến người thu mua khó xác định nguồn hàng phù hợp.

**Giải pháp đề xuất**

- Thu thập bài đăng theo lịch và phát hiện dữ liệu trùng lặp trước khi xử lý.
- Dùng system prompt để xác định tiêu chí phân loại người bán. Đối chiếu UID trước để tránh dùng LLM phân loại lại các reseller đã biết.
- Cung cấp giao diện tìm kiếm, lọc và mở bài đăng gốc.

## 3. Kiến trúc giải pháp

Kiến trúc mục tiêu sử dụng AWS Region Asia Pacific (Singapore), `ap-southeast-1`. Kiến trúc bao gồm hạ tầng đã triển khai và các thành phần dự kiến cho những giai đoạn tiếp theo.

![Sơ đồ kiến trúc giải pháp Macket trên AWS](/images/2-Proposal/macket-workshop-architecture-final5.png)

**Các thành phần chính**

- **Amazon Route 53**, **Amazon CloudFront** và **AWS WAF** phụ trách DNS, phân phối và lưu đệm nội dung, đồng thời kiểm tra yêu cầu HTTP trong kiến trúc mục tiêu.
- **Amazon VPC** phân tách subnet công khai của ứng dụng và subnet riêng của cơ sở dữ liệu. Internet gateway cung cấp kết nối Internet cho máy chủ ứng dụng. Security group giới hạn quyền truy cập cơ sở dữ liệu ở lớp ứng dụng.
- **Amazon EC2** chạy frontend, backend FastAPI, Nginx reverse proxy, AI Worker, logic tìm kiếm và quản lý người dùng. Giai đoạn đầu dùng một instance để kiểm soát chi phí.
- **Amazon RDS for PostgreSQL** lưu bài đăng, thông tin sản phẩm, nguồn thu thập, UID người bán, tài khoản và kết quả phân loại. **Amazon S3** lưu ảnh và dữ liệu phi cấu trúc. **S3 gateway endpoint** cho phép lưu lượng phù hợp từ **EC2** đến **S3** đi qua mạng AWS.
- **Amazon EventBridge Scheduler** và **AWS Lambda** được thiết kế để lên lịch và điều phối việc thu thập. **Lambda** gửi yêu cầu chạy tác vụ cho Apify, sau đó dịch vụ thu thập chuyển bài đăng về backend API.
- **AWS IAM** và **AWS Secrets Manager** quản lý quyền truy cập và thông tin bí mật. **Amazon CloudWatch** và **AWS CloudTrail** đảm nhiệm giám sát vận hành và ghi nhận hoạt động API trong kiến trúc mục tiêu.

Sau khi nhận dữ liệu, backend kiểm tra bài đăng trùng lặp và đối chiếu UID với danh sách reseller đã biết. AI Worker gửi những bài còn cần phân loại đến mô hình và nhận kết quả JSON. Hệ thống lưu kết quả trong **Amazon RDS**, ghi nhận UID của reseller mới để tái sử dụng và hiển thị các bài phù hợp trên web.

## 4. Triển khai kỹ thuật

- **Ứng dụng và dữ liệu.** Hạ tầng đã triển khai gồm **Amazon EC2**, FastAPI, Nginx, tên miền có HTTPS và **Amazon RDS for PostgreSQL**. Dự án đã kiểm tra kết nối từ backend đến cơ sở dữ liệu và bảng định tuyến của **S3 gateway endpoint**.
- **Thu thập và phân loại.** Dự án đã kiểm thử thu thập bài đăng qua Apify. AI Worker gửi caption và tiêu chí phân loại đến OpenAI API. System prompt dùng một tập nhỏ ví dụ thực tế từ người bán cá nhân và reseller. Độ chính xác cần được đánh giá trên bài đăng mới.
- **Thông tin bí mật.** **AWS Secrets Manager** lưu API key của OpenAI và Apify cùng mật khẩu cơ sở dữ liệu.
- **Triển khai và vận hành.** Phương án triển khai sử dụng Docker, GitHub Actions và **Amazon ECR** để đóng gói, quản lý phiên bản và triển khai lên **Amazon EC2** hoặc **AWS Lambda**. CI/CD hoàn chỉnh, thu thập theo lịch, tự động hóa toàn bộ luồng AI, giám sát tập trung và bảo mật nâng cao vẫn đang được hoàn thiện.

## 5. Lộ trình phát triển

### Giai đoạn 1 · Hạ tầng nền tảng

- Thiết lập **EC2**, **RDS**, **VPC** và **S3**.
- Cấu hình tên miền, HTTPS và Backend API.
- Thiết lập Public Subnet, Private DB Subnet và Security Group.
- Tích hợp **S3 Gateway Endpoint**.
- Kiểm thử kết nối giữa các thành phần.

### Giai đoạn 2 · Tự động hóa thu thập dữ liệu

- Hoàn thiện module thu thập bài đăng.
- Tích hợp dịch vụ crawling bên ngoài.
- Xây dựng cơ chế phát hiện dữ liệu trùng lặp.
- Tích hợp **EventBridge Scheduler** và **AWS Lambda**.
- Hoàn thiện quá trình lưu trữ bài đăng và hình ảnh.

### Giai đoạn 3 · Xử lý và phân loại bằng AI

- Tích hợp LLM qua OpenAI API và xem xét chuyển sang **Amazon Bedrock** khi có quyền truy cập mô hình phù hợp.
- Xây dựng System Prompt quy định các tiêu chí phân loại người bán.
- Hoàn thiện AI Worker tự động phân tích nội dung bài đăng.
- Kiểm thử độ chính xác của kết quả phân loại trên dữ liệu thực tế.
- Tối ưu System Prompt và chi phí sử dụng mô hình AI.

### Giai đoạn 4 · Phát triển ứng dụng

- Hoàn thiện giao diện người dùng.
- Phát triển các bộ lọc bài đăng và người bán.
- Tối ưu trải nghiệm tìm kiếm và hiển thị kết quả.
- Thực hiện kiểm thử chức năng toàn hệ thống.

### Giai đoạn 5 · Bảo mật và tối ưu vận hành

- Hoàn thiện quy trình CI/CD với GitHub Actions và **Amazon ECR**.
- Tích hợp **CloudFront** và **AWS WAF**.
- Hoàn thiện quản lý quyền truy cập với **IAM** và **Secrets Manager**.
- Thiết lập giám sát thông qua **CloudWatch** và **CloudTrail**.
- Thực hiện kiểm thử tải và đánh giá khả năng mở rộng.
- Đánh giá và tối ưu chi phí vận hành AWS.

## 6. Dự toán và ngân sách {#6-dự-toán-chi-phí}

Dự toán cho cấu hình demo Macket là **29,36 USD**, theo bản dự toán đã lưu trên **AWS Pricing Calculator** ngày **28/11/2026**. Dấu **—** ở cột dự toán cho biết ảnh chụp chưa hiển thị số tiền riêng của dịch vụ đó. Tổng lấy trực tiếp từ mục **Estimated cost** trong ảnh.

Cột ngân sách giữ mức dự phòng đã lập từ số liệu **AWS Cost Explorer**. Dấu **—** ở cột này cho biết dịch vụ chưa có mức ngân sách riêng.

| Dịch vụ hoặc nhóm chi phí | Dự toán tham chiếu (USD) | Ngân sách (USD) |
| --- | ---: | ---: |
| **Amazon RDS for PostgreSQL** | — | 23,26–30,10 |
| **Amazon EC2** | 7,74 | 12,02–15,55 |
| **AWS WAF** | 2,82 | 4,03–5,21 |
| **Amazon VPC** | — | 3,67–4,75 |
| **Amazon Route 53** | 0,50 | 0,85–1,10 |
| **Amazon ECR** | — | 0,02–0,02 |
| **Amazon S3** | 0,00 | 3,00–10,00 |
| **Amazon CloudFront** | 0,09 | 5,00–20,00 |
| **AWS Secrets Manager** | 0,00 | 2,00–5,00 |
| **AWS Lambda** | 0,00 | 3,00–12,00 |
| **Amazon CloudWatch** | 0,86 | — |
| **Tổng** | **29,36** | **56,86–103,76** |

Ngân sách có thêm phần dự phòng vì chi phí ghi nhận phản ánh giai đoạn demo. Lượng truy cập còn thấp nên **Amazon EC2** chỉ chạy với cấu hình tối thiểu. Các lượt thu thập còn giới hạn nên dung lượng lưu trữ trên **Amazon S3** chưa đáng kể, và **Amazon RDS** hiện chạy Single-AZ. Khoản dự phòng dành cho lúc lưu lượng và dữ liệu tăng, hoặc khi cần triển khai Multi-AZ.

![Bản dự toán đã lưu trong AWS Pricing Calculator hiển thị tổng 29,36 USD](/images/2-Proposal/macket-aws-pricing-calculator-nov-2026.png)

*Bản dự toán đã lưu trên **AWS Pricing Calculator**.*

**Chiến lược tối ưu chi phí**

- Sử dụng một **EC2** instance trong giai đoạn đầu.
- Sử dụng **RDS** Single-AZ khi chưa có yêu cầu tính sẵn sàng cao.
- Sử dụng **Lambda** cho các tác vụ điều phối ngắn hạn thay vì duy trì máy chủ riêng.
- Sử dụng **S3 Gateway Endpoint** miễn phí.
- Chỉ gọi LLM cho bài đăng mới cần phân loại, tận dụng danh sách UID của reseller đã ghi nhận.
- Tối ưu System Prompt để giảm lượng token không cần thiết.
- Lựa chọn mô hình AI phù hợp với tác vụ phân loại.
- Không triển khai **NAT Gateway** và các **Interface Endpoint** có phí khi chưa có nhu cầu thực tế.
- Theo dõi chi phí vận hành định kỳ.
## 7. Đánh giá rủi ro

| Rủi ro | Ảnh hưởng | Biện pháp giảm thiểu |
| --- | --- | --- |
| Thay đổi chính sách hoặc cấu trúc dữ liệu Facebook | Gián đoạn thu thập dữ liệu | Tách riêng module crawling, sử dụng nguồn dữ liệu được phép truy cập |
| Phụ thuộc vào dịch vụ crawling bên ngoài | Không cập nhật được bài đăng mới | Thiết lập cơ chế retry, ghi log và chuẩn hóa giao diện tích hợp |
| LLM phân loại người bán không chính xác | Bỏ sót nguồn hàng tiềm năng | Đánh giá kết quả trên tập dữ liệu mẫu và cải thiện System Prompt |
| Dữ liệu trùng lặp | Tăng chi phí lưu trữ và xử lý AI | Phát hiện trùng lặp trước khi xử lý |
| Rò rỉ API Key hoặc thông tin xác thực | Truy cập trái phép, phát sinh chi phí | **IAM** Role, **Secrets Manager** và nguyên tắc cấp quyền tối thiểu |
| Truy cập trái phép vào cơ sở dữ liệu | Mất hoặc rò rỉ dữ liệu | Private Subnet, Security Group, mã hóa kết nối và sao lưu |
| **EC2** hoặc **RDS** gặp sự cố | Gián đoạn dịch vụ | Sao lưu định kỳ, giám sát và xây dựng quy trình phục hồi |
| Chi phí AI và crawling tăng nhanh | Vượt ngân sách | Giới hạn số lượng bài đăng và kiểm soát mức sử dụng |
| Quyền riêng tư và quyền sử dụng nội dung | Rủi ro pháp lý | Tuân thủ quyền truy cập dữ liệu, hạn chế lưu thông tin cá nhân và dẫn nguồn bài đăng gốc |

## 8. Kết quả kỳ vọng

### 8.1. Đối với người dùng

Macket hướng đến việc giúp các cửa hàng và reseller giảm đáng kể thời gian tìm kiếm nguồn hàng, hạn chế việc phải theo dõi thủ công nhiều hội nhóm Facebook và tăng khả năng tiếp cận những người dùng có nhu cầu bán MacBook chính chủ.

### 8.2. Đối với hệ thống

- Tự động thu thập và cập nhật bài đăng định kỳ.
- Phân loại người bán cá nhân và reseller bằng LLM.
- Cho phép điều chỉnh các tiêu chí phân loại thông qua System Prompt.
- Cung cấp giao diện tập trung để tìm kiếm và sàng lọc bài đăng.
- Phân tách tài nguyên tính toán, cơ sở dữ liệu và lưu trữ.
- Tự động hóa quá trình triển khai ứng dụng.
- Giám sát hoạt động, kiểm soát quyền truy cập và tối ưu chi phí vận hành.

Sau khi hoàn thiện và kiểm chứng hiệu quả trên thị trường MacBook đã qua sử dụng, kiến trúc của Macket có thể được mở rộng sang những nhóm sản phẩm công nghệ khác.

### 8.3. Đối với quá trình học tập và phát triển chuyên môn

Thông qua dự án Macket, tôi có cơ hội áp dụng kiến thức về AWS vào một bài toán thực tế, từ xây dựng hạ tầng mạng, triển khai ứng dụng, quản lý cơ sở dữ liệu đến tích hợp trí tuệ nhân tạo và tự động hóa vận hành.

Dự án giúp tôi phát triển tư duy thiết kế hệ thống, cân bằng giữa yêu cầu nghiệp vụ, bảo mật, hiệu suất, khả năng mở rộng và chi phí, thay vì chỉ tập trung vào phát triển các tính năng phần mềm.
