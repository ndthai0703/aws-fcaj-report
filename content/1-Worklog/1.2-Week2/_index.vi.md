---
title: "Nhật ký công việc Tuần 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Hiểu những gì chạy trên máy chủ và những gì có thể được phân phối dưới dạng tệp.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Mở CloudShell và kiểm tra thư mục làm việc. <br> - Sử dụng `pwd` và `ls` để tìm tệp đã tải lên trước khi chạy bất kỳ lệnh nào. | 05/10/2026 | 05/10/2026 | [CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/getting-started.html) |
| 3 | - Xem lại các bước khởi chạy một EC2 instance thực hành. <br> - Xác định AMI, loại instance và key pair trên màn hình khởi chạy. | 06/10/2026 | 06/10/2026 | [Khởi chạy EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-launch-tutorials.html) |
| 4 | - Kiểm tra cách một ứng dụng lắng nghe trên một cổng cục bộ. <br> - So sánh cổng đang lắng nghe với inbound rule của instance kiểm thử. | 07/10/2026 | 07/10/2026 | [Quy tắc bảo mật](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) <br> <br> [Khởi chạy EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-launch-tutorials.html) |
| 5 | - Tải một tệp mẫu lên S3 bucket riêng tư trong phòng thực hành. <br> - Tải object xuống lại và so sánh kích thước với tệp cục bộ. | 08/10/2026 | 08/10/2026 | [Tải lên S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html) <br> <br> [Object keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-keys.html) |
| 6 | - So sánh đường dẫn tệp cục bộ với object key của S3. <br> - Sử dụng cùng một tên tệp dưới hai prefix và ghi lại cả hai key. | 09/10/2026 | 09/10/2026 | [Object keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-keys.html) |

### Kết quả đạt được tuần 2:

Một S3 object có một key. Một EC2 instance chạy một chương trình. Việc minh họa cả hai giúp tôi hiểu điều gì xảy ra khi một người mở một liên kết.


