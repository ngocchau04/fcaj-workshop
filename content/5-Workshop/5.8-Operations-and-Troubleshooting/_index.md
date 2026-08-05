---
title: "Operations and troubleshooting"
date: 2026-08-05
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

## Start procedure

**Objective:** bring up the demo in a repeatable order and validate each layer.

1. In the AWS Console, select Singapore and Start EC2.
2. Wait for `Running` and Status checks `2/2`.
3. Obtain the new Public IPv4; it may change after Stop/Start.
4. Verify that SSH 22 still permits only the current administrator IP.
5. Connect from **Local PowerShell**:

```powershell
ssh -i "KEY_FILE" ubuntu@PUBLIC_IP
```

6. On **EC2 Ubuntu**, verify services:

```bash
sudo systemctl is-active docker
docker start fcaj-rag-chat 2>/dev/null || true
docker ps
docker inspect fcaj-rag-chat \
  --format '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}'
docker logs --tail 100 fcaj-rag-chat
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1
```

7. From **Local PowerShell**, run `Test-NetConnection PUBLIC_IP -Port 80`, open `http://PUBLIC_IP`, and confirm the previous PDF/index/citation.

## Stop procedure

**Objective:** reduce compute cost without interrupting data writes.

1. Wait for indexing and other writes to finish.
2. Run the S3 backup and verify it with `aws s3 ls --recursive --summarize`.
3. Capture required evidence.
4. In the EC2 Console, choose **Stop instance**.

Only EC2 has a Stop operation in this architecture. EBS, S3, IAM, Security Group, CloudWatch, and Budgets do not have an equivalent Stop button. EBS and S3 storage continue to incur cost while EC2 is stopped.

## Troubleshooting

| Symptom | Check | Resolution |
|---|---|---|
| SSH timeout | Public IPv4, Region, SSH rule, attached SG | Use the new IP; set port 22 source to `YOUR_IP/32` |
| Wrong Region | Console/CLI Region selector | Switch to `ap-southeast-1` before locating resources |
| Public IP changed | Compare the instance page | Update `PUBLIC_IP`; do not retain an unused Elastic IP |
| Buildx missing | `docker buildx version` | Install the correct Docker/Ubuntu plugin and rebuild |
| Dockerfile missing | `pwd`; `find .. -maxdepth 2 -name Dockerfile` | Enter the correct directory; do not guess the build context |
| Container `Exited` | `docker logs --tail 200 fcaj-rag-chat`; `free -h` | Fix `.env`/model/mount permissions; investigate OOM if needed |
| Port 80 unavailable | `docker ps`; `curl 127.0.0.1`; `Test-NetConnection` | Fix port mapping or SG, or wait until the app is ready |
| S3 `AccessDenied` | `aws sts get-caller-identity`; role/policy/bucket | Attach the instance profile and correct action/prefix scope |
| Gemini `429` | Container logs and quota | Reduce queries, use a small PDF, and wait for recovery |
| Alarm sends nothing | Alarm Actions tab | This is the current state; configure and test SNS if required |
| PDF/index missing | `docker inspect`; inspect host path | Restore the bind mount; never rely on container-only data |

When the app is unavailable, diagnose from the inside out: process/container → localhost port 80 → Security Group → client. This separates application failures from network failures.
