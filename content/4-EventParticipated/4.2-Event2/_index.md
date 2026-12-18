---
title: "Event 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.2. </b> "
---

# FCAJ Community Day

### AWS Learning Roadmap for Beginners

**(Speaker: Truong Minh Tuan - Backend Developer & FPT University Student, FCAJ Intern)**

* **Three main sites to use:** As a beginner, Tuan suggested focusing on three places instead of getting lost in random tutorials:
  * **AWS Study Group (First Cloud AI Journey):** Good for step-by-step hands-on labs with Vietnamese guides and a Facebook group to ask questions.
  * **AWS Skill Builder:** Has role-based learning paths, quizzes, and exam prep (like AWS Cloud Practitioner CLF-C02 with 13 modules).
  * **AWS Builder Center:** Great for reading articles, joining hackathons, and connecting with Student Builder Groups (like HCMUTE, HUTECH, etc.).
* **Free student perks:** You can create a new AWS account without a credit card now and claim $200 in free credits. Also, if you verify your student status on Builder Center (using a personal Gmail plus your student ID or timetable, takes about 3 days), you can unlock a free 1-year Skill Builder subscription (normally $449) and a $100 exam voucher.
* **Big warning on cleanup:** Always delete your resources after finishing a lab. One of Tuan's teammates forgot to clean up and burned $60 in a single week from their $200 credit.

### Lessons Learned from Building a Software Factory

**(Speaker: Henry Duc Bui - Head of Engineering at CloudThinker)**

* **Real AI productivity:** His team of 5-6 engineers managed to merge nearly 3,000 MRs/PRs in one month (around 100 a day), and 94% of them were reviewed and merged by AI agents.
* **The new bottleneck:** When a company gives engineers enough AI budget ($200-$400/month), token cost isn't the problem anymore. The real limits become **human approval speed** (one person can't review 10 agents at once) and **compute power** (local laptops and CI/CD pipelines crashing from running thousands of tests).
* **How his team actually works with AI:**
  * **Bring AI into discussions:** Features start from casual team chats, not just tickets. They let AI listen in and generate shareable HTML notes/diagrams so everyone can review before coding.
  * **Prompt open-endedly:** Instead of forcing AI into one rigid solution, add things like *"feel free to advise me"* so it can suggest better trade-offs.
  * **One control folder:** Instead of opening 4-5 different repos, they use a single `control` folder with an `agent.md` file so AI can manage multiple repos and take Markdown notes in one place.
  * **Trusting auto-merge:** For small maintenance PRs (refactoring, security checks, under 20 files), they let AI handle it. For UI changes, AI has to spin up the dev server and attach before/after screenshots or a short video so humans can verify fast.
  * **Speeding up tests:** They built a test-caching server (cutting test time by ~76%) and a shared heavy server for linting/type-checking, dropping CI wait times from 5-15 minutes down to under a minute.

### 3 Months Interning at First Cloud Journey

**(Speaker: Phuc Khang - FCAJ Intern, Software Engineering Student)**

* **Picking Serverless:** Coming from a Software Engineering background, Khang wasn't strong at Linux or networking (EC2, VPC), so he built a real-time multiplayer turn-based card game using Serverless (Lambda, DynamoDB, API Gateway HTTP & WebSocket, Cognito, SQS, EventBridge, Amplify).
* **Mistakes he shared (really helpful for interns like me):**
  * **SQS Long Polling "ghost requests":** He set up a Lambda polling SQS every 20 seconds to check for match timeouts. Even when nobody was playing, it racked up ~863,000 requests in one month (almost hitting the 1M free-tier limit). He fixed it by replacing that polling with **EventBridge** acting like a watchdog timer.
  * **IAM Least Privilege:** He originally threw all permissions into one IAM Role. The proper way is giving each Lambda only the exact permissions it needs.
  * **Don't hardcode keys:** Never put private/secret keys straight into Lambda environment variables. Use **Secrets Manager / KMS** for sensitive DB credentials, and **SSM Parameter Store** to share common config cleanly across multiple Lambdas.
  * **Lambda Versions & Aliases:** Pushing updates to dev broke production because both pointed to `$LATEST`. Using Versions and Aliases keeps them separate.
  * **Read the docs & use IaC:** Using Next.js 19 on Amplify caused weird environment errors because he didn't check supported versions first. Later, his team also migrated from 3 separate AWS accounts into 1 account using **AWS CDK** and **CloudFormation** instead of clicking everything manually in the console.

