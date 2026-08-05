---
title: "Kiến trúc"
date: 2026-08-05
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

## Kiến trúc AWS đang triển khai

Trước khi xem sơ đồ, lưu ý đường viền triển khai hiện tại chỉ gồm VPC/Security Group, EC2, root EBS volume, S3, IAM, CloudWatch và Budgets. Gemini nằm ngoài AWS.

![Kiến trúc AWS của RAG Chat Kotaemon](/images/2-Proposal/rag-aws-architecture.png)

*Hình 5.2-1 — Kiến trúc triển khai: trình duyệt truy cập EC2, EBS giữ dữ liệu hoạt động, S3 giữ bản sao lưu, CloudWatch giám sát và Budgets theo dõi chi phí. Kết quả mong đợi là người đọc phân biệt được luồng web, dữ liệu và quản trị trước khi tạo tài nguyên.*

Luồng chính:

- Web: trình duyệt → Public IPv4 → Security Group → EC2 cổng 80 → container cổng 7860.
- Dữ liệu: Kotaemon `/app/ktem_app_data` → bind mount → `/opt/fcaj/ktem_app_data` trên root EBS volume.
- Sao lưu: EC2 → AWS CLI → IAM Role → `s3://BUCKET_NAME/ktem_app_data/`.
- Giám sát: chỉ số EC2 → CloudWatch → Alarm CPU; người vận hành kiểm tra trên Console.
- Chi phí: dữ liệu billing → AWS Budgets → ngưỡng 80% và 100%.
- Mô hình: Kotaemon trên EC2 → Gemini API bên ngoài AWS.

## Luồng Hybrid RAG

![Luồng xử lý Hybrid RAG](/images/2-Proposal/rag-processing-flow.png)

*Hình 5.2-2 — Luồng xử lý được đối chiếu từ báo cáo và mã nguồn đã phân tích. Sau bước này, người đọc cần hiểu Kotaemon là framework, không phải model AI.*

Luồng lập chỉ mục là PDF/URL → nạp và chuẩn hóa → chunk 1.024 token, overlap 256 → Gemini embedding → Chroma lưu vector, LanceDB lưu tài liệu/full-text và SQLite lưu metadata/cấu hình. Khi có câu hỏi, hệ thống tạo query embedding, kết hợp vector search với full-text search, lấy mặc định 10 đoạn, tạo context, gọi Gemini chat và hiển thị citation. Đây là **standard Hybrid RAG**, không phải GraphRAG; danh sách reranker hiện để trống.

## Trạng thái dịch vụ

| Nhóm | Thành phần | Trạng thái thực tế |
|---|---|---|
| Chính | EC2, EBS, S3 | Đã triển khai |
| Hỗ trợ | IAM Role, VPC, Security Group, AWS Budgets | Đã triển khai |
| Một phần | CloudWatch metrics và CPU Alarm | Có metrics/alarm; chưa có action, Agent hoặc Logs |
| Ngoài AWS | Gemini chat và embedding | Đã cấu hình |
| Chưa dùng | ALB, ECS, ECR, EFS, NAT Gateway | Không thuộc kiến trúc hiện tại |
| Tương lai | SNS, Parameter Store, Bedrock/Cohere, GraphRAG | Chưa tích hợp hoặc kiểm thử |

Sơ đồ kiến trúc hiện trạng trong báo cáo còn đánh dấu riêng các thành phần chưa triển khai:

![Kiến trúc hiện trạng và khoảng trống](/images/2-Proposal/rag-current-architecture.png)

*Hình 5.2-3 — Sơ đồ trạng thái dùng để tránh nhầm phần đang chạy với lộ trình. Kết quả mong đợi là không đưa dịch vụ tương lai vào các bước triển khai bắt buộc.*
