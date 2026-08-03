---
title: "Worklog Tuần 5"
date: 2026-07-20
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

## Dịch vụ container – Làm chủ điều phối container

### Tổng quan

Trong tuần thực tập thứ năm, em tìm hiểu hệ sinh thái dịch vụ container của AWS và các yếu tố cần cân nhắc khi vận hành ứng dụng container ở nhiều mức độ phức tạp. Nội dung gồm kiến thức container cơ bản, triển khai gọn nhẹ với Amazon Lightsail, điều phối bằng Amazon ECS và Amazon EKS, thực thi serverless qua AWS Fargate và tích hợp CI/CD. Em cũng xem xét bảo mật, giám sát, quản lý traffic và độ phức tạp vận hành khi lựa chọn nền tảng.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| 2 | - Ôn lại Docker image, container, registry và tối ưu image.<br>- Tìm hiểu cách triển khai container gọn nhẹ bằng Amazon Lightsail Containers. | 20/07/2026 | 20/07/2026 |
| 3 | - Tìm hiểu các khái niệm Amazon ECS gồm cluster, task definition, service và scaling.<br>- Xem xét cách AWS Fargate chạy container mà không cần trực tiếp quản lý server. | 21/07/2026 | 21/07/2026 |
| 4 | - Tìm hiểu Amazon EKS, Kubernetes workload, cluster networking và add-on.<br>- So sánh trách nhiệm vận hành giữa ECS, EKS và Fargate. | 22/07/2026 | 22/07/2026 |
| 5 | - Tìm hiểu quy trình phân phối container bằng AWS CodePipeline.<br>- Xem xét quản lý image, quét bảo mật, kiểm soát triển khai và rollback. | 23/07/2026 | 23/07/2026 |
| 6 | - Tìm hiểu CI/CD cho EKS bằng CodePipeline và GitHub.<br>- Xem xét service mesh, observability, runtime security và yêu cầu giám sát container. | 24/07/2026 | 24/07/2026 |

### Công việc đã hoàn thành

* Tìm hiểu vòng đời container và vai trò của image, registry, cấu hình, giới hạn tài nguyên và health check.
* Nghiên cứu [Amazon Lightsail Containers](https://000046.awsstudygroup.com/vi/) như một lựa chọn đơn giản cho workload container không yêu cầu điều phối phức tạp.
* Xem xét quá trình chuyển từ monolith sang microservices bằng [Docker và AWS Fargate](https://000067.awsstudygroup.com/vi/), bao gồm tách dịch vụ và thực thi container serverless.
* Tìm hiểu [Amazon EKS cơ bản](https://000126.awsstudygroup.com/vi/) để hiểu triển khai trên Kubernetes, networking, scaling và trách nhiệm quản lý cluster.
* Nghiên cứu quy trình [CI/CD với AWS CodePipeline](https://000152.awsstudygroup.com/vi/) và cách các bước build, deploy tự động hỗ trợ phát hành nhất quán.
* Xem xét [CI/CD trên Amazon EKS với CodePipeline và GitHub](https://000062.awsstudygroup.com/vi/) để hiểu tích hợp source code và phân phối tự động lên Kubernetes.
* Xác định image scanning, quyền tối thiểu, quản lý secret, log, metric và khả năng quan sát traffic là những yêu cầu quan trọng khi vận hành container.

### Kết quả đạt được

Đến cuối tuần, em có thể giải thích vai trò cơ bản của Docker, Amazon ECS, Amazon EKS, AWS Fargate và Amazon Lightsail Containers. Em hiểu mỗi lựa chọn tạo ra sự cân bằng khác nhau giữa quyền kiểm soát và công sức vận hành. Em cũng hiểu rõ hơn cách CI/CD, monitoring, bảo mật image, scaling và networking góp phần tạo nên nền tảng container đáng tin cậy.

### Bài học rút ra

Container giúp ứng dụng linh hoạt hơn giữa các môi trường, nhưng hoạt động điều phối làm phát sinh thêm quyết định về mạng, bảo mật, observability, triển khai và tài nguyên. Nền tảng có nhiều tính năng nhất chưa chắc là lựa chọn phù hợp nhất. Dịch vụ container cần được chọn dựa trên yêu cầu workload, kinh nghiệm của đội ngũ, quy mô dự kiến và mức trách nhiệm vận hành có thể đảm nhận.
