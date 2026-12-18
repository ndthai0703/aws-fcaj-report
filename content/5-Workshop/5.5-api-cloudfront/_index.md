---
title: "API Routing & HTTPS Delivery (API Gateway and CloudFront)"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### 1. Create the HTTP API in Amazon API Gateway
1. Open **API Gateway** in `ap-southeast-1` → **Create API** → choose **HTTP API**.
2. Add an integration pointing to the `medivqa-workshop-api` Lambda function (payload format `2.0`).
3. Under **Authorization**, create a **JWT Authorizer** using the Cognito User Pool Issuer URL and App Client ID as the audience.
4. Configure the routes:
   - **Public routes (no authorizer):** `GET /api/health`, `GET /api/auth-config`, `GET /api/dataset`.
   - **Protected routes (JWT authorizer attached):** `/api/family`, `/api/history`, and `ANY /api/{proxy+}`.

### 2. Create the CloudFront Distribution
1. Open **CloudFront** → **Create distribution**.
2. Set the first **Origin** to the S3 bucket, select **Origin access control (OAC)**, and paste the generated bucket policy into **S3 → Permissions → Bucket policy**. Set **Default root object** to `index.html` and map the **Default (`*`)** behavior to S3 (`web/`).
3. Add a second **Origin** pointing to the API Gateway endpoint URL, then create a second **Behavior** for path pattern `/api/*` with caching disabled and `Authorization` headers forwarded.

### 3. Test the Live Website and Vision Model
I opened the CloudFront URL (`*.cloudfront.net`), signed in with Cognito, uploaded a sample photo outside the 35 reference images, and asked a question in Vietnamese. The app displayed the answer next to the original photo and rendered the bounding-box overlay properly (which can also be toggled off if the model mislabels a body part).

![AWS API CLoudFront](/aws-fcaj-report/images/5-Workshop/5.5-api-cloudfront/aws_cf_1.png)
![AWS API CLoudFront](/aws-fcaj-report/images/5-Workshop/5.5-api-cloudfront/aws_cf_2.png)
![AWS API CLoudFront](/aws-fcaj-report/images/5-Workshop/5.5-api-cloudfront/aws_cf_3.png)
