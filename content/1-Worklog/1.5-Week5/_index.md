---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Choose the first feature, sketch the AWS services it needs and estimate the cost of a small trial.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - List problems a family faces when keeping medical documents. <br> -Describe how someone could find a past prescription before a visit.                                                                                                | 26/10/2026 | 26/10/2026      | [AWS design](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html) |
| 3   | - Sketch the path from the browser through API Gateway and Lambda to the image model. <br> - Label the AWS boundary and show where the external model receives the image.                 | 27/10/2026 | 27/10/2026      | [HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html) <br> <br> [AWS icons](https://aws.amazon.com/architecture/icons/) |
| 4   | - CInspect the 35 sample images and 235 question records. <br> - Match image IDs to question rows and flag any missing filenames. | 28/10/2026 | 28/10/2026      | [Python CSV](https://docs.python.org/3/library/csv.html) |
| 5   | - Separate the CSV reference answers from new model responses.   <br> - Trace the response field to check whether the displayed text came from the model.                        | 29/10/2026 | 29/10/2026      | [Python CSV](https://docs.python.org/3/library/csv.html) <br> <br> [Qwen vision](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/vision) |
| 6   | - Estimate monthly usage for a small test group and compare it with the available AWS credit. <br> -  Estimate image storage, API calls and emails for a 30-day trial.                                                                                   | 30/10/2026 | 30/10/2026      | [Cost estimate](https://docs.aws.amazon.com/pricing-calculator/latest/userguide/getting-started.html) |


### Week 5 Achievements:

I chose one question for the first demo: can the app answer when someone uploads a picture it has never seen?

