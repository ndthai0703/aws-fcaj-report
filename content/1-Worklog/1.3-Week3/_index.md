---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Learn how network routes and database access affect a web application.


### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Draw a VPC with a public and a private subnet. <br> -  Assign each subnet a separate address range and label its route table.                                                                                                  | 12/10/2026 | 12/10/2026     | [Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html) |
| 3   | - Trace the default route through an internet gateway. <br> - Mark which subnet has a route to the gateway and which one stays private.         | 13/10/2026 | 13/10/2026      | [Gateways](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html) <br> <br> [Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html) |
| 4   | - Review the inbound rules for a database security group. <br> -  Identify the source allowed to reach the database port and explain why. | 14/10/2026 | 14/10/2026      | [Security rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) |
| 5   | - Compare a relational record with a DynamoDB item. <br> -  Identify the key and optional attributes in a sample item.                         | 15/10/2026 | 15/10/2026      | [Table keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |
| 6   | - Sketch a small example with two owners and several records. <br> -Choose a key that lets each owner list only their own records.                                                                                     | 16/10/2026 | 16/10/2026     |[Data model](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-schemas.html) <br> <br> [Table keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |


### Week 3 Achievements:

A subnet controls where a resource sits on the network. The application still has to check which person owns a record.