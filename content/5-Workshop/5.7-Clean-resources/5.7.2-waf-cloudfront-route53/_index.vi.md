---
title: "AWS WAF, CloudFront & Route 53"
weight: 2
chapter: false
pre: " <b> 5.7.2. </b> "
---

### Yêu cầu trước khi cấu hình

- Có quyền quản lý tên miền và đổi nameserver tại nhà cung cấp dịch vụ tên miền.
- Tài khoản AWS có quyền quản lý **Route 53**, **AWS Certificate Manager (ACM)**, **CloudFront** và **AWS WAF**. Nginx trên **EC2** ở mục 5.3 đã phục vụ web và API.

### 1. Đăng ký tên miền và chuyển DNS về Route 53

1. Tại nhà đăng ký, kiểm tra tên miền còn trống, hoàn tất đăng ký và xác minh thông tin chủ thể theo yêu cầu. Nếu đã có tên miền, dùng tên miền hiện có.
2. Trong **Route 53 → Hosted zones → Create hosted zone**, nhập tên miền và chọn **Public hosted zone**. Với tên miền đang hoạt động, sao chép các bản ghi cần giữ như `A`, `CNAME`, `MX` và `TXT` vào zone mới trước khi đổi nameserver.
3. **Lấy bốn nameserver từ Route 53.** Trong **Hosted zones**, chọn zone của tên miền, mở **View details → Hosted zone details** và sao chép cả bốn giá trị ở mục **Name servers**. Đây là các tên máy chủ DNS mà **Route 53** tự cấp trong bản ghi `NS`. [Cách lấy nameserver của hosted zone](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/GetInfoAboutHostedZone.html).
4. Trong trang quản lý tên miền của nhà cung cấp, tìm mục **Nameservers** và thay danh sách hiện tại bằng bốn giá trị vừa sao chép. Sau khi DNS cập nhật, chạy `nslookup -type=NS <tên-miền-của-bạn>` và đối chiếu kết quả với **Route 53**. [Tài liệu chuyển DNS sang Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/MigratingDNS.html).

![Ví dụ trang quản lý tên miền hiển thị bốn nameserver được cấp bởi Amazon Route 53](/images/5-Workshop/5.7-Clean-resources/macket-inet-route53-nameservers.png)

### 2. Xác thực tên miền và cấu hình CloudFront

1. Trong **ACM** tại **US East (N. Virginia)** (`us-east-1`), yêu cầu public certificate cho `macket.io.vn` và những tên miền phụ người dùng sẽ truy cập, nếu có. Chọn **DNS validation**, thêm bản ghi `CNAME` do ACM cung cấp vào hosted zone và chờ trạng thái **Issued**. Giữ bản ghi xác thực để ACM có thể gia hạn chứng chỉ. [Xác thực DNS trong ACM](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html).
2. Tạo distribution **CloudFront** với custom origin là tên miền riêng trỏ đến Nginx, ví dụ `origin.macket.io.vn`. Tạo bản ghi DNS cho tên origin trỏ đến IP công khai ổn định của **EC2**. Chọn **HTTPS only** cho kết nối đến origin và bảo đảm chứng chỉ trên Nginx khớp tên origin. Thêm `macket.io.vn` vào **Alternate domain names**, chọn chứng chỉ ACM vừa cấp và chuyển HTTP của người dùng sang HTTPS. [Yêu cầu TLS của CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html).
3. Tạo behavior `/api/*` với cache policy **CachingDisabled**. Trong **Allowed HTTP methods**, chọn nhóm có đủ bảy method để **CloudFront** chuyển tiếp `POST` của webhook Apify. FastAPI chỉ xử lý các method được khai báo cho từng endpoint. Trong origin request policy, chuyển tiếp query string, cookie và header mà API cần, gồm `X-Webhook-Token` để FastAPI xác thực webhook. [HTTP methods trong cache behavior](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html) · [Cấu hình origin request policy](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-origin-requests.html).
4. Khi distribution triển khai xong, tạo bản ghi **A – Alias** cho tên miền chính trong hosted zone để trỏ đến distribution. Nếu bật IPv6, tạo thêm **AAAA – Alias**. Mở website qua HTTPS và kiểm tra `/api/health` cùng một lượt nhận webhook mẫu. [Trỏ tên miền đến CloudFront](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-to-cloudfront-distribution.html).

### 3. Tạo và thử rule chặn bằng AWS WAF

1. Trong **AWS WAF**, tạo **Web ACL** phạm vi **Global (CloudFront)**, đặt hành động mặc định là **Allow** và gắn vào distribution của lab.
2. Để thử chặn một địa chỉ, tạo **IP set** cùng phạm vi **Global (CloudFront)**. Nhập IP công khai của máy kiểm thử theo CIDR, ví dụ địa chỉ IPv4 đơn với hậu tố `/32`. Thêm rule **IP set match** tham chiếu IP set và chọn **Count** trước để kiểm tra rule khớp đúng request. [Tạo IP set trên AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-ip-set-managing.html).
3. Mở trang lab từ IP kiểm thử, rồi xem **Sampled requests** hoặc số liệu trong **CloudWatch**. Khi đã xác nhận rule khớp đúng, đổi sang **Block** trên lab và kiểm tra IP đó nhận HTTP `403` trong khi truy cập từ IP khác vẫn hoạt động. Gỡ rule thử sau khi kiểm tra. [Thử và tinh chỉnh rule AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-testing.html).

Workshop ghi nhận **AWS WAF** của Macket ở chế độ **Count** tại lần kiểm tra. Bước **Block** ở trên là bài thực hành trên distribution của lab.
