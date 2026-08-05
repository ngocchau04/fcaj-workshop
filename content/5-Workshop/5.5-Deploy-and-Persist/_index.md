---
title: "Deployment and persistent data"
date: 2026-08-05
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

## Install the EC2 environment

**Objective:** install Git, Docker, and AWS CLI on Ubuntu.

**Local PowerShell:**

```powershell
ssh -i "KEY_FILE" ubuntu@PUBLIC_IP
```

**EC2 Ubuntu:**

```bash
sudo apt-get update
sudo apt-get install -y git docker.io awscli
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
```

Sign out and reconnect so the Docker group change takes effect. Then verify:

```bash
git --version
docker --version
aws --version
sudo systemctl is-active docker
docker buildx version
```

Expected result: all tools print versions and Docker returns `active`. If Buildx is missing and the build requires it, install the plugin from the Docker repository appropriate for the Ubuntu version; do not continue with a package unavailable from the configured APT sources.

## Clone and build the image

**Objective:** build `fcaj-rag-chat:v1` directly on EC2.

**EC2 Ubuntu:**

```bash
cd ~
git clone REPOSITORY_URL fcaj-rag-chat
cd ~/fcaj-rag-chat
test -f Dockerfile && echo "Dockerfile found"
```

Create `.env` from the repository template when available, then enter the real Gemini API key directly on EC2:

```bash
cp .env.example .env
nano .env
chmod 600 .env
git check-ignore .env
git status --short
```

Never paste secrets into command history or workshop content. If `.env.example` is absent, follow the repository's documented schema.

```bash
DOCKER_BUILDKIT=1 docker build --target lite -t fcaj-rag-chat:v1 .
docker images fcaj-rag-chat
```

Run the build from the directory containing the Dockerfile. The expected result is an image tagged `v1`. If target `lite` is missing, stop and reconcile the Dockerfile/repository version instead of silently dropping the target.

## Create the data directory on the root EBS volume

**Objective:** keep PDFs, SQLite, Chroma, LanceDB, cache, and indexes outside the container lifecycle.

```bash
sudo install -d -m 0750 -o "$USER" -g "$USER" /opt/fcaj/ktem_app_data
df -h /opt/fcaj/ktem_app_data
ls -ld /opt/fcaj/ktem_app_data
```

This path resides on the EC2 root EBS volume; it is not a separately attached EBS volume. Do not use `chmod 777`. If the container reports `Permission denied`, inspect the image's runtime UID/GID and grant that identity the required access.

## Run Kotaemon

```bash
docker run -d \
  --name fcaj-rag-chat \
  --restart unless-stopped \
  --env-file ~/fcaj-rag-chat/.env \
  -p 80:7860 \
  -v /opt/fcaj/ktem_app_data:/app/ktem_app_data \
  fcaj-rag-chat:v1
```

`-p 80:7860` accepts HTTP on EC2 and forwards it to Kotaemon. `-v` creates a bind mount from the EBS-backed host path to the container data directory. Verify it:

```bash
docker ps
docker inspect fcaj-rag-chat \
  --format '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}'
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1
```

Expected result: the container is `Up`, the mount is `/opt/fcaj/ktem_app_data -> /app/ktem_app_data`, and HTTP returns `200` or a valid redirect. Then open `http://PUBLIC_IP`.

## Test persistence

**Objective:** prove that application data is not stored only in the container writable layer.

1. Upload a small PDF, name the collection, and ask a question with a citation.
2. Record the PDF, collection, question, and `docker inspect` mount output.
3. Restart and check again:

```bash
docker restart fcaj-rag-chat
docker ps
```

4. For a stronger test, recreate the container with the same bind mount:

```bash
docker rm -f fcaj-rag-chat
docker run -d \
  --name fcaj-rag-chat \
  --restart unless-stopped \
  --env-file ~/fcaj-rag-chat/.env \
  -p 80:7860 \
  -v /opt/fcaj/ktem_app_data:/app/ktem_app_data \
  fcaj-rag-chat:v1
```

Do not delete `/opt/fcaj/ktem_app_data`. Reopen the UI and confirm that the previous PDF, index, and citation still work.

{{% notice note %}}
**Evidence TODO:** add before/after restart or recreation screenshots plus redacted mount output. The checklist marks this complete, but the report confirms that a dedicated screenshot is missing, so the workshop does not claim full proof yet.
{{% /notice %}}
