---
title: "Kiểm soát chi phí và khởi tạo EC2"
date: 2026-08-05
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

## Tạo AWS Budget trước khi triển khai

**Mục tiêu:** nhìn thấy sớm nguy cơ vượt ngân sách demo.

Trong **AWS Console**, chọn Billing and Cost Management → Budgets → Create budget:

1. Chọn Cost budget theo tháng.
2. Đặt ngân sách `15 USD`.
3. Tạo ngưỡng `80%` tương ứng `12 USD` và `100%` tương ứng `15 USD`.
4. Chỉ nhập email của người nhận trong Console; che email khi chụp bằng chứng.

**Kết quả mong đợi:** trang Budgets hiển thị ngân sách 15 USD và hai ngưỡng. AWS Budgets có độ trễ dữ liệu và chỉ cảnh báo, không tự Stop hoặc Terminate EC2.

## Khởi tạo EC2

**Mục tiêu:** tạo máy chủ phù hợp với kiến trúc đã xác nhận.

Trong **EC2 Console**, chọn Region **Asia Pacific (Singapore) — `ap-southeast-1`**, sau đó Launch instance với:

| Thuộc tính | Giá trị |
|---|---|
| Hệ điều hành | Ubuntu LTS được AWS hỗ trợ |
| Instance type | `t3.medium` — 2 vCPU, 4 GiB RAM |
| Key pair | Chọn key pair của nhóm; tải và giữ file PEM an toàn |
| Network | VPC và public subnet dùng cho demo |
| Public IPv4 | Enable |
| Root EBS | Khoảng 30 GiB theo cấu hình đối chiếu của báo cáo |

Không đưa account ID, instance ID, Public IPv4 hoặc tên key thật vào ảnh công khai. Chờ instance ở trạng thái `Running` và Status checks `2/2`.

## Cấu hình Security Group

**Mục tiêu:** chỉ mở hai cổng mà kiến trúc hiện tại cần.

| Type | Port | Source | Mục đích |
|---|---:|---|---|
| SSH | 22 | `YOUR_IP/32` | Quản trị từ một địa chỉ IP |
| HTTP | 80 | Phạm vi người xem demo; `0.0.0.0/0` chỉ khi thật sự cần demo công khai | Truy cập Kotaemon |

Không mở cổng `7860`: Docker sẽ chuyển cổng 80 của EC2 vào 7860 của container. HTTP không mã hóa dữ liệu; không tải tài liệu nhạy cảm và đóng hoặc thu hẹp rule sau demo.

**Local PowerShell — xác nhận kết nối:**

```powershell
ssh -i "KEY_FILE" ubuntu@PUBLIC_IP
Test-NetConnection PUBLIC_IP -Port 80
```

Lệnh kiểm tra cổng 80 chỉ thành công sau khi container chạy. Nếu SSH timeout, lấy Public IPv4 hiện tại, kiểm tra IP mạng của bạn và xác nhận Security Group đang gắn đúng instance.

{{% notice note %}}
**TODO bằng chứng:** chụp trang instance `Running`/`2/2`, cấu hình root EBS và hai inbound rules sau khi đã che account ID, instance ID, IP, username và tên key pair. Báo cáo xác nhận các bước này nhưng không cung cấp ảnh rời trong DOCX.
{{% /notice %}}
