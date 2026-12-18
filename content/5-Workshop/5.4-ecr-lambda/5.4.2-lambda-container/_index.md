---
title: "AWS Lambda Container"
weight: 4.2
chapter: false
pre: " <b> 5.4.2. </b> "
---

1. Open **AWS Lambda** → **Create function** → choose **Container image**.
2. Name it `medivqa-workshop-api`, select `x86_64`, and browse for the ECR image pushed in step 5.4.1.
3. Under **Configuration → General configuration**, set **Memory** to `1024 MB` and **Timeout** to `30 seconds`.
4. Under **Configuration → Permissions**, attach policies to the execution role allowing access to the S3 bucket, DynamoDB table, and `ssm:GetParameter` for `/medivqa-workshop/groq-api-key`.
5. Under **Configuration → Environment variables**, add:
   - `S3_BUCKET`, `DDB_TABLE`
   - `COGNITO_ISSUER`, `COGNITO_CLIENT_ID`, `COGNITO_DOMAIN`
   - `VLM_MODE=qwen-api`, `QWEN_BASE_URL`, `QWEN_MODEL`, `QWEN_KEY_PARAMETER`

![AWS ECR Lambda](/aws-fcaj-report/images/5-Workshop/5.4-ecr-lambda/5.4.2-lambda-container/aws_ecr_lambda.png)