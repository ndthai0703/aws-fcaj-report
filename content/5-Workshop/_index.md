---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Deploying a Serverless Family Health & Medical Image Q&A Web App on AWS

#### Overview

This workshop walks through how I deployed the **Family Health Records and Medical Image Q&A** web app. By the end of these steps, the static website is live on CloudFront, the Python API runs as a container on AWS Lambda behind API Gateway and Cognito, and the optional EventBridge + SES reminder worker is ready to test.

#### Content

1. [5.1. System Architecture Overview](5.1-workshop-overview/)
2. [5.2. Storage & Database Setup](5.2-s3-dynamodb/)
3. [5.3. User Authentication Setup (Amazon Cognito)](5.3-cognito/)
4. [5.4. Container Image & Serverless Backend](5.4-ecr-lambda/)
5. [5.5. API Routing & HTTPS Delivery (API Gateway and CloudFront)](5.5-api-cloudfront/)
6. [5.6. End-to-End Testing, Cost Check & Resource Cleanup](5.6-verify-cleanup/)
7. [5.7. Medication Reminders & Monitoring](5.7-reminders-cloudwatch/)
