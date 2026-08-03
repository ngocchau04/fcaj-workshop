---
title: "Worklog Tuần 2"
date: 2026-06-29
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

## Di chuyển lên AWS – Chiến lược chuyển đổi cloud liền mạch

### Tổng quan

Trong tuần thực tập thứ hai, em tìm hiểu cách chuyển workload từ trung tâm dữ liệu truyền thống lên AWS. Nội dung tập trung vào các giai đoạn từ đánh giá, lập kế hoạch đến thực hiện, xác minh và tối ưu sau migration. Em cũng xem xét lý do mỗi loại workload cần cách tiếp cận khác nhau, đồng thời chú ý đến thời gian gián đoạn, kết nối mạng, rủi ro và phương án rollback.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành |
| --- | --- | --- | --- |
| 2 | - Tìm hiểu mục đích và các giai đoạn phổ biến của cloud migration.<br>- Xác định yêu cầu, dependency, rủi ro và kết quả mong đợi của workload trước khi migration. | 29/06/2026 | 29/06/2026 |
| 3 | - So sánh các phương án migration server và ứng dụng.<br>- Tìm hiểu cách AWS VM Import/Export hỗ trợ đưa image của máy ảo lên AWS. | 30/06/2026 | 30/06/2026 |
| 4 | - Tìm hiểu migration cơ sở dữ liệu bằng AWS Database Migration Service (AWS DMS).<br>- Tìm hiểu vai trò của AWS Schema Conversion Tool (AWS SCT) khi source và target database sử dụng schema khác nhau. | 01/07/2026 | 01/07/2026 |
| 5 | - Xem xét yêu cầu kết nối mạng trong quá trình migration.<br>- Tìm hiểu đồng bộ dữ liệu, lập kế hoạch cutover và giảm thời gian gián đoạn dịch vụ. | 02/07/2026 | 02/07/2026 |
| 6 | - Tìm hiểu cách xác minh và tối ưu sau migration.<br>- Xem xét biện pháp giảm thiểu rủi ro, kế hoạch rollback và các bước kiểm tra trước khi hoàn tất. | 03/07/2026 | 03/07/2026 |

### Công việc đã hoàn thành

* Tìm hiểu cách đánh giá workload để xác định phạm vi, dịch vụ, lịch trình và rủi ro migration.
* So sánh cách migration server, ứng dụng và cơ sở dữ liệu thay vì áp dụng một phương án cho mọi workload.
* Nghiên cứu [workshop AWS VM Import/Export](https://000014.awsstudygroup.com/) để hiểu quy trình nhập image của máy chủ ảo vào AWS.
* Nghiên cứu [workshop AWS DMS và AWS SCT](https://000043.awsstudygroup.com/) để hiểu migration dữ liệu và chuyển đổi schema.
* Xem xét tầm quan trọng của kết nối mạng và tính nhất quán dữ liệu trong các giai đoạn migration.
* Tìm hiểu việc xác minh, tối ưu, rollback và chuẩn bị vận hành sau migration.

### Kết quả đạt được

Đến cuối tuần, em hiểu cloud migration là một quy trình có kiểm soát, không chỉ là thao tác chuyển dữ liệu. Em có thể giải thích vai trò tổng quát của AWS VM Import/Export, AWS DMS và AWS SCT, cũng như lý do kế hoạch migration phải tính đến dependency, downtime, kết nối, xác minh và rollback. Em cũng hiểu rõ hơn rằng phương án migration cần dựa trên đặc điểm workload và các giới hạn thực tế.

### Bài học rút ra

Bài học chính là một migration thành công cần bắt đầu bằng đánh giá cẩn thận và kế hoạch cutover thực tế. Chuyển workload lên AWS không đồng nghĩa hệ thống đã trở thành cloud-native hoặc được tối ưu. Mỗi migration cần công cụ phù hợp, tiêu chí xác minh rõ ràng và phương án khôi phục nếu kết quả không đạt kỳ vọng.
