---
title: "Nhật ký công việc Tuần 9"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Tách biệt quyền sở hữu tài khoản với thành viên gia đình đang được chọn.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Ánh xạ quy trình đăng ký và đăng nhập vào Cognito user pool. <br> - Theo dõi bước xác minh qua email và xác định user pool cùng app client. | 23/11/2026 | 23/11/2026 | [Cognito email](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-email.html) |
| 3 | - Phác thảo mối liên kết giữa một tài khoản, một hồ sơ và một lần khám. <br> - Vẽ ví dụ với hai thành viên gia đình và một lần khám riêng cho mỗi người. | 24/11/2026 | 24/11/2026 | [Mô hình dữ liệu](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-schemas.html) |
| 4 | - Kiểm tra những đường dẫn S3 lưu trữ tệp web và các tệp tải lên riêng tư. <br> - Kiểm tra để đảm bảo tệp đính kèm riêng tư không thể được truy cập thông qua web prefix. | 25/11/2026 | 25/11/2026 | [S3 origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) <br> <br> [Object keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-keys.html) |
| 5 | - Xem lại các bản ghi DynamoDB được dùng cho chat và lịch hẹn. <br> - Theo dõi một câu hỏi đã lưu trở về lần khám và đúng hồ sơ tương ứng. | 26/11/2026 | 26/11/2026 | [Table keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) <br> <br> [Mô hình dữ liệu](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-schemas.html) |
| 6 | - Chuẩn bị hai tài khoản kiểm thử để kiểm tra quyền truy cập. <br> - Liệt kê response dự kiến khi một khách truy cập chưa đăng nhập mở private route. | 27/11/2026 | 27/11/2026 | [JWT checks](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) |

### Kết quả đạt được tuần 9:

Tôi phải phân biệt rõ hai khái niệm: ai là người đăng nhập và người đó đang xem lần khám của ai. Sự khác biệt này rất quan trọng khi một gia đình dùng chung một tài khoản.


