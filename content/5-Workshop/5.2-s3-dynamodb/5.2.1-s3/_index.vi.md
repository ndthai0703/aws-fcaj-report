---
title: "Amazon S3"
weight: 2.1
chapter: false
pre: " <b> 5.2.1. </b> "
---

1. Mở console **Amazon S3** tại `ap-southeast-1` và nhấn **Create bucket**.
2. Nhập tên bucket duy nhất trên toàn cầu (ví dụ: `medivqa-workshop-storage`) và giữ tùy chọn **Block all public access** được bật. Sau đó CloudFront sẽ đọc các tệp website tĩnh thông qua OAC một cách riêng tư.
3. Tải các tệp frontend tĩnh (`web/index.html`, `web/app.js`, `web/app.css`, v.v.) lên prefix `web/`, đồng thời giữ các prefix `uploads/` và `family/` dành riêng cho ảnh riêng tư của người dùng.

![AWS S3](/aws-fcaj-report/images/5-Workshop/5.2-s3-dynamodb/5.2.1-s3/aws_s3_1.png)
![AWS S3](/aws-fcaj-report/images/5-Workshop/5.2-s3-dynamodb/5.2.1-s3/aws_s3_2.png)
