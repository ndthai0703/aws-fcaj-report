---
title: "Container AWS Lambda"
weight: 4.2
chapter: false
pre: " <b> 5.4.2. </b> "
---

1. Mở **AWS Lambda** → **Create function** → chọn **Container image**.
2. Đặt tên hàm là `medivqa-workshop-api`, chọn kiến trúc `x86_64` và chọn Docker image ECR đã được đẩy lên ở bước 5.4.1.
3. Trong **Configuration → General configuration**, đặt **Memory** là `1024 MB` và **Timeout** là `30 seconds`.
4. Trong **Configuration → Permissions**, gắn các policy cho execution role để cho phép truy cập S3 bucket, DynamoDB table và quyền `ssm:GetParameter` đối với `/medivqa-workshop/groq-api-key`.
5. Trong **Configuration → Environment variables**, thêm các biến:
   - `S3_BUCKET`, `DDB_TABLE`
   - `COGNITO_ISSUER`, `COGNITO_CLIENT_ID`, `COGNITO_DOMAIN`
   - `VLM_MODE=qwen-api`, `QWEN_BASE_URL`, `QWEN_MODEL`, `QWEN_KEY_PARAMETER`

![AWS ECR Lambda](/aws-fcaj-report/images/5-Workshop/5.4-ecr-lambda/5.4.2-lambda-container/aws_ecr_lambda.png)
