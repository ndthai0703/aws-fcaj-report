---
title: "Tổng quan kiến trúc hệ thống"
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Tổng quan workshop

Thay vì thuê một máy chủ EC2 chạy 24/7, tôi xây dựng ứng dụng bằng các dịch vụ AWS serverless tại `ap-southeast-1` (Singapore):

- **Amazon CloudFront + Amazon S3:** CloudFront phân phối frontend tĩnh (`web/`) qua HTTPS bằng Origin Access Control (OAC), trong khi các tệp tải lên riêng tư của gia đình được tách biệt trong `uploads/` và `family/`.
- **Amazon Cognito + API Gateway (HTTP API):** Cognito quản lý việc đăng ký/đăng nhập và cấp JWT token. API Gateway xác minh các token này trước khi chuyển những yêu cầu riêng tư (`/api/family`, `/api/history`) đến Lambda.
- **Amazon ECR + AWS Lambda (Container):** Chạy backend Python (`web/server.py` sử dụng Lambda Web Adapter trên cổng `8080`) được đóng gói dưới dạng Docker image.
- **Amazon DynamoDB + SSM Parameter Store:** DynamoDB lưu hồ sơ, các lần khám, cuộc trò chuyện và trạng thái lời nhắc; Parameter Store lưu khóa API của mô hình thị giác bên ngoài dưới dạng `SecureString`.
- **Amazon EventBridge + Amazon SES (Tùy chọn):** Kiểm tra các lời nhắc dùng thuốc đến hạn mỗi phút và gửi email đến những người dùng Cognito đã xác thực.

![Kiến trúc AWS](/aws-fcaj-report/images/5-Workshop/5.1-workshop-overview/architecture_aws.png)
