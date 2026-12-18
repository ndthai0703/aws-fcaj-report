---
title: "Blog 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---
# OBSERVING AWS LAMBDA DURABLE FUNCTIONS WITH THE DURABLE EXECUTION TELEMETRY EXPORTER

This article from the AWS Compute Blog introduces the Durable Execution Telemetry Exporter, a tool that helps developers monitor AWS Lambda durable functions. It explains how to track the progress of long-running workflows, identify errors, and understand how much time each step takes.

Key takeaways:

* Execution tracking: Developers can follow the progress of a workflow across multiple Lambda invocations.
- Error detection: The exporter records failed steps, error messages, and retry attempts to simplify troubleshooting.
- Performance monitoring: Developers can identify which steps take the longest and find opportunities for improvement.
- CloudWatch integration: Execution records are automatically sent to Amazon CloudWatch Logs by default.
- Flexible data storage: Developers can also store execution records in Amazon S3 or DynamoDB for further analysis.

[Original article link: Observing AWS Lambda durable functions with the Durable Execution Telemetry Exporter](https://aws.amazon.com/blogs/compute/observing-aws-lambda-durable-functions-with-the-durable-execution-telemetry-exporter/)
    