---
title: "Triển khai và lưu dữ liệu bền vững"
date: 2026-08-05
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

## Cài môi trường EC2

**Mục tiêu:** cài Git, Docker và AWS CLI trên Ubuntu.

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

Đăng xuất rồi SSH lại để quyền nhóm Docker có hiệu lực. Sau đó kiểm tra:

```bash
git --version
docker --version
aws --version
sudo systemctl is-active docker
docker buildx version
```

Kết quả mong đợi: ba công cụ trả về phiên bản và Docker trả `active`. Nếu `docker buildx` chưa có và build báo thiếu Buildx, cài plugin theo repository Docker tương ứng với phiên bản Ubuntu; không tiếp tục với một gói không tồn tại trong nguồn APT hiện tại.

## Clone và build image

**Mục tiêu:** tạo image `fcaj-rag-chat:v1` trực tiếp trên EC2.

**EC2 Ubuntu:**

```bash
cd ~
git clone REPOSITORY_URL fcaj-rag-chat
cd ~/fcaj-rag-chat
test -f Dockerfile && echo "Dockerfile found"
```

Tạo `.env` bằng file mẫu nếu repository có cung cấp, rồi nhập Gemini API key thật trực tiếp trên EC2:

```bash
cp .env.example .env
nano .env
chmod 600 .env
git check-ignore .env
git status --short
```

Không chép secret vào command history hoặc workshop. Nếu không có `.env.example`, dùng đúng schema được repository mô tả.

```bash
DOCKER_BUILDKIT=1 docker build --target lite -t fcaj-rag-chat:v1 .
docker images fcaj-rag-chat
```

Lệnh build phải chạy tại thư mục có Dockerfile. Kết quả mong đợi là image có tag `v1`. Nếu báo không có target `lite`, dừng và đối chiếu Dockerfile/version repository thay vì bỏ target một cách tùy ý.

## Tạo thư mục dữ liệu trên root EBS volume

**Mục tiêu:** tách PDF, SQLite, Chroma, LanceDB, cache và index khỏi vòng đời container.

```bash
sudo install -d -m 0750 -o "$USER" -g "$USER" /opt/fcaj/ktem_app_data
df -h /opt/fcaj/ktem_app_data
ls -ld /opt/fcaj/ktem_app_data
```

Thư mục này nằm trên root EBS volume của EC2, không phải một volume EBS gắn rời. Không dùng `chmod 777`. Nếu container báo `Permission denied`, kiểm tra UID/GID mà image sử dụng rồi cấp quyền đúng cho UID/GID đó.

## Chạy Kotaemon

```bash
docker run -d \
  --name fcaj-rag-chat \
  --restart unless-stopped \
  --env-file ~/fcaj-rag-chat/.env \
  -p 80:7860 \
  -v /opt/fcaj/ktem_app_data:/app/ktem_app_data \
  fcaj-rag-chat:v1
```

`-p 80:7860` nhận HTTP ở EC2 và chuyển vào Kotaemon. `-v` là bind mount từ EBS-backed host path vào thư mục dữ liệu của container. Kiểm tra:

```bash
docker ps
docker inspect fcaj-rag-chat \
  --format '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}'
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1
```

Kết quả mong đợi: container `Up`, mount hiển thị `/opt/fcaj/ktem_app_data -> /app/ktem_app_data`, và HTTP trả `200` hoặc mã chuyển hướng hợp lệ. Sau đó mở `http://PUBLIC_IP`.

## Kiểm thử dữ liệu bền vững

**Mục tiêu:** chứng minh dữ liệu không nằm trong writable layer của container.

1. Tải một PDF nhỏ, đặt tên collection và hỏi một câu có citation.
2. Ghi lại tên PDF, collection, câu hỏi và mount từ `docker inspect`.
3. Restart rồi kiểm tra lại:

```bash
docker restart fcaj-rag-chat
docker ps
```

4. Để kiểm thử mạnh hơn, tạo lại container với cùng bind mount:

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

Không xóa `/opt/fcaj/ktem_app_data`. Mở lại UI và xác nhận PDF, index và citation cũ vẫn hoạt động.

{{% notice note %}}
**TODO bằng chứng:** cần ảnh trước/sau restart hoặc recreate, kèm output mount đã che thông tin. Bảng kiểm ghi hoàn thành nhưng báo cáo xác nhận chưa có ảnh riêng, vì vậy workshop chưa tuyên bố kiểm thử này đã được chứng minh đầy đủ.
{{% /notice %}}
