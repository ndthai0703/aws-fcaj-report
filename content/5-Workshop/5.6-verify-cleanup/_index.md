---
title: "End-to-End Testing, Cost Check & Resource Cleanup"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### 1. Final Verification Checklist
| Test | What Was Checked | Status |
|---|---|---|
| Public & private routes | `/` and `/api/health` return `200`; `/api/family` blocks signed-out calls (`401/403`) | **Passed** |
| Account & profile isolation | Two Cognito accounts and two family profiles | **Passed** |
| Image Q&A & bounding box | Unseen sample photo, Vietnamese answer, and overlay toggle | **Passed** |
| Email reminder | Scheduled `UTC+7` dose, inbox delivery, no duplicates | **Passed** |
| Visit summary | Print preview with selected profile and appointment date | **Passed** |

### 2. Cost Check (Free Tier & Credits)
Under a 30-day trial workload (~20 users, 2,000 API calls = `4,000 GB-seconds` on API Lambda), usage stayed inside AWS Free Tier and $100 student credits (**$0.00 USD** out of pocket).

### 3. Manual Resource Cleanup
After taking all screenshots, I deleted the test resources in order from the AWS Console so nothing kept incurring usage:
1. **EventBridge:** Disabled and deleted the 1-minute reminder rule.
2. **CloudFront:** Disabled the distribution, waited for it to deploy, and deleted it.
3. **S3:** Emptied the bucket objects first, then deleted the bucket.
4. **Lambda, API Gateway & DynamoDB:** Deleted both Lambda functions, the HTTP API, and the DynamoDB table.
5. **ECR, Cognito & Parameter Store:** Deleted the ECR repository images/repo, Cognito User Pool, and `/medivqa-workshop/groq-api-key` parameter.
6. **Billing:** Checked **Billing and Cost Management** in `ap-southeast-1` to confirm `$0.00` active charges.

![AWS 5.6](/aws-fcaj-report/images/5-Workshop/5.5-api-cloudfront/aws_5-6-1.png)
![AWS 5.6](/aws-fcaj-report/images/5-Workshop/5.6-verify-cleanup/aws_5-6-2.png)
