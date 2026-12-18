---
title: "System Architecture Overview"
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Workshop Overview

Instead of renting an EC2 instance that runs 24/7, I built the app on serverless AWS services in `ap-southeast-1` (Singapore):

- **Amazon CloudFront + Amazon S3:** CloudFront serves the static frontend (`web/`) over HTTPS using Origin Access Control (OAC), while private family uploads stay isolated in `uploads/` and `family/`.
- **Amazon Cognito + API Gateway (HTTP API):** Cognito manages sign-up/sign-in and issues JWT tokens. API Gateway verifies those tokens before passing private requests (`/api/family`, `/api/history`) to Lambda.
- **Amazon ECR + AWS Lambda (Container):** Runs the Python backend (`web/server.py` with Lambda Web Adapter on port `8080`) packaged as a Docker image.
- **Amazon DynamoDB + SSM Parameter Store:** DynamoDB stores profiles, visits, chats, and reminder statuses; Parameter Store holds the external vision model API key (`SecureString`).
- **Amazon EventBridge + Amazon SES (Optional):** Checks due medication reminders every minute and emails verified Cognito users.

![AWS Architecture](/aws-fcaj-report/images/5-Workshop/5.1-workshop-overview/architecture_aws.png)
