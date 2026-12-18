---
title: "Parameter Store & Amazon ECR"
weight: 4.1
chapter: false
pre: " <b> 5.4.1. </b> "
---

### 1. Store the Vision API Key in Parameter Store
1. Open **AWS Systems Manager → Parameter Store** and click **Create parameter**.
2. Name it `/medivqa-workshop/groq-api-key`, select **SecureString**, paste the API key, and save it so secrets never sit inside source code or plain environment variables.

### 2. Push the Docker Image to Amazon ECR
1. Open **Amazon ECR** in the console and create a private repository named `medivqa-workshop-registry`.
2. Click **View push commands** on the repository page, then build and push `deploy/serverless/Dockerfile` (which bundles `web/server.py` and `aws-lambda-adapter:1.1.0`) from my local machine:
   ```bash
   docker build -f deploy/serverless/Dockerfile -t medivqa-workshop-registry .
   docker push 053650398807[.dkr.ecr.ap-southeast-1.amazonaws.com/medivqa-workshop-registry:latest](https://.dkr.ecr.ap-southeast-1.amazonaws.com/medivqa-workshop-registry:latest)

![AWS ECR](/aws-fcaj-report/images/5-Workshop/5.4-ecr-lambda/5.4.1-parameter-store-ecr/aws_ecr.png)