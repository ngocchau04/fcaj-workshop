---
title: "Chi phí, dọn dẹp và hướng phát triển"
date: 2026-08-05
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

## Ước tính chi phí

Các số dưới đây là dữ liệu nội bộ trong báo cáo, không phải báo giá AWS hiện tại. Bảng đối chiếu dùng root EBS khoảng 30 GiB, không tính CloudWatch Logs vì chưa triển khai, giữ EC2/Public IPv4/S3/một Alarm theo file kế hoạch và cộng dự phòng 15%. Hãy kiểm tra lại bằng AWS Pricing Calculator tại ngày triển khai.

| Kịch bản | Dự toán Excel: EBS 60 GiB + Logs | Đối chiếu: EBS ~30 GiB, không Logs | Đánh giá với budget 15 USD |
|---|---:|---:|---|
| 60 giờ/tháng | 11,36 USD | khoảng 7,48 USD | Dưới ngân sách |
| 120 giờ/tháng | 15,35 USD | khoảng 11,47 USD | Dự toán Excel vượt nhẹ |
| Chạy 24/7 | 55,89 USD | khoảng 52,00 USD | Không phù hợp demo |

Stop EC2 khi không dùng giúp giảm compute cost, nhưng root EBS và S3 vẫn tính phí lưu trữ. Public IPv4/Elastic IP và các tài nguyên khác cũng cần được kiểm tra theo cách tính phí tại thời điểm sử dụng.

## Dọn dẹp

**Mục tiêu:** bảo toàn bằng chứng và backup trước khi loại bỏ tài nguyên phát sinh phí.

1. Lưu ảnh đã che thông tin và tài liệu nộp.
2. Chạy backup cuối; kiểm tra object, số tệp và dung lượng.
3. Stop EC2 khi chỉ tạm ngừng; Terminate sau khi xác nhận không còn nhu cầu.
4. Kiểm tra root EBS/volume rời và xóa volume không còn dùng sau khi đã backup.
5. Xóa snapshot thừa và giải phóng Elastic IP nếu có.
6. Giữ S3 private; nếu không còn cần, empty rồi xóa bucket.
7. Xóa CloudWatch Alarm và log group thử nghiệm nếu từng tạo.
8. Xóa custom Security Group sau khi không còn resource tham chiếu.
9. Gỡ/xóa IAM Role và policy dành riêng cho dự án.
10. Xóa `.env` trên máy đã hủy và luân phiên Gemini API key nếu có nguy cơ lộ.
11. Kiểm tra Billing và Cost Explorer sau khi dọn dẹp.

{{% notice warning %}}
Cleanup hiện **chưa được thực hiện** vì tài nguyên còn phục vụ báo cáo. Không đánh dấu hoàn thành cho đến khi có ảnh trạng thái tài nguyên và kiểm tra billing sau dọn dẹp.
{{% /notice %}}

## Kết luận

Workshop tạo quy trình triển khai **demo-ready MVP**: Kotaemon chạy trên một EC2, root EBS volume giữ dữ liệu qua bind mount, S3 giữ bản sao riêng tư, IAM Role cấp quyền tạm thời, CloudWatch cung cấp metrics/Alarm cơ bản và AWS Budgets theo dõi chi phí. Gemini chat và embedding vẫn là dịch vụ bên ngoài AWS.

Kiến trúc một EC2 dễ hiểu, nhanh và tiết kiệm cho demo nhưng có single point of failure, Public IPv4 có thể đổi, HTTP không mã hóa và không tự mở rộng. Vì vậy không thể gọi hệ thống production-ready.

## Hướng phát triển

Ưu tiên theo thứ tự:

1. Hoàn thiện bằng chứng persistence, restore và cleanup.
2. Thêm HTTPS và domain ổn định.
3. Thêm action SNS/email cho Alarm và kiểm thử nhận thông báo.
4. Thu thập RAM, disk và application logs bằng CloudWatch Agent/Logs với retention phù hợp.
5. Tự động hóa backup, retention và restore test định kỳ.
6. Xây dựng bộ câu hỏi chuẩn để đo retrieval top 10, độ bám nguồn, citation, P50/P95 và thời gian indexing.
7. Thêm CI/CD sau khi quy trình build/deploy đã ổn định.
8. Chỉ cân nhắc ALB, ECS, ECR và EFS khi có nhu cầu nhiều instance, SLA và ngân sách.
9. Chỉ ghi Amazon Bedrock/Cohere Multilingual là đã tích hợp sau khi cấu hình, build, deploy, index lại và kiểm thử thành công.
10. GraphRAG là hướng nghiên cứu tương lai, không phải tính năng của hệ thống hiện tại.
