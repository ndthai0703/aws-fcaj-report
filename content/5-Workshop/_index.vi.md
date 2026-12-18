---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---


# Triển khai ứng dụng Web Hồ sơ sức khỏe gia đình và Hỏi đáp hình ảnh y tế Serverless trên AWS

#### Tổng quan

Workshop này hướng dẫn cách triển khai ứng dụng web **Family Health Records and Medical Image Q&A**. Sau khi hoàn thành, website tĩnh sẽ được phân phối qua CloudFront, Python API chạy dưới dạng container trên AWS Lambda phía sau API Gateway và Cognito, đồng thời worker nhắc nhở tùy chọn bằng EventBridge + SES sẵn sàng để kiểm thử.

#### Nội dung

1. [Tổng quan kiến trúc hệ thống](5.1-workshop-overview/)
2. **[Thiết lập bộ nhớ và cơ sở dữ liệu](5.2-s3-dynamodb/)**
   - [5.2.1. Amazon S3](5.2-s3-dynamodb/5.2.1-s3/)
   - [5.2.2. Amazon DynamoDB](5.2-s3-dynamodb/5.2.2-dynamodb/)
3. [Thiết lập xác thực người dùng bằng Amazon Cognito](5.3-cognito/)
4. **[Container image và backend serverless](5.4-ecr-lambda/)**
   - [5.4.1. Parameter Store và Amazon ECR](5.4-ecr-lambda/5.4.1-parameter-store-ecr/)
   - [5.4.2. Container AWS Lambda](5.4-ecr-lambda/5.4.2-lambda-container/)
5. [Định tuyến API và phân phối HTTPS bằng API Gateway và CloudFront](5.5-api-cloudfront/)
6. [Kiểm thử toàn bộ quy trình, kiểm tra chi phí và dọn dẹp tài nguyên](5.6-verify-cleanup/)
7. **[Lời nhắc dùng thuốc và giám sát hệ thống](5.7-reminders-cloudwatch/)**
   - [5.7.1. EventBridge và Amazon SES](5.7-reminders-cloudwatch/5.7.1-eventbridge-ses/)
   - [5.7.2. Xử lý lỗi bằng CloudWatch](5.7-reminders-cloudwatch/5.7.2-cloudwatch-debugging/)