### AWS Lambda Web Function: Rethinking Serverless Web Architecture

**(Speaker: Thinh Nguyen - Cloud / DevOps Engineer)**

* **Old Lambda limits:** Traditional Lambda uses a 1:1 model (1 request = 1 microVM). If traffic spikes suddenly, you get a lot of cold starts. You also have to pay for API Gateway in front of it, and you get billed for **wall-clock time** (meaning you still pay while Lambda just sits there waiting for a database query to finish).
* **What Lambda Web Function changes:**
  * You can package a full backend (like Express or FastAPI) into a Docker container (up to 10 GB) and deploy it directly without needing API Gateway for routing.
  * **Multi-concurrency:** One microVM can handle up to **128 concurrent requests**. In his demo, only the very first cold-start request took ~1.86s; the next warm requests dropped to ~138ms.
  * **Better security & lower cost:** Pairing it with **CloudFront Origin Access Control (OAC)** lets your frontend talk directly to Lambda without exposing it to the public internet. Plus, billing focuses on active CPU processing rather than idle DB wait time, which can save around 40-70% on compute costs.
* **When not to use it:** During Q&A, he noted that traditional Lambda is still better and faster to start for tiny tasks (like generating an S3 upload URL or sending a quick notification).

### Building Asynchronous Systems on Amazon SQS

**(Speaker: Cam Dao - FCAJ Intern)**

* **Why go async:** While building an AI project for a hackathon, her team noticed that calling the AI service (Amazon Bedrock) synchronously forced users to wait on the screen—and if they closed the tab, the response was lost.
* **How SQS fixes it:** Putting **Amazon SQS** between the API Service (Producer) and AI Service (Consumer) lets the API return a `Pending` status right away while the AI service picks up and processes jobs in the background.
* **Key SQS things to remember:**
  * **Standard vs. FIFO:** Standard queues are faster and run in parallel, while FIFO guarantees exact order using `MessageGroupId` (which slows down throughput since messages in the same group wait on each other).
  * **Visibility Timeout & Heartbeat:** When a consumer grabs a message, it hides from other consumers for a set time so it doesn't get processed twice. If a job takes longer, you use a Heartbeat to extend that timeout.
  * **Long Polling (20s) & DLQ:** Long polling makes the consumer wait up to 20 seconds when the queue is empty instead of spamming requests. A **Dead-Letter Queue (DLQ)** catches messages that fail too many times so they don't clog the main queue.
  * **Fan-out:** You can combine **SNS + SQS** when one event needs to trigger multiple services at the same time (like sending logs to different workers).

### Start and Maintain Consistency with Open Source Contributing

**(Speaker: Hung Tran - Senior Engineer at NAB, Top 25 AWS CDK Contributor)**

* **Reality check:** Getting your first PR merged in big open-source projects (like Terraform or Kubernetes) isn't instant—sometimes it takes months just for a review, and easy issues get claimed within 30-60 minutes.
* **How to actually start (0 -> 1 PR):** Look for `good first issue` labels, or try **bulk refactors** (large checklist-style updates in repos like Kubernetes or Cilium where maintainers already wrote the template and just need help finishing it). Keep PRs small so maintainers aren't scared to review them.
* **Moving past "good first issue hell" (1 -> 20 PRs):** Don't just jump from repo to repo farming easy PRs. Use your first 10-20 PRs to find a project and maintainer team you genuinely enjoy working with.
* **Staying consistent (20+ PRs):** Surprisingly, 90% of his AWS CDK contributions weren't huge features—they were small **version upgrades and new AWS region additions**. He aims for just 15 minutes a day (though debugging tests sometimes stretches it to 4 hours). A neat trick he uses is checking **AWS What's New** daily so he can be the first to add new AWS features to CDK, Terraform, or Pulumi.
* **Mindset:** Don't wait around trying to read every doc or understand the whole architecture before starting. Pick a confirmed issue, jump in, and learn by fixing it.

---

## Event Participation Evidence

![Ảnh tham gia sự kiện](/images/4-EventParticipated/event2-1.jpg)
![Ảnh tham gia sự kiện](/images/4-EventParticipated/event2-2.jpg)
