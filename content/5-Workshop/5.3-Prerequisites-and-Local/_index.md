---
title: "Prerequisites and local validation"
date: 2026-08-05
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

## Prepare the environment

**Objective:** have the required tools and validate the application before incurring AWS cost.

- An AWS account with access to EC2, EBS, S3, IAM, CloudWatch, and Budgets.
- Region `ap-southeast-1` (Singapore).
- Git, Docker Desktop, and an SSH client locally.
- The team's source repository and an EC2 PEM file.
- A valid Gemini API key.
- Basic PowerShell and Ubuntu Bash skills.

{{% notice warning %}}
Never commit `.env`, PEM files, API keys, or credentials. The application repository is not present in this Hugo workspace, so the workshop uses `REPOSITORY_URL`; replace it with the team's actual URL. Do not use Bash `\` continuations in PowerShell.
{{% /notice %}}

## Clone and inspect the repository

**Local PowerShell:**

```powershell
git clone REPOSITORY_URL fcaj-rag-chat
Set-Location .\fcaj-rag-chat
Test-Path .\Dockerfile
Get-ChildItem -Force
```

`Test-Path` must return `True`. If the Dockerfile is in a subdirectory, enter that exact directory before building; do not guess a path.

## Create local configuration

If the repository provides a template, copy and edit it:

```powershell
Copy-Item .\.env.example .\.env
notepad .\.env
```

If no `.env.example` exists, use the variable names documented by the repository. Public instructions must show only a placeholder such as `YOUR_GEMINI_API_KEY`. Then verify that Git ignores the file:

```powershell
git check-ignore .env
git status --short
```

Expected result: `git check-ignore` prints `.env`, and `git status` does not stage it for commit.

## Build and run the container

**Local PowerShell, from the directory containing the Dockerfile:**

```powershell
$env:DOCKER_BUILDKIT = "1"
docker build --target lite -t fcaj-rag-chat:v1 .
docker run --rm --name fcaj-rag-chat-local --env-file .\.env -p 7860:7860 fcaj-rag-chat:v1
```

Open `http://localhost:7860`. In Kotaemon, select the Gemini chat model and Gemini embedding model validated for the repository; Kotaemon itself is not a model. Upload a small PDF, wait for indexing, ask a question answered by the PDF, and confirm that the citation points to that document.

**Expected result:** the UI opens, the PDF is indexed, the answer has a citation, and the terminal shows no model or quota error.

**Common issues:**

- `Dockerfile not found`: the shell is in the wrong directory.
- Target `lite` does not exist: the Dockerfile differs from the report; inspect its stages before changing the command.
- Gemini `429`: reduce tests, use a small PDF, and wait for quota recovery.
- No citation: wait for indexing and confirm that Gemini embedding is selected.

{{% notice note %}}
**Evidence TODO:** add three redacted screenshots: successful terminal build/run, Gemini chat/embedding configuration, and an answer with a citation. The report marks local work complete, but the supplied DOCX/checklist contains none of these images.
{{% /notice %}}
