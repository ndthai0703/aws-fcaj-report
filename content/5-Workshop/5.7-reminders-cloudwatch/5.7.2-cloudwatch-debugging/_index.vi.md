---
title: "Xử lý lỗi bằng CloudWatch"
weight: 7.2
chapter: false
pre: " <b> 5.7.2. </b> "
---

Sau khi triển khai một bản cập nhật, website CloudFront trả về lỗi **HTTP 500** mặc dù Lambda vẫn đang hoạt động. Tôi mở **CloudWatch → Log groups → `/aws/lambda/medivqa-workshop-api`**, kiểm tra log stream mới nhất và phát hiện lỗi quyền Python khi cố đọc `/app/web/server.py`. Việc thêm `chmod -R a+rX /app` vào `Dockerfile`, đẩy image mới lên ECR và cập nhật image cho Lambda đã khắc phục ngay lỗi 500.

![AWS CloudWatch](/aws-fcaj-report/images/5-Workshop/5.7-reminders-cloudwatch/5.7.2-cloudwatch-debugging/aws_cloudwatch_1.png)
![AWS CloudWatch](/aws-fcaj-report/images/5-Workshop/5.7-reminders-cloudwatch/5.7.2-cloudwatch-debugging/aws_cloudwatch_2.png)
