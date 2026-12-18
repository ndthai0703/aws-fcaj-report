---
title: "Week 4 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Learn how to investigate an error after a deployment

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | -  Find a Lambda log group and identify its log streams. <br> -Locate the start and end of one invocation using its request ID.                                                                                                   | 19/10/2026 | 19/10/2026      | [Lambda logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |
| 3   | - Compare a successful request with an application error. <br>   - Match the browser status code and time to the related log entry.                                           | 20/10/2026| 20/10/2026      | [Lambda Logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) <br> <br> [HTTP status](https://developer.mozilla.org/en-US/docs/Web/API/Response/status) |
| 4   | - Review how request count and duration affect workload. <br> -Compare invocation count and duration over the same five-minute period. | 21/10/2026 | 21/10/2026      | [Metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-view.html) |
| 5   | - Compare EC2 scaling with Lambda concurrency.   <br>  - Estimate how many requests overlap if ten arrive every second and each lasts two seconds.                          | 22/10/2026 | 22/10/2026     | [Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html) |
| 6   | - Write a checklist for checking a web page and its API. <br> -Add a separate health check and choose a metric for an error alarm.                                                                                     | 23/10/2026 | 23/10/2026   | [Metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-view.html) <br> <br> [Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ConsoleAlarms.html) |


### Week 4 Achievements:

A browser error gave me a time to look for in the logs. That was a better starting point than changing settings at random.