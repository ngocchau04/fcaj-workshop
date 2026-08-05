---
title: "Introduction"
date: 2026-08-05
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Context and problem

Kotaemon is an open-source RAG application/framework for ingesting documents and answering questions from indexed content. This project moves a locally running application to AWS while preserving PDFs, databases, and indexes when its container restarts or is recreated.

RAG was selected because it combines document retrieval with a language model, helping answers remain grounded in context and expose citations. Kotaemon already provides ingestion, hybrid retrieval, and the user interface; the project work focuses on Gemini configuration, Docker packaging, AWS deployment, storage, backup, monitoring, and operations.

## Objectives

- Open the Kotaemon interface through an EC2-hosted endpoint.
- Keep data outside the container writable layer with an EBS-backed bind mount.
- Back up data to a private S3 bucket through an IAM Role.
- Monitor EC2 with CloudWatch and cost with AWS Budgets.
- Test chat, citations, persistence, and restore using explicit evidence.

## Audience

This workshop is intended for readers with basic Linux, SSH, Git, and Docker skills and permission to create EC2, IAM Role, S3, CloudWatch Alarm, and AWS Budget resources.

## Verified scope

The current result is a **demo-ready MVP** on one `t3.medium` EC2 instance. It has no HTTPS, stable domain, high availability, autoscaling, centralized application logs, automated backup, CI/CD, or quantitative RAG evaluation. These boundaries remain explicit throughout the workshop.
