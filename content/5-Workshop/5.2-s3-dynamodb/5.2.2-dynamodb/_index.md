---
title: "Amazon DynamoDB"
weight: 2.2
chapter: false
pre: " <b> 5.2.2. </b> "
---

1. Open the **DynamoDB** console and click **Create table**.
2. Set **Table name** to `medivqa-history`, define the partition key and sort key to group records by Cognito user and family profile, and select **On-demand** capacity mode so there is no idle provisioned cost.
3. Click **Create table** and wait until the status turns **Active**.

![AWS DynamoDB](/aws-fcaj-report/images/5-Workshop/5.2-s3-dynamodb/5.2.2-dynamodb/aws_dynamodb.png)
