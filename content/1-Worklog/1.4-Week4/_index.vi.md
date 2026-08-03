---
title: "Worklog Tuần 4"
date: 2026-07-13
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

## Hiện đại hóa ứng dụng – Chuyển đổi sang kiến trúc cloud-native

### Tổng quan

Trong tuần thực tập thứ tư, em tìm hiểu cách chuyển đổi ứng dụng monolith truyền thống thành hệ thống cloud-native có khả năng mở rộng. Nội dung bao gồm phân rã dịch vụ, serverless, thiết kế API, giao tiếp bất đồng bộ, tự động hóa triển khai và bảo mật ứng dụng hiện đại. Em sử dụng các workshop được cung cấp để hiểu vai trò của từng pattern và dịch vụ AWS, không giả định rằng một hệ thống production hoàn chỉnh đã được triển khai.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| 2 | - Xem xét hạn chế của ứng dụng monolith.<br>- Tìm hiểu phân rã dịch vụ, bounded context và quá trình chuyển đổi từng bước sang microservices. | 13/07/2026 | 13/07/2026 |
| 3 | - Tìm hiểu tái cấu trúc dữ liệu và workflow.<br>- Nghiên cứu messaging bất đồng bộ, giao tiếp event-driven và điều phối workflow bằng AWS Step Functions. | 14/07/2026 | 14/07/2026 |
| 4 | - Tìm hiểu tương tác serverless giữa AWS Lambda, Amazon S3 và Amazon DynamoDB.<br>- Xem xét API Gateway, AWS AppSync và triển khai bằng AWS SAM. | 15/07/2026 | 15/07/2026 |
| 5 | - Tìm hiểu cách Single Page Application giao tiếp với backend API.<br>- Xem xét xác thực bằng Amazon Cognito và cấu hình SSL cho ứng dụng serverless. | 16/07/2026 | 16/07/2026 |
| 6 | - Tìm hiểu CI/CD, tự động phát hành, xử lý đơn hàng bằng Amazon SQS và Amazon SNS, cùng hoạt động giám sát.<br>- Xem xét khả năng tích hợp dịch vụ AI trên AWS. | 17/07/2026 | 17/07/2026 |

### Công việc đã hoàn thành

* **Phân rã ứng dụng:** Nghiên cứu [migration ứng dụng monolith](https://000050.awsstudygroup.com/), [tạo microservice](https://000052.awsstudygroup.com/) và [tái cấu trúc dữ liệu cùng workflow](https://000053.awsstudygroup.com/) để hiểu cách tách dần trách nhiệm của ứng dụng.
* **Messaging và điều phối:** Tìm hiểu [messaging và eventing cho microservices](https://000054.awsstudygroup.com/), [AWS Step Functions](https://000047.awsstudygroup.com/) và xử lý đơn hàng bằng [Amazon SQS cùng Amazon SNS](https://000083.awsstudygroup.com/).
* **Serverless và API:** Xem xét tương tác giữa AWS Lambda với [Amazon S3 và DynamoDB](https://000078.awsstudygroup.com/), frontend truy cập qua [Amazon API Gateway](https://000079.awsstudygroup.com/), triển khai bằng [AWS SAM](https://000080.awsstudygroup.com/) và GraphQL API với [AWS AppSync](https://000086.awsstudygroup.com/).
* **Frontend và bảo mật:** Nghiên cứu cách [tạo và xác thực Single Page Application](https://000055.awsstudygroup.com/), sử dụng [Amazon Cognito](https://000081.awsstudygroup.com/) và [cấu hình SSL cho ứng dụng serverless](https://000082.awsstudygroup.com/).
* **Triển khai và vận hành:** Tìm hiểu [tự động phát hành ứng dụng](https://000051.awsstudygroup.com/), CI/CD serverless với [AWS CodePipeline](https://000084.awsstudygroup.com/) và giám sát bằng [Amazon CloudWatch cùng AWS X-Ray](https://000085.awsstudygroup.com/).
* **Khả năng mở rộng chức năng:** Xem xét ví dụ về [dịch vụ AI trên AWS](https://000056.awsstudygroup.com/) để hiểu khả năng tích hợp AI khi yêu cầu ứng dụng phù hợp.

### Kết quả đạt được

Đến cuối tuần, em hiểu sự khác nhau cơ bản giữa ứng dụng monolith, microservices và thành phần serverless. Em có thể mô tả cách API cung cấp chức năng, queue và event giảm phụ thuộc trực tiếp, còn Step Functions điều phối workflow nhiều bước. Em cũng nhận biết vai trò của Cognito, SAM, CodePipeline, CloudWatch và X-Ray trong bảo mật, triển khai và vận hành.

### Bài học rút ra

Hiện đại hóa ứng dụng cần xuất phát từ yêu cầu kỹ thuật và nghiệp vụ rõ ràng, thay vì thay thế toàn bộ thành phần cùng lúc. Phân rã đem lại khả năng mở rộng và triển khai độc lập nhưng cũng làm tăng độ phức tạp của hệ thống phân tán. Cách tiếp cận từng bước với ranh giới dịch vụ rõ ràng, workflow quan sát được, API an toàn và quy trình triển khai tự động sẽ thực tế hơn việc viết lại toàn bộ ngay lập tức.
