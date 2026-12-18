---
title: "Amazon S3"
weight: 2.1
chapter: false
pre: " <b> 5.2.1. </b> "
---

1. Open the **Amazon S3** console in `ap-southeast-1` and click **Create bucket**.
2. Enter a globally unique bucket name (e.g., `medivqa-workshop-storage`) and keep **Block all public access** checked—CloudFront will read the static website files privately via OAC later.
3. Upload the static frontend files (`web/index.html`, `web/app.js`, `web/app.css`, etc.) into the `web/` prefix, and keep `uploads/` and `family/` prefixes reserved for private user photos.

![AWS S3](/aws-fcaj-report/images/5-Workshop/5.2-s3-dynamodb/5.2.1-s3/aws_s3_1.png)
![AWS S3](/aws-fcaj-report/images/5-Workshop/5.2-s3-dynamodb/5.2.1-s3/aws_s3_2.png)

