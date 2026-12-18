---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Use a complete deployment to find errors that local testing missed.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Check the ZIP name and locate the deployment script. <br> - RRun the archive integrity check and confirm the script is under deploy/serverless.                                                | 30/11/2026 | 30/11/2026     | [CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/getting-started.html) |
| 3   | -  Review the model settings and run the container build.<br> - Check the build output and note the tag before pushing the image.                         | 01/12/2026 | 01/12/2026      | [Dockerfile](https://docs.docker.com/reference/dockerfile) <br> <br> [ECR push](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html) |
| 4   | - Check the ECR digest and stack events. Verify the S3 web files through CloudFront. <br> - Check that a fresh browser session loads the latest release. | 02/12/2026 | 02/12/2026      | [Stack errors](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/troubleshooting.html) <br> <br> [Invalidation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation_Requests.html) |
| 5   | - Trace an HTTP 500 response to a file permission error in Lambda.   <br> - Find the failing path in the log and compare it with the container working directory.               | 03/12/2026 | 03/12/2026     |	[Lambda logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |
| 6   | - Review the Dockerfile permission fix and endpoint checks. <br> - Retest the health endpoint and record the status code after the change.                                                                                    | 04/12/2026 | 04/12/2026      | [Lambda image](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html) [Test guide](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) |


### Week 10 Achievements:

CloudWatch showed that Python could not open the server file. That one line explained why the stack looked healthy while the website returned HTTP 500.