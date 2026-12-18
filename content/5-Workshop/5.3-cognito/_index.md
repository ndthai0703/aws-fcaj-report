---
title: "User Authentication Setup (Amazon Cognito)"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### 1. Create a Cognito User Pool
1. Open the **Amazon Cognito** console in Singapore and click **Create user pool**.
2. Choose **Email** as the sign-in option and enable self-registration with email verification codes.
3. Under **App integration**, create a public **App client** (no client secret, since the frontend runs in the browser) and set up a Cognito hosted domain (e.g., `medivqa-workshop-auth`).
4. Note down the **User Pool ID**, **App Client ID**, and **Cognito Domain**—we will add these as environment variables in Lambda and in API Gateway's JWT authorizer.

### 2. Verify Account & Profile Isolation
After deploying the frontend, I registered two separate test accounts in incognito windows and created two family profiles under Account 1. Each profile only listed its own visits, and Account 2 could not access Account 1's records or S3 uploads.

![AWS Cognito](/aws-fcaj-report/images/5-Workshop/5.3-cognito/aws_cognito_1.png)
![AWS Cognito](/aws-fcaj-report/images/5-Workshop/5.3-cognito/aws_cognito_2.png)

