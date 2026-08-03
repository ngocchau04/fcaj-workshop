---
title: "Worklog Tuần 3"
date: 2026-07-06
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

## Tối ưu hệ thống – Nâng cao chất lượng vận hành cloud

### Tổng quan

Trong tuần thực tập thứ ba, em tìm hiểu cách đánh giá và cải thiện một hệ thống AWS sau giai đoạn triển khai ban đầu. Em hệ thống hóa các chủ đề tối ưu theo năm nhóm: vận hành, bảo mật, độ tin cậy, hiệu năng và chi phí. Mục tiêu là hiểu các quyết định kiến trúc và dịch vụ AWS liên quan đến từng nhóm, không khẳng định rằng toàn bộ giải pháp nâng cao đã được triển khai.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| 2 | - Tìm hiểu tự động hóa vận hành, giám sát, tagging, quản trị từ xa và Infrastructure as Code.<br>- Xác định cách các khả năng này hỗ trợ vận hành nhất quán và xử lý sự cố. | 06/07/2026 | 06/07/2026 |
| 3 | - Xem xét kiểm soát định danh, permissions boundary, đánh giá bảo mật, bảo vệ ứng dụng và mã hóa.<br>- Liên hệ các biện pháp này với nguyên tắc cấp quyền tối thiểu và bảo mật nhiều lớp. | 07/07/2026 | 07/07/2026 |
| 4 | - Tìm hiểu chiến lược backup, tính sẵn sàng cao, khả năng chịu lỗi và kết nối nhiều VPC.<br>- Xem xét yêu cầu khôi phục và các tình huống lỗi. | 08/07/2026 | 08/07/2026 |
| 5 | - Tìm hiểu container, tự động hóa triển khai, lựa chọn lưu trữ, nền tảng dữ liệu và thiết kế database có khả năng mở rộng.<br>- Xác định các yếu tố ảnh hưởng đến hiệu năng. | 09/07/2026 | 09/07/2026 |
| 6 | - Tìm hiểu right-sizing, cam kết sử dụng, trực quan hóa chi phí và phân tích mức sử dụng.<br>- Tổng hợp ảnh hưởng của năm nhóm tối ưu đến quyết định kiến trúc. | 10/07/2026 | 10/07/2026 |

### Công việc đã hoàn thành

* **Vận hành:** Tìm hiểu tự động hóa với [AWS Lambda](https://000022.awsstudygroup.com/), giám sát bằng [Amazon CloudWatch và Grafana](https://000029.awsstudygroup.com/), quản lý tài nguyên bằng [tag và Resource Groups](https://000027.awsstudygroup.com/), kiểm soát [EC2 bằng tag qua IAM](https://000028.awsstudygroup.com/), tự động hóa với [AWS Systems Manager](https://000031.awsstudygroup.com/), truy cập qua [Session Manager](https://000058.awsstudygroup.com/) và Infrastructure as Code với [AWS CloudFormation](https://000037.awsstudygroup.com/).
* **Bảo mật:** Nghiên cứu [AWS Single Sign-On](https://000012.awsstudygroup.com/), [IAM permissions boundary](https://000030.awsstudygroup.com/), [điều kiện giới hạn chuyển role](https://000044.awsstudygroup.com/), đánh giá bằng [AWS Security Hub](https://000018.awsstudygroup.com/), bảo vệ ứng dụng với [AWS WAF](https://000026.awsstudygroup.com/) và quản lý khóa bằng [AWS KMS](https://000033.awsstudygroup.com/).
* **Độ tin cậy:** Xem xét kế hoạch backup với [AWS Backup](https://000013.awsstudygroup.com/), kết nối trực tiếp bằng [VPC Peering](https://000019.awsstudygroup.com/) và quản lý kết nối tập trung với [AWS Transit Gateway](https://000020.awsstudygroup.com/).
* **Hiệu năng:** Tìm hiểu [Docker](https://000015.awsstudygroup.com/), [Amazon ECS](https://000016.awsstudygroup.com/), triển khai qua [AWS CodePipeline](https://000017.awsstudygroup.com/), [tự động hóa triển khai ứng dụng](https://000023.awsstudygroup.com/), [File Storage Gateway](https://000024.awsstudygroup.com/), [Amazon FSx](https://000025.awsstudygroup.com/), [data lake trên AWS](https://000035.awsstudygroup.com/) và [kiến trúc DynamoDB nâng cao](https://000039.awsstudygroup.com/).
* **Chi phí:** Nghiên cứu [Savings Plans và Reserved capacity](https://000042.awsstudygroup.com/), [tối ưu tài nguyên Amazon EC2](https://000032.awsstudygroup.com/), [trực quan hóa chi phí](https://000034.awsstudygroup.com/) và phân tích nâng cao bằng [AWS Glue và Amazon Athena](https://000040.awsstudygroup.com/).

### Kết quả đạt được

Đến cuối tuần, em có thể phân loại yêu cầu tối ưu và liên hệ chúng với các khả năng phù hợp của AWS. Em hiểu rằng giám sát và tự động hóa hỗ trợ vận hành; kiểm soát nhiều lớp tăng cường bảo mật; backup và kết nối dự phòng cải thiện độ tin cậy; lựa chọn compute và storage ảnh hưởng đến hiệu năng; còn phân tích mức sử dụng giúp đưa ra quyết định chi phí. Em cũng xây dựng được checklist ban đầu để đánh giá kiến trúc trong tương lai.

### Bài học rút ra

Tối ưu là một quá trình liên tục, không phải bước cuối cùng sau triển khai. Cải thiện một khía cạnh có thể tạo ra đánh đổi ở khía cạnh khác; chẳng hạn, tăng tính sẵn sàng có thể làm tăng chi phí và độ phức tạp vận hành. Vì vậy, quyết định tối ưu cần dựa trên yêu cầu đo lường được, dữ liệu giám sát và nhu cầu thực tế của workload.
