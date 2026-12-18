---
title: "CloudWatch Debugging"
weight: 7.2
chapter: false
pre: " <b> 5.7.2. </b> "
---

After deploying one update, the CloudFront site returned **HTTP 500** even though Lambda was running. I opened **CloudWatch → Log groups → `/aws/lambda/medivqa-workshop-api`**, checked the latest log stream, and found a Python permission error trying to read `/app/web/server.py`. Adding `chmod -R a+rX /app` in the `Dockerfile`, pushing a new image to ECR, and updating the Lambda image fixed the 500 error immediately.

![AWS CloudWatch](/aws-fcaj-report/images/5-Workshop/5.7-reminders-cloudwatch/5.7.2-cloudwatch-debugging/aws_cloudwatch_1.png)
![AWS CloudWatch](/aws-fcaj-report/images/5-Workshop/5.7-reminders-cloudwatch/5.7.2-cloudwatch-debugging/aws_cloudwatch_2.png)
