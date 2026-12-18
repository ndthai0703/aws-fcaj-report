---
title: "Hướng dẫn thực hành"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---


# Triển khai ứng dụng web serverless Hồ sơ sức khỏe gia đình và Hỏi đáp hình ảnh y tế trên AWS

#### Tổng quan

Hướng dẫn thực hành này trình bày cách triển khai ứng dụng web **Hồ sơ sức khỏe gia đình và Hỏi đáp hình ảnh y tế**. Sau khi hoàn thành, website tĩnh sẽ được phân phối qua CloudFront, Python API chạy dưới dạng container trên AWS Lambda phía sau API Gateway và Cognito, đồng thời worker gửi lời nhắc tùy chọn bằng EventBridge + SES sẵn sàng để kiểm thử.

#### Nội dung

1. [Tổng quan kiến trúc hệ thống](5.1-workshop-overview/)
2. [Thiết lập bộ nhớ và cơ sở dữ liệu](5.2-s3-dynamodb/)
3. [Thiết lập xác thực người dùng bằng Amazon Cognito](5.3-cognito/)
4. [Ảnh container và backend serverless](5.4-ecr-lambda/)
5. [Định tuyến API và phân phối HTTPS bằng API Gateway và CloudFront](5.5-api-cloudfront/)
6. [Kiểm thử toàn bộ quy trình, kiểm tra chi phí và dọn dẹp tài nguyên](5.6-verify-cleanup/)
7. [Lời nhắc dùng thuốc và giám sát hệ thống](5.7-reminders-cloudwatch/)

