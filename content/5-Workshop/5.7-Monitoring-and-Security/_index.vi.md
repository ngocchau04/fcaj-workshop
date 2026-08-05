---
title: "Giám sát và bảo mật"
date: 2026-08-05
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

## Theo dõi EC2 bằng CloudWatch

**Mục tiêu:** quan sát các tín hiệu mặc định có sẵn mà không mô tả CloudWatch Agent hoặc Logs như đã triển khai.

Trong **EC2 Console**, chọn instance → Monitoring và xem:

- `CPUUtilization`
- `NetworkIn`
- `NetworkOut`
- `StatusCheckFailed`

Thực hiện một lượt upload/index và chat, sau đó đổi khoảng thời gian của biểu đồ để thấy lưu lượng. Kết quả mong đợi là metrics có datapoint; các chỉ số mặc định không bao gồm RAM, dung lượng đĩa hoặc log ứng dụng.

## Tạo Amazon CloudWatch Alarm

Từ biểu đồ `CPUUtilization`, chọn Create alarm và cấu hình ngưỡng **Greater than 70%**. Đặt tên rõ ràng, kiểm tra đúng instance rồi tạo alarm.

{{% notice warning %}}
Alarm hiện tại **không có SNS hoặc email action**. Nó chỉ đổi trạng thái trong AWS Console và không gửi thông báo chủ động. SNS/email là cải tiến tùy chọn sau khi được cấu hình và kiểm thử nhận thông báo.
{{% /notice %}}

**Kết quả mong đợi:** Alarm xuất hiện với metric, threshold và instance đúng; trường Actions thể hiện không có action. Trạng thái `Insufficient data` ngay sau khi tạo có thể xảy ra trong lúc chờ datapoint.

## Kiểm tra bảo mật

**Mục tiêu:** xác nhận các kiểm soát đã có và ghi nhận giới hạn HTTP.

**EC2 Ubuntu, trong repository:**

```bash
cd ~/fcaj-rag-chat
git check-ignore .env
git status --short
git ls-files | grep -E '(^|/)(\.env|.*\.pem)$' && echo "Review tracked secret files" || true
stat -c '%a %n' .env
```

Kết quả mong đợi: `.env` được ignore, không có PEM/`.env` trong file tracked và quyền `.env` là `600`. Không in giá trị API key ra terminal.

**AWS Console:**

1. S3 Block Public Access đang bật; không có public bucket policy/ACL.
2. SSH 22 chỉ từ `YOUR_IP/32`.
3. HTTP 80 chỉ mở trong thời gian/phạm vi demo cần thiết.
4. EC2 dùng IAM Role; không có Access Key dài hạn trong `.env` hoặc `~/.aws/credentials`.
5. Chỉ các action S3 cần thiết được cấp cho đúng bucket/prefix.

HTTP qua Public IPv4 không bảo vệ dữ liệu trên đường truyền. Không dùng tài liệu nhạy cảm, đổi credential mặc định của Kotaemon và thu hẹp cổng 80 sau demo.

## Quy tắc bằng chứng

Trước khi đưa ảnh vào workshop, che account ID, Public IPv4, ARN, username, email, instance ID, API key và password. Ảnh cần đủ rõ để đọc tên metric/rule nhưng không để lộ giá trị nhạy cảm.

{{% notice note %}}
**TODO bằng chứng:** bổ sung ảnh bốn metric, Alarm CPU >70% với trường Actions trống, kiểm tra `.env`, S3 private, Security Group và IAM Role. Báo cáo xác nhận monitoring/security cơ bản nhưng các ảnh rời không có trong DOCX được cung cấp.
{{% /notice %}}
