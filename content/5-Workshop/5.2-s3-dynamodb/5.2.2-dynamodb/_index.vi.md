---
title: "Amazon DynamoDB"
weight: 2.2
chapter: false
pre: " <b> 5.2.2. </b> "
---

1. Mở console **DynamoDB** và nhấn **Create table**.
2. Đặt **Table name** là `medivqa-history`, xác định partition key và sort key để nhóm các bản ghi theo người dùng Cognito và hồ sơ gia đình, đồng thời chọn chế độ dung lượng **On-demand** để không phát sinh chi phí dung lượng được cấp phát khi không sử dụng.
3. Nhấn **Create table** và chờ đến khi trạng thái chuyển sang **Active**.

![AWS DynamoDB](/aws-fcaj-report/images/5-Workshop/5.2-s3-dynamodb/5.2.2-dynamodb/aws_dynamodb.png)
