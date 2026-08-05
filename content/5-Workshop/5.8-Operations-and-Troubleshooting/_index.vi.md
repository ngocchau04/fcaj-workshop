---
title: "Vận hành và xử lý sự cố"
date: 2026-08-05
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

## Quy trình khởi động

**Mục tiêu:** đưa demo lên theo cùng một thứ tự và kiểm tra từng lớp.

1. Trong AWS Console, chọn Singapore và Start EC2.
2. Chờ `Running` và Status checks `2/2`.
3. Lấy Public IPv4 mới; IP có thể đổi sau Stop/Start.
4. Kiểm tra SSH 22 vẫn giới hạn theo IP quản trị hiện tại.
5. SSH từ **Local PowerShell**:

```powershell
ssh -i "KEY_FILE" ubuntu@PUBLIC_IP
```

6. Trên **EC2 Ubuntu**, kiểm tra dịch vụ:

```bash
sudo systemctl is-active docker
docker start fcaj-rag-chat 2>/dev/null || true
docker ps
docker inspect fcaj-rag-chat \
  --format '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}'
docker logs --tail 100 fcaj-rag-chat
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1
```

7. Trên **Local PowerShell**, kiểm tra `Test-NetConnection PUBLIC_IP -Port 80`, mở `http://PUBLIC_IP`, rồi xác nhận PDF/index/citation cũ.

## Quy trình dừng

**Mục tiêu:** giảm compute cost mà không làm hỏng dữ liệu đang ghi.

1. Chờ indexing kết thúc và không còn thao tác ghi dữ liệu.
2. Chạy backup S3 và kiểm tra `aws s3 ls --recursive --summarize`.
3. Ghi lại bằng chứng cần thiết.
4. Trong EC2 Console, chọn **Stop instance**.

Chỉ EC2 có thao tác Stop trong kiến trúc này. EBS, S3, IAM, Security Group, CloudWatch và Budgets không có nút Stop tương tự. EBS và S3 vẫn phát sinh chi phí lưu trữ khi EC2 stopped.

## Xử lý sự cố

| Hiện tượng | Kiểm tra | Cách xử lý |
|---|---|---|
| SSH timeout | Public IPv4, Region, SSH rule, SG gắn instance | Dùng IP mới; đặt source 22 thành `YOUR_IP/32` |
| Sai Region | Bộ chọn Region trên Console/CLI | Chuyển về `ap-southeast-1` trước khi tìm tài nguyên |
| Public IP đổi | Đối chiếu trang instance | Cập nhật `PUBLIC_IP`; không giữ Elastic IP nếu không cần |
| Thiếu Buildx | `docker buildx version` | Cài plugin đúng nguồn Docker/Ubuntu rồi build lại |
| Không thấy Dockerfile | `pwd`; `find .. -maxdepth 2 -name Dockerfile` | `cd` vào đúng thư mục; không tự đoán build context |
| Container `Exited` | `docker logs --tail 200 fcaj-rag-chat`; `free -h` | Sửa `.env`/model/quyền mount; cân nhắc RAM nếu OOM |
| Không mở được port 80 | `docker ps`; `curl 127.0.0.1`; `Test-NetConnection` | Sửa port mapping, SG hoặc chờ app sẵn sàng |
| S3 `AccessDenied` | `aws sts get-caller-identity`; role/policy/bucket | Gắn đúng instance profile và bổ sung đúng action/prefix |
| Gemini `429` | Log container và quota | Giảm câu hỏi, dùng PDF nhỏ, chờ quota hồi phục |
| Alarm không gửi thông báo | Tab Actions của Alarm | Đây là trạng thái hiện tại; cấu hình/test SNS nếu cần |
| Mất PDF/index | `docker inspect`; kiểm tra host path | Khôi phục đúng bind mount; không ghi dữ liệu chỉ trong container |

Nếu app chưa sẵn sàng, ưu tiên kiểm tra từ trong ra ngoài: process/container → localhost port 80 → Security Group → client. Cách này giúp phân biệt lỗi ứng dụng với lỗi mạng.
