---
title: "Blog 1"
date: 2026-07-28
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# EC2 Seems Simple, but It Is Not — Lessons from My AWS Labs

Hello everyone! 👋

While working through hands-on AWS labs, Amazon EC2 was naturally one of the first cloud services I encountered. It sounds simple—essentially renting a virtual machine—but the more labs I completed, the more details I found that beginners can easily misunderstand.

## 1. Stop Is Different from Terminate

At first, I thought shutting down the operating system was enough. In reality, the instance remains in the **Stopped** state, and its attached EBS volumes can continue to incur storage charges even though compute charges have stopped.

Only **Terminate** permanently removes the instance. Its default EBS volume is also deleted unless it has been configured for retention.

This is an easy distinction to miss: **Stop** makes a resource appear completely inactive, but unnecessary volumes may still generate storage costs if they are not cleaned up.

## 2. Free Tier Hours Are Aggregated Across Instances

Under the EC2 hourly Free Tier model, the allowance of 750 hours per month is aggregated across all eligible instances. It is not a separate allowance for every instance.

Running several instances in parallel or forgetting to stop resources after a lab can consume the allowance much faster than expected. Learners should therefore check running instances regularly and monitor the Billing page.

## 3. Automate Instance Shutdown Instead of Relying on Memory

A useful approach is to combine **Amazon EventBridge** and **AWS Lambda** to stop EC2 instances automatically at a scheduled time each day, such as 11:00 PM.

EventBridge invokes a Lambda function on schedule, and the function calls the `StopInstances` API for designated lab instances. This helps learners reduce the risk of unexpected costs caused by resources left running.

<figure>
  <img src="/images/blog-1-ec2-automation.png" alt="Architecture for automatically stopping EC2 with Amazon EventBridge and AWS Lambda" style="width: 100%; height: auto;">
  <figcaption>Amazon EventBridge invokes AWS Lambda on schedule to call the StopInstances API.</figcaption>
</figure>

## A Short Post-Lab Checklist

- ✅ Check the EC2 Dashboard for instances still in the **Running** state.
- ✅ Give instances clear names, optionally including their creation dates, to identify resources that should be retained or removed.
- ✅ Consider using Lambda and EventBridge to stop short-lived test instances automatically.
- ✅ Enable Billing Alerts to receive early warnings when costs exceed an expected threshold.

Amazon EC2 is an important foundational service for learning AWS. However, its familiarity can make beginners overlook small details related to resource state and cost. I hope these lessons help others who are learning cloud technology through EC2 labs.

## Published Post

[View Blog 1 on AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2226675271430766/?rdid=jKpkmemdPn01Oswv#)

**#AWSStudyGroup #FCAJ #EC2 #CostOptimization**
