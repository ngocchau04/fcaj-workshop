---
title: "Worklog Tuần 8"
date: 2026-08-10
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

## Serverless – Document Management System Series

### Tổng quan

Trong tuần 8, em tiếp tục lộ trình học serverless với chuỗi bài về Document Management System. Mục tiêu là hiểu cách một ứng dụng quản lý tài liệu có thể tách riêng phần lưu file, metadata, xác thực, tìm kiếm và observability thành các dịch vụ AWS khác nhau. Chủ đề này hữu ích vì nó thể hiện một mô hình serverless đầy đủ hơn so với một ví dụ CRUD đơn giản.

Cấu trúc em xem xét tập trung vào luồng từ frontend đến Amazon API Gateway, rồi AWS Lambda, Amazon DynamoDB và Amazon S3. Em cũng tìm hiểu cách Amazon CloudFront phân phối nội dung tĩnh, cách Amazon Cognito hoặc AWS Amplify hỗ trợ xác thực, và cách Amazon CloudWatch cùng AWS X-Ray giúp theo dõi và gỡ lỗi request đi qua nhiều dịch vụ được quản lý. Nội dung được viết theo hướng tìm hiểu kiến trúc và thực hành cơ bản, không mô tả rằng hệ thống đã sẵn sàng cho production.

### Công việc dự kiến thực hiện trong tuần

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| 2 | - Xem xét kiến trúc của hệ thống quản lý tài liệu.<br>- Tách bạch giữa file nội dung, metadata và kiểm soát truy cập. | 10/08/2026 | 10/08/2026 |
| 3 | - Tìm hiểu thao tác CRUD với AWS Lambda và Amazon DynamoDB.<br>- Xem cách DynamoDB lưu metadata và trạng thái của tài liệu. | 11/08/2026 | 11/08/2026 |
| 4 | - Khám phá Amazon S3 như lớp lưu trữ cho file tài liệu.<br>- Xem xét khái niệm pre-signed URL để kiểm soát truy cập file. | 12/08/2026 | 12/08/2026 |
| 5 | - Tìm hiểu tích hợp frontend với Amazon API Gateway và xác thực cơ bản bằng Amazon Cognito hoặc AWS Amplify.<br>- Xem xét Amazon CloudFront cho phân phối nội dung. | 13/08/2026 | 13/08/2026 |
| 6 | - Xem xét triển khai bằng AWS SAM, chức năng tìm kiếm và các ý tưởng DevOps cơ bản cho hệ thống.<br>- Tìm hiểu Amazon CloudWatch và AWS X-Ray cho tracing và xử lý sự cố. | 14/08/2026 | 14/08/2026 |

### Công việc đã thực hiện

* Xem xét luồng serverless của hệ thống quản lý tài liệu từ frontend đến Amazon API Gateway, AWS Lambda, Amazon DynamoDB, Amazon S3 và Amazon CloudFront.
* Tìm hiểu sự khác nhau giữa file nội dung tài liệu và metadata của tài liệu, và vì sao mỗi loại nên được lưu ở dịch vụ khác nhau.
* Khám phá cách Amazon S3 phù hợp làm lớp lưu trữ file, trong khi DynamoDB phù hợp hơn cho metadata, trạng thái và dữ liệu tra cứu.
* Xem xét khái niệm pre-signed URL như một cách kiểm soát truy cập file riêng tư mà không cần mở bucket công khai.
* Tìm hiểu cách Amazon Cognito hoặc AWS Amplify hỗ trợ xác thực cho ứng dụng quản lý tài liệu.
* Cân nhắc cách bổ sung chức năng tìm kiếm ở mức cơ bản mà không làm kiến trúc trở nên quá phức tạp.
* Nghiên cứu triển khai bằng AWS SAM và lợi ích của việc mô tả hạ tầng theo cách có thể lặp lại.
* Xem Amazon CloudWatch và AWS X-Ray như các công cụ hỗ trợ ghi log, thu thập metric và tracing phân tán trên toàn bộ luồng request.

### Kết quả đạt được

Đến cuối tuần, em hiểu rõ hơn cách một hệ thống quản lý tài liệu có thể được thiết kế theo hướng serverless. Em có thể phân biệt vai trò của lưu trữ file, lưu trữ metadata, xác thực và tracing, đồng thời hiểu vì sao việc tách bạch trách nhiệm giúp ứng dụng dễ bảo trì hơn. Tuần này cũng củng cố thêm nhận thức rằng thiết kế serverless vẫn cần chú ý đến phân quyền, observability và kiểm soát truy cập dữ liệu.

### Bài học rút ra

Bài học chính là ứng dụng quản lý tài liệu nên lưu từng loại dữ liệu ở dịch vụ phù hợp với pattern truy cập của nó. S3 phù hợp cho file, DynamoDB phù hợp cho metadata, còn API Gateway kết hợp Lambda có thể xử lý request mà không cần lộ chi tiết hạ tầng. Em cũng nhận ra việc gỡ lỗi sẽ dễ hơn nhiều khi CloudWatch logs và X-Ray traces được tính đến từ đầu trong thiết kế.
* Có khả năng kết nối giữa giao diện web và CLI để quản lý tài nguyên AWS song song.

* ...

