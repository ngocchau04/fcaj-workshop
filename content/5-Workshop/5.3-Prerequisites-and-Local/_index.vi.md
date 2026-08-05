---
title: "Điều kiện tiên quyết và chạy local"
date: 2026-08-05
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

## Chuẩn bị

**Mục tiêu:** có đủ công cụ và xác nhận ứng dụng hoạt động trước khi phát sinh chi phí AWS.

- Tài khoản AWS có quyền với EC2, EBS, S3, IAM, CloudWatch và Budgets.
- Region `ap-southeast-1` (Singapore).
- Git, Docker Desktop và SSH client trên máy local.
- Kho mã nguồn của nhóm và file PEM cho EC2.
- Gemini API key hợp lệ.
- Kiến thức cơ bản về PowerShell và Ubuntu Bash.

{{% notice warning %}}
Không commit `.env`, PEM, API key hoặc thông tin đăng nhập. Kho mã nguồn ứng dụng không có trong workspace Hugo này nên workshop dùng `REPOSITORY_URL`; hãy thay bằng URL thật của nhóm. Không dùng dấu `\` của Bash để nối lệnh PowerShell.
{{% /notice %}}

## Clone và kiểm tra cấu trúc

**Local PowerShell:**

```powershell
git clone REPOSITORY_URL fcaj-rag-chat
Set-Location .\fcaj-rag-chat
Test-Path .\Dockerfile
Get-ChildItem -Force
```

`Test-Path` phải trả về `True`. Nếu Dockerfile nằm trong thư mục con, chuyển vào đúng thư mục đó trước khi build; không tự đoán đường dẫn.

## Tạo cấu hình local

Nếu repository có file mẫu, sao chép rồi chỉnh sửa:

```powershell
Copy-Item .\.env.example .\.env
notepad .\.env
```

Nếu không có `.env.example`, dùng đúng tên biến được repository mô tả. Chỉ nhập giá trị dạng `YOUR_GEMINI_API_KEY` trong tài liệu công khai. Sau đó kiểm tra `.env` không được Git theo dõi:

```powershell
git check-ignore .env
git status --short
```

Kết quả mong đợi: `git check-ignore` hiển thị `.env`, còn `git status` không đưa file này vào danh sách commit.

## Build và chạy container

**Local PowerShell, tại thư mục chứa Dockerfile:**

```powershell
$env:DOCKER_BUILDKIT = "1"
docker build --target lite -t fcaj-rag-chat:v1 .
docker run --rm --name fcaj-rag-chat-local --env-file .\.env -p 7860:7860 fcaj-rag-chat:v1
```

Mở `http://localhost:7860`. Trong giao diện Kotaemon, chọn Gemini chat model và Gemini embedding model theo cấu hình đã kiểm thử của repository; không gọi Kotaemon là model. Tải một PDF nhỏ, chờ lập chỉ mục, đặt câu hỏi có câu trả lời nằm trong PDF và kiểm tra citation trỏ về đúng tài liệu.

**Kết quả mong đợi:** giao diện mở được, PDF được lập chỉ mục, câu trả lời có citation và terminal không có lỗi model/quota.

**Lỗi thường gặp:**

- `Dockerfile not found`: đang ở sai thư mục.
- Target `lite` không tồn tại: Dockerfile đang dùng khác phiên bản báo cáo; kiểm tra tên stage trước khi đổi lệnh.
- Gemini `429`: giảm số lần thử, dùng PDF nhỏ và chờ quota hồi phục.
- Không có citation: xác nhận indexing đã hoàn tất và Gemini embedding đã được chọn.

{{% notice note %}}
**TODO bằng chứng:** bổ sung ba ảnh đã che secret: terminal build/run thành công, màn hình cấu hình Gemini chat/embedding và câu trả lời có citation. Báo cáo ghi bước local đã hoàn thành nhưng DOCX/checklist cung cấp không chứa các ảnh này.
{{% /notice %}}
