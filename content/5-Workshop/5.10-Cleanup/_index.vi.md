---
title: "Dọn dẹp tài nguyên"
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
---

Sau khi hoàn tất demo, sao lưu dữ liệu và ảnh cần giữ. Xác nhận đúng tài khoản, Region **Asia Pacific (Singapore)** và tên hoặc tag của từng tài nguyên demo. Kiểm tra thêm các trang toàn cục của **AWS WAF**, **Amazon CloudFront** và **Amazon Route 53**. Với tài nguyên dùng chung, chỉ gỡ phần cấu hình dành cho demo.

Trước khi xóa, tắt lịch thu thập trong **Amazon EventBridge Scheduler**, tắt các lịch và webhook dành riêng cho demo trong Apify, đồng thời tạm dừng luồng triển khai tự động trên GitHub Actions nếu luồng đó còn trỏ đến môi trường demo. Chờ các lượt đang chạy kết thúc hoặc hủy chúng.

### Thứ tự dọn dẹp

Bảng ưu tiên các nguồn chi phí lớn trong demo Macket. Nếu cấu hình của bạn khác, đối chiếu [mục dự toán](../5.9-cost/5.9.1-estimate/) và số liệu trong **AWS Cost Explorer** để điều chỉnh thứ tự.

| Ưu tiên | Dịch vụ | Cách dọn và khoản cần kiểm tra |
| ---: | --- | --- |
| 1 | **Amazon RDS for PostgreSQL** | Vào **RDS → Databases**, chọn DB demo, tắt *Deletion protection* nếu đang bật rồi chọn **Actions → Delete**. Chỉ tạo snapshot cuối hoặc giữ backup tự động nếu cần khôi phục. Sau khi DB bị xóa, kiểm tra **Snapshots** và **Automated backups → Retained**, kể cả các bản sao ở Region khác nếu có. Snapshot và backup giữ lại có thể tiếp tục phát sinh phí. [Hướng dẫn xóa DB](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html) |
| 2 | **Amazon EC2** và **Amazon EBS** | Vào **EC2 → Instances → Instance state → Terminate instance**. Sau đó kiểm tra **Volumes**, **Snapshots** và **AMIs**. Xóa volume demo còn sót, hủy đăng ký AMI demo và xóa snapshot liên quan nếu đã xác nhận không cần giữ. Elastic IP được kiểm tra ở bước tiếp theo về mạng. [Hướng dẫn terminate EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html) |
| 3 | **AWS WAF** | Trong **WAF & Shield**, mở web ACL của demo. Chọn **Global (CloudFront)** nếu ACL gắn với distribution. Gỡ liên kết với tài nguyên, rồi xóa ACL nếu chỉ dùng cho demo. Kiểm tra ACL đã biến mất vì gỡ liên kết chỉ bỏ bảo vệ trên tài nguyên. [Hướng dẫn xóa web ACL](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-deleting.html) |
| 4 | **Amazon VPC** và địa chỉ IPv4 công khai | Xóa NAT gateway và interface endpoint riêng của demo nếu đã tạo. Vào **EC2 → Elastic IPs** và giải phóng địa chỉ demo không dùng, kể cả địa chỉ vừa tách khỏi NAT gateway. Xóa endpoint và cấu hình mạng riêng của demo sau khi dịch vụ phụ thuộc đã được dọn. Với VPC mặc định hoặc dùng chung, kiểm tra phụ thuộc trước khi gỡ từng thành phần demo. [Hướng dẫn xóa NAT gateway](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-working-with.html) |
| 5 | **Amazon CloudWatch** và **AWS CloudTrail** | Trong **CloudWatch → Log groups**, xóa log group demo không cần lưu hoặc đặt thời hạn lưu giữ phù hợp. Dọn dashboard, alarm, hoặc cấu hình thu thập metric riêng của demo nếu có. Với **CloudTrail**, dọn trail hoặc event data store đã tạo riêng nếu không còn dùng, rồi kiểm tra bucket chứa log. |
| 6 | **Amazon Route 53** | Xóa bản ghi DNS dành riêng cho demo. Nếu hosted zone cũng chỉ dùng cho demo, xóa các bản ghi ngoài NS/SOA mặc định rồi xóa hosted zone. Nếu muốn ngừng gia hạn tên miền, kiểm tra cài đặt tự động gia hạn tại nhà đăng ký. Giữ các bản ghi đang phục vụ website hoặc báo cáo submission. [Hướng dẫn xóa hosted zone](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/DeleteHostedZone.html) |
| 7 | **Amazon CloudFront** | Trong **Distributions**, chọn distribution demo, nhấn **Disable**, chờ thay đổi triển khai xong rồi chọn **Delete**. Nếu distribution còn phục vụ website hoặc báo cáo, chỉ gỡ behavior và origin riêng của demo. [Hướng dẫn xóa distribution](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowToDeleteDistribution.html) |
| 8 | **Amazon S3** và **Amazon ECR** | Làm rỗng bucket demo rồi xóa bucket. Nếu bật versioning, kiểm tra cả phiên bản cũ và delete marker. Hủy tải multipart chưa hoàn tất nếu có. Trong **ECR → Repositories**, xóa image hoặc repository dành riêng cho demo sau khi các workload ngừng dùng chúng. [Hướng dẫn làm rỗng bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html) |
| 9 | **AWS Lambda**, **Amazon EventBridge Scheduler** và **AWS Secrets Manager** | Xóa lịch đã tắt và hàm Lambda demo. Kiểm tra log group của hàm. Nếu đã tạo secret riêng, chọn lên lịch xóa sau khi xác nhận mọi ứng dụng dùng secret đó đã dừng. |
| 10 | **AWS Systems Manager**, **AWS IAM** và dịch vụ ngoài | Dọn tài liệu hoặc lịch chạy Systems Manager, role, policy và thông tin xác thực chỉ dùng cho demo. Với **Amazon Bedrock** hoặc dịch vụ ngoài như OpenAI API và Apify, kiểm tra cấu hình riêng đã tạo, dừng các tác vụ định kỳ và kiểm tra gói trả phí hoặc tài nguyên đặt trước nếu có. |

### Kiểm tra sau khi dọn

1. Kiểm tra **RDS**, **EC2**, **EBS**, NAT gateway, Elastic IP và các tài nguyên toàn cục trong Console. Nếu đã thử ở Region khác, kiểm tra ở đó nữa.
2. Vào **Billing and Cost Management → Bills** để xem chi phí theo dịch vụ và Region. Trong **Cost Explorer**, lọc theo ngày và nhóm theo **Service** để tìm chi phí sử dụng mới sau ngày dọn. Kiểm tra lại sau khi dữ liệu cập nhật vì báo cáo có độ trễ và phí đã ghi nhận trước khi dọn vẫn xuất hiện. [Hướng dẫn Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
