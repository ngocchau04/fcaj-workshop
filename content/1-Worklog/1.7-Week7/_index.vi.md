---
title: "Worklog Tuần 7"
date: 2026-08-03
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

## Serverless – Book Store Series

### Tổng quan

Trong tuần 7, em bắt đầu tìm hiểu chuỗi workshop Serverless Book Store để nắm cách một ứng dụng đơn giản có thể được tách thành các lớp frontend, API, compute, xác thực và dữ liệu. Mục tiêu chính là hiểu cách các dịch vụ AWS phối hợp trong một kiến trúc serverless, chứ không phải khẳng định rằng một hệ thống production hoàn chỉnh đã được triển khai.

Tuần này tập trung vào luồng xử lý từ giao diện người dùng đến AWS Lambda và Amazon DynamoDB, với Amazon API Gateway đóng vai trò điểm vào. Em cũng xem xét cách Amazon S3 lưu static asset, cách Amazon Cognito hỗ trợ đăng nhập và cách Amazon CloudWatch theo dõi log cùng lỗi. Chủ đề này giúp em nhìn rõ hơn về thiết kế pay-per-use, hàm stateless và khả năng tự động mở rộng.

### Công việc dự kiến thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| 2 | - Xem xét kiến trúc serverless của ví dụ Book Store.<br>- Theo dõi luồng từ frontend đến API Gateway và AWS Lambda. | 03/08/2026 | 03/08/2026 |
| 3 | - Tìm hiểu cách AWS Lambda xử lý business logic theo hướng stateless.<br>- Xem xét IAM execution role và quyền cơ bản của function. | 04/08/2026 | 04/08/2026 |
| 4 | - Tìm hiểu cách Amazon DynamoDB lưu dữ liệu ứng dụng cho các thao tác CRUD cơ bản.<br>- Xem xét mô hình dữ liệu ở mức đơn giản cho sách, người dùng hoặc đơn hàng. | 05/08/2026 | 05/08/2026 |
| 5 | - Xem xét vai trò của Amazon S3 trong việc lưu static asset cho frontend.<br>- Tìm hiểu cách Amazon Cognito hỗ trợ xác thực người dùng. | 06/08/2026 | 06/08/2026 |
| 6 | - Tìm hiểu triển khai bằng AWS SAM và ý tưởng CI/CD cơ bản cho ứng dụng serverless.<br>- Xem xét CloudWatch metrics, logs và lỗi của Lambda. | 07/08/2026 | 07/08/2026 |

### Công việc đã thực hiện

* Xem xét luồng tổng thể của Book Store serverless: frontend, Amazon API Gateway, AWS Lambda, Amazon DynamoDB, Amazon S3, Amazon Cognito và Amazon CloudWatch.
* Tìm hiểu cách ứng dụng serverless giảm gánh nặng quản trị server nhưng vẫn phụ thuộc vào các tài nguyên AWS phía dưới.
* Khám phá khái niệm hàm Lambda stateless và lý do mỗi request nên mang đủ thông tin để xử lý.
* Làm quen với IAM execution role và nhu cầu giới hạn quyền cho các serverless function.
* Xem xét cách Amazon S3 lưu các file tĩnh như HTML, CSS, JavaScript hoặc hình ảnh của frontend.
* Tìm hiểu cách Amazon Cognito có thể hỗ trợ luồng đăng ký và đăng nhập cho ứng dụng mẫu.
* Nghiên cứu khái niệm triển khai bằng AWS SAM và vai trò của template trong việc dựng hạ tầng lặp lại.
* Xem Amazon CloudWatch như nơi chính để kiểm tra log, lỗi và hành vi invocation của Lambda.

### Kết quả đạt được

Đến cuối tuần, em hiểu rõ hơn cách một ứng dụng serverless đơn giản được ghép từ nhiều dịch vụ AWS được quản lý. Em có thể mô tả luồng request từ frontend sang lớp API, vai trò của Lambda trong xử lý nghiệp vụ, và chức năng của DynamoDB, S3, Cognito và CloudWatch trong kiến trúc tổng thể. Em cũng nhận ra rằng serverless không chỉ tiện lợi mà còn giúp giảm khối lượng vận hành và tự động mở rộng theo nhu cầu.

### Bài học rút ra

Bài học chính là kiến trúc serverless hoạt động tốt khi mỗi thành phần có trách nhiệm rõ ràng. Lambda nên tập trung vào logic nhỏ gọn và stateless, dữ liệu nên được thiết kế theo pattern truy cập, còn xác thực nên tách khỏi business logic. Tuần này giúp em thấy serverless phù hợp với các ứng dụng nhỏ đến vừa như thế nào và vì sao observability cùng phân quyền vẫn quan trọng dù hạ tầng đã do AWS quản lý.

