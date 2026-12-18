---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Package the Python API as a container and follow a request from API Gateway to Lambda.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Identify the handler and dependencies needed to run the Python API in Lambda. <br> - Map the handler name to its Python file and list the required packages.                                                                     | 16/11/2026 | 16/11/2026      | [Lambda image](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html) |
| 3   | - Read the Dockerfile and identify the application entry point. <br> - Check the working directory and the read permissions on the copied files.                   | 17/11/2026 | 17/11/2026      | [Dockerfile](https://docs.docker.com/reference/dockerfile) <br> <br> [Lambda image](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html) |
| 4   | - Trace the container image from Docker to Amazon ECR <br> - Compare the pushed digest with the image reference used by Lambda. | 18/11/2026 | 18/11/2026      | [ECR push](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html) |
| 5   | - Map the API Gateway routes to the Lambda function. <br> - Identify the public health route and the routes that require sign-in.                         | 19/11/2026 | 19/11/2026     | [HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html) |
| 6   | - Draw the two CloudFront origins for web files and API calls. <br> - Mark the default S3 path and the /api/* path on the diagram.                                                                                   | 20/11/2026 | 20/11/2026      | [Cache rules](https://docs.aws.amazon.com/cloudfront/latest/APIReference/API_CacheBehavior.html) <br> <br> [S3 origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |


### Week 8 Achievements:

I could follow the image from the ECR repository to Lambda. I also learned why I should open the site myself after pushing a build.