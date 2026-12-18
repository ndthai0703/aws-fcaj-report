---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Keep account ownership separate from the selected family member.


### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | -Map sign-up and sign-in to the Cognito user pool. <br> - Follow the verification email step and identify the user pool and app client.                      | 23/11/2026 | 23/11/2026      |	[Cognito email](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-email.html) |
| 3   | - Sketch the link between an account, a profile and a visit. <br> - Draw an example with two family members and a separate visit for each.    | 24/11/2026 | 24/11/2026     | [Data model](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-schemas.html) |
| 4   | - Check which S3 paths store web files and private uploads. <br> - Check that a private attachment cannot be reached through the web prefix.| 25/11/2026 | 25/11/2026      | [S3 origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) <br> <br> [Object keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-keys.html) |
| 5   | - LReview the DynamoDB records used for chats and schedules.  <br> - Trace one saved question back to its visit and the correct profile.     | 26/11/2026 | 26/11/2026      | [Table keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) <br> <br> [Data model](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-schemas.html) |
| 6   | - Prepare two test accounts for an access-control check. <br> - List the expected response when a signed-out visitor opens a private route.                                                                                   | 27/11/2026 | 27/11/2026      | [JWT checks](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) |


### Week 9 Achievements:

I had to keep two ideas straight: who signed in, and whose visit that person was looking at. That difference matters when a family shares one account.