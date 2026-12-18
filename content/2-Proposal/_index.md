---
title: "Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# A Serverless AWS Solution for Family Health Records and Medical Image Q&A

### 1. Project overview
A family member often keeps a photo of a prescription, a separate note about symptoms and a reminder on a calendar. If two people in the family visit the same clinic, it can be hard to tell which photo belongs to which visit.

I chose to build Medical VQA, a family health website for Vietnamese speakers. A user picks a profile, opens a visit and asks a question about a photo. They can save a follow-up question and take it to their next appointment.

### 2. Objectives
### What’s the Problem?

In most families, medical stuff like prescriptions, test results, and doctor notes just sits randomly in phone galleries or paper folders. If two people in the same house go to the same clinic, it gets messy fast—you forget which photo belongs to which visit, or lose track of what you wanted to ask the doctor next time. Even if you throw a photo into a normal AI chat, it doesn't separate family profiles, save the picture next to the conversation, or let you double-check a scanned schedule before setting a reminder.

### The Solution

I built **Medical VQA on AWS**, a serverless web app for Vietnamese-speaking families. After signing in with **Amazon Cognito**, you pick a family member's profile, open or upload a medical image, and ask a question in Vietnamese. My Python backend (`web/server.py`) runs in a Docker container on **AWS Lambda** via **Amazon ECR**, sends the photo and question to an external vision model (**Qwen3-VL** or **Groq**), and shows the answer plus a bounding box right next to the original picture. Users can also check a scanned prescription before saving email reminders (handled by **Amazon EventBridge** and **Amazon SES**) and print out a visit summary before going to the clinic.

### Benefits and Return on Investment
Instead of digging through chat history or phone albums before an appointment, everything stays grouped by person and visit date. Going serverless in the Singapore region (`ap-southeast-1`) also means I don't pay for an EC2 server sitting idle all day. For a 30-day test run with about 20 users and 2,000 API calls, the AWS bill comes out to **$0.00 USD** out of pocket since it stays inside the Free Tier and my $100 student credit (the external AI model API is billed separately).

### 3. Solution Architecture
Everything runs in `ap-southeast-1` (Singapore) behind one **Amazon CloudFront** URL. Static files load from **Amazon S3** using Origin Access Control, while `/api/*` calls go to **Amazon API Gateway** (HTTP API). Private routes check the user's Cognito JWT token first, then pass the request to the Python **AWS Lambda** container. Lambda reads and writes visit data in **Amazon DynamoDB**, keeps private uploads in a separate S3 path, and grabs the AI provider key from **Systems Manager Parameter Store**. If email reminders are turned on, **EventBridge** pings a second Lambda every minute to send due reminders via **Amazon SES**.

![AWS Architecture](/aws-fcaj-report/images/2-Proposal/architecture_aws.png)

### AWS Services Used
- **CloudFront & S3**: CloudFront serves the site over HTTPS and routes `/api/*` traffic. S3 keeps the public `web/` files separate from private `uploads/` and `family/` folders.
- **Cognito & API Gateway**: Cognito handles sign-up/sign-in and gives out JWT tokens. API Gateway checks those tokens on private routes like `/api/family` and `/api/history`.
- **Lambda, ECR & Parameter Store**: My Python backend runs as a container image pushed to ECR. The external vision API key is saved as a `SecureString` in Parameter Store instead of hardcoding it.
- **DynamoDB**: Stores family profiles, visits, chat history, and whether a reminder email was sent.
- **EventBridge & SES (Optional)**: Runs a 1-minute check for due medication reminders and emails the verified Cognito address.
- **CloudShell, CloudFormation & CloudWatch**: Used for running `deploy.sh`, managing `stack.yaml` / `registry.yaml`, and checking logs when things break.

### Component Design
The frontend has 4 main tabs (Image Q&A, Family Records, Reminders, and Visit Summary) that work on both desktop and phone screens. On the backend, Cognito only tells me *which account* signed in, so I still have to tie every DynamoDB record and S3 key to the selected family profile. When a user asks about an image, Lambda calls Qwen3-VL or Groq and returns both the Vietnamese text and the box coordinates so the user can toggle the box on or off to verify it.

