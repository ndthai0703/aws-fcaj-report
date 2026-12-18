---
title: "Parameter Store và Amazon ECR"
weight: 4.1
chapter: false
pre: " <b> 5.4.1. </b> "
---

### 1. Lưu khóa Vision API trong Parameter Store
1. Mở **AWS Systems Manager → Parameter Store** và nhấn **Create parameter**.
2. Đặt tên là `/medivqa-workshop/groq-api-key`, chọn kiểu **SecureString**, dán khóa API rồi lưu lại để thông tin bí mật không nằm trong mã nguồn hoặc biến môi trường dạng văn bản thuần.

### 2. Đẩy Docker image lên Amazon ECR
1. Mở **Amazon ECR** trong console và tạo một repository riêng tư có tên `medivqa-workshop-registry`.
2. Nhấn **View push commands** trên trang repository, sau đó build và push `deploy/serverless/Dockerfile` (chứa `web/server.py` và `aws-lambda-adapter:1.1.0`) từ máy cục bộ:
   ```bash
   docker build -f deploy/serverless/Dockerfile -t medivqa-workshop-registry .
   docker push 053650398807.dkr.ecr.ap-southeast-1.amazonaws.com/medivqa-workshop-registry:latest
   ```

![AWS ECR](/aws-fcaj-report/images/5-Workshop/5.4-ecr-lambda/5.4.1-parameter-store-ecr/aws_ecr.png)
