---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# INTRODUCING FILTERED EXPORT FROM AMAZON DYNAMODB TO AMAZON S3

This article from the AWS Database Blog introduces a feature that allows users to export selected data from Amazon DynamoDB to Amazon S3. It explains how developers can recover specific records after a deployment error and manage large amounts of data more efficiently.

Key takeaways:

* **Selective data export**: Users can choose specific records and attributes to export based on their needs.
* **Data recovery:** The article demonstrates how to identify approximately 48,000 affected records in a 4 TB database.
* **Incremental export:** Developers can retrieve records that changed during a specific period.
* **Application performance:** The export process uses Point-in-Time Recovery (PITR) backups without consuming the live table's read capacity.
* **Data privacy:** Sensitive information, such as customer email addresses and phone numbers, can be excluded before sharing exported data.

![Ảnh minh họa](/aws-fcaj-report/images/3-BlogsPosted/3.1-Blog1/hinh-anh.png)

[Original article link: Introducing filtered export from Amazon DynamoDB to Amazon S3](https://aws.amazon.com/blogs/database/introducing-filtered-export-from-amazon-dynamodb-to-amazon-s3/)