---
title: "Blog 2"
date: 2026-08-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# How Our Team Fixed HTTP 429 Errors When Calling the Gemini API on AWS

Hello everyone! 👋

While building our capstone project—a RAG chatbot running on Amazon EC2 and calling the Gemini API—our team encountered a common third-party API integration problem: **HTTP 429 – Too Many Requests**.

Everything worked smoothly in the local environment. Once the application was deployed to EC2 for concurrent testing, however, the sudden increase in requests caused the Gemini API to return HTTP 429 responses.

## 🤔 Why Did It Work Locally but Fail on EC2?

Our analysis showed that EC2 was not the source of the issue. The real cause was a sudden increase in load:

- **Locally:** Only one person was testing, producing a small number of requests per minute and remaining well below the rate limit.
- **On EC2:** Multiple users and parallel workers sent bursts of requests, quickly reaching the API rate limit.

In simple terms, the API handled one user's traffic comfortably, but responded with HTTP 429 as soon as the whole team used it concurrently. 😄

<figure>
  <img src="/images/blog-2-http-429-architecture.png" alt="HTTP 429 handling architecture with exponential backoff and Amazon Bedrock fallback" style="width: 100%; height: auto;">
  <figcaption>The system retries Gemini API calls after HTTP 429 responses and falls back to Amazon Bedrock after exceeding the retry limit.</figcaption>
</figure>

## ❗ What Happens If HTTP 429 Is Not Handled?

Initially, we assumed HTTP 429 was a minor transient error that a few retries would solve. Without a proper strategy, however, it could create several problems:

- A task can stop midway through a workflow. If the application reads a file, calls the API, and writes to a database, a failed API call can leave incomplete or inconsistent data.
- An unhandled exception can cause the entire worker process on EC2 to fail.
- End users may see only a generic HTTP 500 error with no useful explanation.

## 🛠️ How We Addressed the Problem

Rather than patching one call site, our team redesigned the API workflow to be more resilient.

### 1. Exponential Backoff with Jitter

Retrying immediately can make congestion worse, so the system waits progressively longer after each failure:

- First failure: wait 2 seconds before retrying.
- Second failure: wait 4 seconds.
- Third failure: wait 8 seconds.

We also add **jitter**, a small random delay such as ±0.5 seconds, to prevent all workers from retrying at exactly the same time.

### 2. Batching and Chunking

To reduce the number of requests and avoid reaching the rate limit too quickly, we:

- Combine small items into one request when the API supports it.
- Split large datasets into appropriately sized chunks instead of sending one oversized payload.
- Remove unnecessary fields from payloads.

### 3. A Fallback Through Amazon Bedrock

If the Gemini API continues to fail because of an outage or exhausted quota, the system redirects the request to **Amazon Bedrock**, an AWS managed AI service.

Bedrock still has its own quotas based on account, Region, and token usage. Nevertheless, this fallback prevents the application from depending entirely on a single provider.

### 4. Monitoring with Amazon CloudWatch

We send HTTP 429 and timeout logs from EC2 to **Amazon CloudWatch Logs**, then use a metric filter to count the errors.

When the count exceeds a threshold within a defined period, a **CloudWatch Alarm** sends a notification through **Amazon SNS** to the team's email addresses. This eliminates the need to watch logs continuously.

## 💡 What We Learned

- An application working locally does not guarantee that it will work under production load. Problems invisible in a single-user environment can emerge quickly as traffic grows.
- Retry is not a universal solution and should be used only for transient failures. Endless retries waste resources and increase latency.
- Retried operations should be **idempotent**, so repeated execution produces the correct result without corrupting data.
- Always prepare a fallback for external services outside the application's control.

This was the first time our team redesigned a workflow for resilience instead of focusing only on making it run. The process taught us valuable lessons about rate limits, retries, and fault-tolerant systems.

## 📚 References

- [Exponential Backoff and Jitter – AWS Architecture Blog](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [REL05-BP03 Control and limit retry calls – AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_mitigate_interaction_failure_limit_retries.html)
- [Retry behavior – AWS SDKs and Tools Reference Guide](https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html)
- [Identity-based policy examples for Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/security_iam_id-based-policy-examples.html)
- [InvokeModel API Reference – Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html)
- [Alarming on logs – Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Alarm-On-Logs.html)
- [Creating a metric filter for a log group – Amazon CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CreateMetricFilterProcedure.html)

## Published Post

[View Blog 2 on AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/?multi_permalinks=2230866751011618&notif_id=1785599445454996&notif_t=feedback_reaction_generic&ref=notif)

**#AWSStudyGroup #FCAJ #EC2 #GeminiAPI #AmazonBedrock #CloudWatch #Resilience**
