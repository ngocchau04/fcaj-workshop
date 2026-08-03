---
title: "Worklog Tuần 1"
date: 2026-06-22
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

## Khám phá các dịch vụ AWS – Xây dựng nền tảng AWS

### Tổng quan

Trong tuần đầu, em tập trung xây dựng kiến thức về điện toán đám mây và các dịch vụ AWS cốt lõi. Mục tiêu là hiểu cách các thành phần phối hợp trước khi lựa chọn kiến trúc cho project Kotaemon RAG. Giai đoạn này chỉ tập trung vào khái niệm và vai trò dịch vụ, chưa triển khai project chính.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| 2 | - Tìm hiểu khái niệm cơ bản về AWS và điện toán đám mây.<br>- Tìm hiểu cách tài nguyên cloud được cấp phát và quản lý theo nhu cầu.<br>- Làm quen với AWS Management Console và AWS Region. | 22/06/2026 | 22/06/2026 |
| 3 | - Tìm hiểu cách quản lý tài khoản và kiểm soát chi phí AWS.<br>- Phân biệt IAM User, IAM Group và IAM Role.<br>- Tìm hiểu nguyên tắc cấp quyền tối thiểu. | 23/06/2026 | 23/06/2026 |
| 4 | - Tìm hiểu các thành phần cơ bản của mạng AWS:<br>&emsp;+ VPC<br>&emsp;+ Subnet<br>&emsp;+ Route table<br>&emsp;+ Security group | 24/06/2026 | 24/06/2026 |
| 5 | - Tìm hiểu vai trò của Amazon EC2 và các yếu tố khi lựa chọn instance type.<br>- So sánh lưu trữ đối tượng Amazon S3 với lưu trữ khối Amazon EBS. | 25/06/2026 | 25/06/2026 |
| 6 | - Tìm hiểu metric, log và alarm của Amazon CloudWatch.<br>- Xem xét cách dịch vụ định danh, mạng, điện toán, lưu trữ và giám sát phối hợp với nhau.<br>- Chuẩn bị nền tảng để đánh giá kiến trúc Kotaemon RAG. | 26/06/2026 | 26/06/2026 |

### Công việc đã hoàn thành

* Tìm hiểu AWS, điện toán đám mây và cách tài nguyên được cấp phát theo nhu cầu.
* Làm quen với AWS Management Console; tìm hiểu ảnh hưởng của Region đến độ trễ, khả năng cung cấp, tuân thủ và chi phí.
* Tìm hiểu quản lý tài khoản, theo dõi mức sử dụng và tránh tài nguyên không cần thiết.
* Phân biệt IAM User, IAM Group và IAM Role; tìm hiểu nguyên tắc cấp quyền tối thiểu.
* Tìm hiểu kiến trúc mạng cơ bản gồm VPC, subnet, route table và security group.
* Tìm hiểu Amazon EC2 và cách cân nhắc workload, cấu hình, chi phí khi chọn instance type.
* So sánh lưu trữ đối tượng Amazon S3 với lưu trữ khối Amazon EBS.
* Tìm hiểu metric, log và alarm của Amazon CloudWatch trong hoạt động giám sát.
* Xem xét cách dịch vụ định danh, mạng, điện toán, lưu trữ và giám sát kết hợp thành kiến trúc AWS thực tế.

### Kết quả đạt được

Đến cuối tuần, em đã hiểu vai trò của các dịch vụ AWS cốt lõi; phân biệt được IAM User, IAM Group và IAM Role; đồng thời hiểu chức năng của VPC, EC2, S3, EBS và CloudWatch. Lựa chọn dịch vụ cần cân nhắc chi phí, bảo mật, công sức vận hành và độ phức tạp.

### Bài học rút ra

Bài học quan trọng là cần đánh giá các dịch vụ như thành phần của một hệ thống. Kiến trúc phải dựa trên yêu cầu rõ ràng và cân bằng bảo mật, chi phí, khả năng mở rộng với khả năng bảo trì. Tuần này tạo nền tảng để em đánh giá kiến trúc và chuẩn bị cho project Kotaemon RAG ở các tuần sau.
