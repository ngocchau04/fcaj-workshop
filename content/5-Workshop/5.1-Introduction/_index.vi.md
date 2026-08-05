---
title: "Giới thiệu"
date: 2026-08-05
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Bối cảnh và vấn đề

Kotaemon là application/framework RAG mã nguồn mở cho phép nạp tài liệu và hỏi đáp theo nội dung đã lập chỉ mục. Bài toán của dự án là đưa ứng dụng đã chạy local lên AWS mà vẫn giữ được PDF, cơ sở dữ liệu và index khi container bị khởi động lại hoặc tạo lại.

RAG được chọn vì kết hợp truy xuất tài liệu với mô hình ngôn ngữ, giúp câu trả lời bám theo ngữ cảnh và hiển thị citation. Kotaemon cung cấp sẵn luồng nạp tài liệu, truy xuất lai và giao diện; nhóm tập trung vào cấu hình Gemini, Docker, triển khai AWS, lưu trữ, sao lưu, giám sát và vận hành.

## Mục tiêu

- Mở giao diện Kotaemon từ trình duyệt thông qua EC2.
- Giữ dữ liệu ngoài lớp ghi tạm thời của container bằng bind mount tới EBS.
- Sao lưu dữ liệu sang bucket S3 riêng tư bằng IAM Role.
- Theo dõi EC2 bằng CloudWatch và chi phí bằng AWS Budgets.
- Kiểm thử chat, citation, tính bền vững dữ liệu và khả năng khôi phục theo bằng chứng.

## Đối tượng

Workshop phù hợp với người đã biết thao tác Linux cơ bản, SSH, Git và Docker, đồng thời có quyền tạo EC2, IAM Role, S3, CloudWatch Alarm và AWS Budget.

## Phạm vi xác nhận

Kết quả hiện tại là **demo-ready MVP** trên một EC2 `t3.medium`. Hệ thống chưa có HTTPS, domain ổn định, high availability, autoscaling, log ứng dụng tập trung, sao lưu tự động, CI/CD hoặc đánh giá RAG định lượng. Các giới hạn này sẽ được giữ rõ trong mọi bước thực hành.
