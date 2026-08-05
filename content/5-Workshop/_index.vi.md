---
title: "Workshop"
date: 2026-08-05
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

Workshop này hướng dẫn triển khai một **demo-ready MVP** từ môi trường local lên Amazon EC2. Kotaemon chạy trong Docker, dữ liệu được giữ trên root EBS volume, sao lưu thủ công sang Amazon S3, giám sát bằng các chỉ số EC2 trên Amazon CloudWatch và kiểm soát chi phí bằng AWS Budgets. Gemini API cung cấp mô hình chat và embedding từ bên ngoài AWS.

{{% notice warning %}}
Đây là kiến trúc một máy chủ dành cho demo, chưa phải hệ thống production-ready. Workshop không xem ALB, ECS, ECR, EFS, CloudWatch Logs, CloudWatch Agent, SNS, Systems Manager Parameter Store, Amazon Bedrock hoặc Cohere là thành phần đã triển khai.
{{% /notice %}}

## Lộ trình

1. [Giới thiệu](5.1-introduction/)
2. [Kiến trúc](5.2-architecture/)
3. [Điều kiện tiên quyết và chạy local](5.3-prerequisites-and-local/)
4. [Kiểm soát chi phí và khởi tạo EC2](5.4-cost-and-ec2/)
5. [Triển khai và lưu dữ liệu bền vững](5.5-deploy-and-persist/)
6. [Sao lưu và khôi phục](5.6-backup-and-restore/)
7. [Giám sát và bảo mật](5.7-monitoring-and-security/)
8. [Vận hành và xử lý sự cố](5.8-operations-and-troubleshooting/)
9. [Chi phí, dọn dẹp và hướng phát triển](5.9-cost-cleanup-and-future/)

## Kết quả sau workshop

Bạn sẽ có một quy trình có thể lặp lại để build và chạy Kotaemon, truy cập giao diện qua `http://PUBLIC_IP`, kiểm tra bind mount EBS, sao lưu sang S3 bằng IAM Role, theo dõi EC2 và dọn dẹp tài nguyên đúng thứ tự.

Các bước chưa có bằng chứng hoàn chỉnh được đánh dấu **TODO bằng chứng** và không được xem là đã xác nhận.
