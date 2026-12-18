---
title: "Kiểm thử toàn bộ quy trình, kiểm tra chi phí và dọn dẹp tài nguyên"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### 1. Checklist kiểm tra cuối cùng
| Bài kiểm tra | Nội dung đã kiểm tra | Trạng thái |
|---|---|---|
| Route công khai và riêng tư | `/` và `/api/health` trả về `200`; `/api/family` chặn các yêu cầu khi chưa đăng nhập (`401/403`) | **Đạt** |
| Tách biệt tài khoản và hồ sơ | Hai tài khoản Cognito và hai hồ sơ gia đình | **Đạt** |
| Hỏi đáp hình ảnh và khung giới hạn | Ảnh mẫu chưa từng sử dụng, câu trả lời tiếng Việt và chức năng bật/tắt lớp phủ | **Đạt** |
| Email nhắc nhở | Lịch uống thuốc theo `UTC+7`, email đến hộp thư và không bị trùng lặp | **Đạt** |
| Tóm tắt lần khám | Bản xem trước khi in với hồ sơ và ngày hẹn được chọn | **Đạt** |

### 2. Kiểm tra chi phí (Free Tier và tín dụng)
Với khối lượng thử nghiệm trong 30 ngày (khoảng 20 người dùng và 2.000 lượt gọi API, tương đương `4,000 GB-seconds` trên API Lambda), mức sử dụng vẫn nằm trong AWS Free Tier và khoản tín dụng sinh viên 100 USD (**0,00 USD** phải trả trực tiếp).

### 3. Dọn dẹp tài nguyên thủ công
Sau khi chụp tất cả ảnh màn hình, tôi đã xóa các tài nguyên thử nghiệm theo thứ tự trong AWS Console để không phát sinh thêm chi phí sử dụng:
1. **EventBridge:** Tắt và xóa rule nhắc nhở chạy mỗi phút.
2. **CloudFront:** Tắt distribution, chờ quá trình triển khai hoàn tất rồi xóa distribution.
3. **S3:** Xóa các object trong bucket trước, sau đó xóa bucket.
4. **Lambda, API Gateway và DynamoDB:** Xóa hai Lambda function, HTTP API và DynamoDB table.
5. **ECR, Cognito và Parameter Store:** Xóa image/repository ECR, Cognito User Pool và parameter `/medivqa-workshop/groq-api-key`.
6. **Billing:** Kiểm tra **Billing and Cost Management** tại `ap-southeast-1` để xác nhận chi phí đang hoạt động là `$0.00`.

![AWS 5.6](/aws-fcaj-report/images/5-Workshop/5.5-api-cloudfront/aws_5-6-1.png)
![AWS 5.6](/aws-fcaj-report/images/5-Workshop/5.6-verify-cleanup/aws_5-6-2.png)