---

### 4. Technical Implementation

**Implementation Phases**
- **Weeks 1–4 (AWS Basics):** Practiced IAM roles, private S3 buckets, VPC subnets, and reading CloudWatch logs.
- **Weeks 5–6 (Prototype):** Tested `web/server.py` locally against 35 sample images and 235 reference questions, making sure it could handle a brand-new unseen photo.
- **Weeks 7–8 (API & Containers):** Added image preview handling and HTTP 429 rate-limit retries, then packed the Python API into Docker and pushed it to ECR behind API Gateway.
- **Weeks 9–12 (Auth, Deploy & Fixes):** Hooked up Cognito JWT checks, tested profile isolation in DynamoDB, deployed to CloudFront/S3 (and fixed an HTTP 500 file permission error on `/app/web/server.py`), then tested EventBridge + SES reminders and cleaned up test resources.

**Technical Requirements**
I needed Python, Docker, Lambda Web Adapter, and AWS CLI/CloudShell to build and push the container via `deploy/serverless/deploy.sh`. On the AWS side, it took setting up S3 OAC, HTTP API JWT authorizers, DynamoDB partition/sort keys for multi-profile ownership, Parameter Store, and SES sandbox verification. Outside AWS, it relies on a Groq or Qwen3-VL API key that supports vision input.

---

### 5. Timeline & Milestones
- **26 Sep – 23 Oct (Weeks 1–4):** Account setup, Singapore region check, IAM, S3, VPC, and CloudWatch practice.
- **24 Oct – 6 Nov (Weeks 5–6):** Project proposal, budget estimate, and local Qwen3-VL prototype.
- **7 Nov – 20 Nov (Weeks 7–8):** External model error handling, Dockerfile setup, ECR push, and API Gateway routing.
- **21 Nov – 4 Dec (Weeks 9–10):** Cognito sign-in, DynamoDB isolation tests, CloudFront publishing, and debugging HTTP 500 in CloudWatch.
- **5 Dec – 19 Dec (Weeks 11–12):** Mobile layout checks, EventBridge + SES email tests, final demo, and stack cleanup.

### 6. Budget Estimation
Based on AWS Singapore (`ap-southeast-1`) pricing and Free Tier allowances, here is the estimated cost for a 30-day trial workload (about 20 active users and 2,000 API calls):

### Infrastructure Costs

- **S3 & CloudFront:** 1 GB stored, 2,000 reads, 2 GB traffic — **$0.00/month** (Free Tier).
- **Amazon ECR:** 0.5 GB container image — **$0.00/month** under Free Tier (about $0.05/month after).
- **API Gateway & API Lambda:** 2,000 HTTP requests and 2,000 Lambda calls (4,000 GB-s) — **$0.00/month** (Free Tier).
- **EventBridge & Reminder Lambda (Optional):** Running every minute hits 43,200 checks/month (5,400 GB-s) — **$0.00/month** (Free Tier), though I turn this rule off right after testing.
- **DynamoDB, SES & CloudWatch:** 5,000 reads, 1,000 writes, 100 test emails, 0.1 GB logs — **$0.00/month** (Free Tier).

Total AWS cost: **$0.00/month** out of pocket (covered by Free Tier and $100 student credits). External AI calls (~200 test questions) are tracked separately with the model provider.

### 7. Risk Assessment
- **Profile mix-up & privacy:** I only use fake profiles and sample images during testing, and I check every private route with two separate Cognito accounts to make sure records stay isolated.
- **AI mistakes & rate limits:** Since the vision model can misread an image or hit HTTP 429 limits, the UI keeps the original photo open so users can verify or edit details before saving, and keeps their question on screen to retry.
- **Extra AWS costs:** Leaving the 1-minute EventBridge rule or old ECR images running can eat up credits, so I turn the schedule off after testing and delete unused stacks.
