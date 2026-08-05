---
title: "Các bài blogs đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---


### [Blog 1 - EC2 tưởng đơn giản mà không đơn giản](3.1-Blog1/)
Blog chia sẻ những kinh nghiệm thực tế khi làm lab với Amazon EC2, bao gồm sự khác nhau giữa Stop và Terminate, cách tính số giờ Free Tier, kiểm soát chi phí và tự động dừng instance bằng Amazon EventBridge kết hợp AWS Lambda.

### [Blog 2 - Xử lý lỗi HTTP 429 khi gọi Gemini API trên AWS](3.2-Blog2/)
Blog trình bày nguyên nhân Gemini API trả về HTTP 429 khi tải tăng trên EC2 và cách nhóm xử lý bằng exponential backoff, jitter, batching, chunking, Amazon Bedrock fallback cùng Amazon CloudWatch.

### [Blog 3 - Đừng hardcode Gemini API key trong ECS Task Definition](3.3-Blog3/)
Blog phân tích rủi ro khi đặt API key trực tiếp trong ECS Task Definition và hướng dẫn tham chiếu SecureString từ AWS Systems Manager Parameter Store bằng Task Execution Role theo nguyên tắc least privilege.
