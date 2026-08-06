---
title: "Blog 3"
date: 2026-08-05
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Do not hardcode a Gemini API key in an ECS Task Definition — use Parameter Store

Hello everyone! 👋

While our team was studying an Amazon ECS Fargate deployment option for a RAG chatbot forked from Kotaemon, one tempting configuration was to enter the Gemini API key directly in the ECS Task Definition `environment` field.

The approach is simple and the container can run, but a security review exposed an important lesson: **a secret should not appear directly in a Task Definition**.

## 😬 Why is a hardcoded API key a problem?

When an API key is stored in `environment`, its value becomes part of the Task Definition. Anyone who can inspect the task configuration may be able to read the secret even when their job does not require using it.

This approach also causes several problems:

- The secret can leak through screenshots, exported JSON, or configuration shared for review.
- Changing the key requires editing the Task Definition and managing another revision.
- Permission to inspect configuration is not clearly separated from permission to read a secret.
- A team may carefully secure its network and Security Groups while overlooking sensitive configuration data.

It is like locking the gate carefully while leaving the key at the front door. 😅

## 🔐 Solution: AWS Systems Manager Parameter Store

Parameter Store can hold the API key as a `SecureString`. AWS KMS encrypts the parameter value, while the ECS Task Definition stores only a reference to the parameter name or ARN.

<figure>
  <img src="/images/blog-3-ecs-parameter-store.jpeg" alt="Comparison of a hardcoded API key in an ECS Task Definition and a SecureString reference from Parameter Store" style="width: 100%; height: auto;">
  <figcaption>The Task Definition references a Parameter Store SecureString instead of storing the API key. The parameter name and ARN in the image are illustrative placeholders.</figcaption>
</figure>

The workflow has four main steps.

### 1. Create a SecureString parameter

A hierarchical parameter name can separate the application and environment, for example:

```text
/fcaj-rag-chat/prod/gemini-api-key
```

Select `SecureString` and never include the actual value in source code, documentation, or screenshots. If no customer-managed KMS key is selected, Parameter Store can use the AWS managed key `alias/aws/ssm`.

### 2. Grant the Task Execution Role access

When the Task Definition injects a parameter through `secrets`, ECS uses the **Task Execution Role** to retrieve it before starting the container. Grant the role the minimum access to the exact parameter:

```json
{
  "Effect": "Allow",
  "Action": "ssm:GetParameters",
  "Resource": "arn:aws:ssm:REGION:ACCOUNT_ID:parameter/fcaj-rag-chat/prod/gemini-api-key"
}
```

If the SecureString uses a **customer-managed KMS key**, the role also needs `kms:Decrypt` on that exact key. According to the ECS documentation, that additional permission is not required when using the default AWS managed key.

This distinction is easy to miss:

- The **Task Execution Role** is used by ECS/Fargate for operations such as retrieving a secret before container startup.
- The **Task Role** grants AWS permissions to application code running inside the container.

If the application retrieves Parameter Store values programmatically through an AWS SDK at runtime, grant access to the Task Role rather than relying only on the Task Execution Role.

### 3. Reference the parameter in the Task Definition

Instead of putting the real key in `environment`, declare it under `secrets`:

```json
{
  "name": "GEMINI_API_KEY",
  "valueFrom": "arn:aws:ssm:REGION:ACCOUNT_ID:parameter/fcaj-rag-chat/prod/gemini-api-key"
}
```

When the task starts, ECS retrieves the SecureString and injects it as a container environment variable. The Task Definition shows the reference, not the plaintext API key.

### 4. Start a new task after changing the key

The secret is injected when the container starts. Updating the parameter does not automatically update an already running task. Launch a new task or select **Force new deployment** for the ECS Service.

## ✅ Benefits

- No plaintext API key in the Task Definition.
- Permission to inspect a Task Definition can be separated from permission to read or decrypt the parameter.
- A key can be changed without editing its plaintext value in the Task Definition.
- Parameters can be organized by application and environment, such as `dev`, `staging`, and `prod`.
- JSON exports and screenshots are less likely to expose the key.

## ⚠️ Parameter Store does not remove every risk

When ECS injects a secret as an environment variable, processes inside the container can still read it. The application must never log the complete environment or API key.

Parameter Store `SecureString` is useful for lightweight encrypted configuration without a complex rotation process. For automatic rotation, secret lifecycle management, cross-Region replication, or more specialized auditing, consider AWS Secrets Manager.

Only a SecureString's **value** is encrypted; its parameter name and metadata are not. Do not place sensitive information in parameter names.

## 💡 Lessons learned

- “It runs” does not mean the configuration is secure.
- Never hardcode secrets in source code, Docker images, committed configuration files, or ECS Task Definitions.
- Distinguish the Task Execution Role from the Task Role and grant access to the correct identity.
- Scope IAM policies to the exact parameter and KMS key instead of using broad permissions such as `Resource: "*"`.
- After updating a secret injected through an environment variable, launch a new task to receive the new value.
- Do not present an architecture option as deployed when it is still being researched or designed.

This is a small configuration change, but it provides a much clearer understanding of secret management and least privilege for containers on AWS.

## 📚 References

- [Pass Systems Manager parameters through Amazon ECS environment variables](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-ssm-paramstore.html)
- [Amazon ECS task execution IAM role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html)
- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [Parameter Store parameter types and SecureString](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-a-parameter.html)
- [Creating a Parameter Store parameter using the AWS CLI](https://docs.aws.amazon.com/systems-manager/latest/userguide/param-create-cli.html)

## Published post

[I once hardcoded an API key directly in an ECS Task Definition — here is how we corrected it with AWS Systems Manager Parameter Store](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2235479093883717&ref=share)

**#AWSStudyGroup #FCAJ #AmazonECS #AWSFargate #ParameterStore #IAM #Security #GeminiAPI**
