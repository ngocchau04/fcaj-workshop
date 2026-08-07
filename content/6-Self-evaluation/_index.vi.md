---
title: "Tự đánh giá"
date: 2026-08-05
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong quá trình tham gia chương trình **First Cloud AI Journey – AWS Workforce Bootcamp**, em đã có cơ hội củng cố kiến thức điện toán đám mây, tìm hiểu quy trình xây dựng một ứng dụng RAG và áp dụng kiến thức vào dự án **“Triển khai hệ thống RAG Chat Kotaemon trên AWS”**.

Thông qua các worklog, bài blog, sự kiện chuyên môn và quá trình thực hiện dự án nhóm, em từng bước hình thành cách làm việc có kế hoạch hơn. Em không chỉ tập trung vào việc triển khai ứng dụng mà còn chú ý đến tính bền vững của dữ liệu, phân quyền, sao lưu, giám sát, kiểm soát chi phí và cách trình bày bằng chứng kỹ thuật rõ ràng.

## Kiến thức và kỹ năng đạt được

### Kiến thức chuyên môn

- Hiểu nguyên lý của standard Hybrid RAG, bao gồm quá trình chia tài liệu thành các đoạn nhỏ, tạo embedding, truy xuất kết hợp và sinh câu trả lời có citation.
- Phân biệt được vai trò của Kotaemon application/framework với Gemini chat model và Gemini embedding model.
- Hiểu cách các dịch vụ EC2, EBS, S3, IAM, CloudWatch, Security Group và AWS Budgets phối hợp trong một kiến trúc demo trên AWS.
- Nhận thức rõ sự khác nhau giữa một demo-ready MVP và hệ thống production-ready.

### Kỹ năng thực hành

- Sử dụng Git, Docker, PowerShell và Ubuntu Bash trong quá trình chuẩn bị và triển khai ứng dụng.
- Build Docker image, chạy container và ánh xạ cổng truy cập cho Kotaemon.
- Sử dụng bind mount trên root EBS volume để tách dữ liệu khỏi vòng đời container.
- Thiết lập quy trình sao lưu dữ liệu lên S3 thông qua IAM Role thay vì lưu Access Key dài hạn trên EC2.
- Theo dõi các chỉ số EC2 bằng CloudWatch và sử dụng AWS Budgets để hỗ trợ kiểm soát chi phí.
- Viết tài liệu Hugo song ngữ, trình bày quy trình theo từng bước và kiểm tra kết quả bằng Hugo build.

### Kỹ năng làm việc

- Chủ động tìm hiểu tài liệu khi gặp vấn đề mới và đối chiếu nhiều nguồn trước khi đưa ra kết luận.
- Phối hợp với các thành viên trong nhóm, trao đổi tiến độ và thống nhất nội dung chung của dự án.
- Cải thiện khả năng viết báo cáo, trình bày kiến trúc và giải thích các quyết định kỹ thuật.
- Cẩn thận hơn khi xử lý API key, thông tin AWS và ảnh minh chứng trước khi chia sẻ.

## Bảng tự đánh giá

| STT | Tiêu chí | Nhận xét | Tốt | Khá | Trung bình |
|---:|---|---|:---:|:---:|:---:|
| 1 | Kiến thức AWS và RAG | Đã hiểu và áp dụng được các thành phần chính; cần tiếp tục học về kiến trúc có tính sẵn sàng cao và bảo mật chuyên sâu. | ☐ | ✅ | ☐ |
| 2 | Khả năng học hỏi | Có thể tự đọc tài liệu, thử nghiệm và điều chỉnh khi gặp công nghệ mới. | ✅ | ☐ | ☐ |
| 3 | Tinh thần trách nhiệm | Hoàn thành các phần việc được giao và chú ý tính chính xác của nội dung báo cáo. | ✅ | ☐ | ☐ |
| 4 | Tính chủ động | Chủ động tìm nguyên nhân và đề xuất hướng xử lý; đôi lúc vẫn cần thêm thời gian để lựa chọn giải pháp tối ưu. | ✅ | ☐ | ☐ |
| 5 | Làm việc nhóm | Phối hợp, chia sẻ thông tin và hỗ trợ hoàn thiện nội dung chung của nhóm. | ✅ | ☐ | ☐ |
| 6 | Giao tiếp và trình bày | Đã tiến bộ trong việc diễn giải nội dung kỹ thuật; cần trình bày ngắn gọn và tự tin hơn khi thuyết trình. | ✅ | ☐ | ☐ |
| 7 | Giải quyết vấn đề | Biết kiểm tra theo từng lớp và dựa trên bằng chứng; cần rèn luyện thêm với các sự cố phức tạp. | ✅ | ☐ | ☐ |
| 8 | Quản lý thời gian | Có theo dõi tiến độ bằng worklog; cần phân bổ thời gian kiểm thử và hoàn thiện bằng chứng sớm hơn. | ✅ | ☐ | ☐ |
| 9 | Mức độ hoàn thành tổng thể | Đã hoàn thành một demo-ready MVP và tài liệu workshop, nhưng vẫn còn các hạng mục cần tiếp tục xác nhận. | ✅ | ☐ | ☐ |

## Điểm cần cải thiện

- Nâng cao kiến thức về HTTPS, quản lý secret, centralized logging, tự động hóa backup và kiến trúc có khả năng mở rộng.
- Xây dựng phương pháp đánh giá RAG định lượng thay vì chỉ kiểm tra bằng một số câu hỏi thủ công.
- Hoàn thiện kiểm thử persistence và restore với bằng chứng trước/sau rõ ràng.
- Cải thiện khả năng ước lượng thời gian để dành đủ thời gian cho kiểm thử, rà soát và chuẩn bị phần trình bày.
- Rèn luyện cách giao tiếp ngắn gọn, chủ động đặt câu hỏi và phản hồi sớm khi gặp trở ngại.

## Kết luận tự đánh giá

Em đánh giá bản thân đã có sự tiến bộ rõ rệt về kiến thức AWS, kỹ năng triển khai và tư duy vận hành hệ thống. Kết quả quan trọng nhất không chỉ là hoàn thành một ứng dụng có thể trình diễn mà còn là hiểu được các giới hạn của kiến trúc hiện tại và biết cách đề xuất lộ trình cải tiến phù hợp. Trong thời gian tới, em sẽ tiếp tục bổ sung kiến thức bảo mật, tự động hóa, giám sát và đánh giá chất lượng RAG để có thể xây dựng những hệ thống hoàn chỉnh hơn.
