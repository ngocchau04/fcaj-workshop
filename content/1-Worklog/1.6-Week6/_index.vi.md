---
title: "Worklog Tuần 6"
date: 2026-07-27
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

## Dữ liệu và phân tích – Xây dựng nền tảng dữ liệu hiện đại

### Tổng quan

Trong tuần thực tập thứ sáu, em tìm hiểu cách một nền tảng dữ liệu hiện đại hỗ trợ toàn bộ vòng đời dữ liệu trên AWS. Nội dung bao gồm ingestion, lưu trữ, xử lý, phân tích, governance và trực quan hóa. Em tập trung vào mối liên hệ giữa data lake trên Amazon S3, pipeline ETL/ELT, xử lý batch và streaming, các dịch vụ analytics cùng Amazon QuickSight. Mục tiêu là hiểu những quyết định kiến trúc chính, không khẳng định đã triển khai một nền tảng quy mô doanh nghiệp.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| 2 | - Tìm hiểu các giai đoạn của hành trình dữ liệu: ingestion, lưu trữ, xử lý, phân tích và trực quan hóa.<br>- Phân biệt nguồn dữ liệu vận hành với workload phân tích. | 27/07/2026 | 27/07/2026 |
| 3 | - Tìm hiểu kiến trúc data lake trên Amazon S3.<br>- Xem xét tổ chức dữ liệu, partition, định dạng, catalog, kiểm soát truy cập và governance. | 28/07/2026 | 28/07/2026 |
| 4 | - Nghiên cứu pattern pipeline ETL và ELT cho xử lý batch.<br>- So sánh workflow batch với xử lý streaming và event-driven. | 29/07/2026 | 29/07/2026 |
| 5 | - Tìm hiểu các dịch vụ AWS dùng cho truy vấn, catalog, chuyển đổi, streaming và data warehouse.<br>- Cân nhắc khả năng mở rộng, chất lượng dữ liệu, bảo mật và chi phí. | 30/07/2026 | 30/07/2026 |
| 6 | - Tìm hiểu vai trò của business intelligence và self-service analytics.<br>- Nghiên cứu dataset, analysis, dashboard và trực quan hóa bằng Amazon QuickSight. | 31/07/2026 | 31/07/2026 |

### Công việc đã hoàn thành

* Nghiên cứu workshop [Xây dựng Data Lake trên AWS](https://000035.awsstudygroup.com/) để hiểu vai trò của Amazon S3 như lớp lưu trữ nền tảng.
* Tìm hiểu [Xây dựng Data Lake với dữ liệu của bạn](https://000070.awsstudygroup.com/) để xem cách dữ liệu nguồn được tổ chức, catalog, chuyển đổi và chuẩn bị cho phân tích.
* Khảo sát [các dịch vụ Data Analytics trên AWS](https://000072.awsstudygroup.com/) và so sánh vai trò của dịch vụ ingestion, ETL, truy vấn, streaming, data warehouse và governance.
* Nghiên cứu [Amazon QuickSight cơ bản](https://000073.awsstudygroup.com/) để hiểu cách dataset và analysis được chuyển thành dashboard cho người dùng.
* So sánh yêu cầu xử lý batch và thời gian thực theo độ trễ, throughput, độ phức tạp vận hành và chi phí.
* Xem xét kiểm soát truy cập, mã hóa, catalog, lineage, kiểm tra chất lượng và retention như những yêu cầu quan trọng của data governance.

### Kết quả đạt được

Đến cuối tuần, em có thể mô tả các lớp chính của một nền tảng dữ liệu AWS và luồng dữ liệu giữa chúng. Em hiểu data lake cần nhiều hơn object storage, ETL/ELT giúp chuẩn bị dữ liệu cho phân tích, và trường hợp phù hợp với xử lý batch hoặc streaming. Em cũng nhận biết vai trò của công cụ business intelligence trong việc đưa kết quả phân tích đến người dùng.

### Bài học rút ra

Một nền tảng dữ liệu hữu ích phụ thuộc vào dữ liệu đáng tin cậy và được quản trị tốt, không chỉ vào số lượng dịch vụ. Cách bố trí lưu trữ, metadata, chính sách truy cập, chất lượng dữ liệu và pattern truy vấn cần được cân nhắc sớm. Sau đó, kiến trúc nên chọn công cụ xử lý và trực quan hóa đơn giản nhất nhưng vẫn đáp ứng độ trễ, quy mô, bảo mật và chi phí.
