---
title: "EventBridge + Amazon SES"
weight: 7.1
chapter: false
pre: " <b> 5.7.1. </b> "
---

1. Open **Amazon SES** in `ap-southeast-1` → **Verified identities**, and verify both the sender email and the test recipient email (required in SES sandbox mode).
2. Create a second lightweight Lambda function (`medivqa-reminder-worker`) with `TABLE`, `POOL`, and `SENDER` environment variables plus permissions to read/update DynamoDB, look up Cognito emails, and call `ses:SendEmail`.
3. Open **Amazon EventBridge → Rules → Create rule**, choose **Schedule** (`rate(1 minute)`), and target the reminder Lambda.
4. On the app, I uploaded a sample prescription, adjusted a suggested time, saved the schedule, and confirmed the email arrived in the test inbox at the scheduled `UTC+7` minute without duplicate sends.

![AWS ReminderWorker](/aws-fcaj-report/images/5-Workshop/5.7-reminders-cloudwatch/5.7.1-eventbridge-ses/aws_5-7-1.png)
![AWS ReminderWorker](/aws-fcaj-report/images/5-Workshop/5.7-reminders-cloudwatch/5.7.1-eventbridge-ses/aws_5-7-2.png)
![AWS ReminderWorker](/aws-fcaj-report/images/5-Workshop/5.7-reminders-cloudwatch/5.7.1-eventbridge-ses/aws_5-7-3.png)
