---
title: "Blog 2"
date: 2026-08-03
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# “Dính” lỗi HTTP 429 khi gọi Gemini API trên AWS — và cách nhóm mình khắc phục

Xin chào mọi người! 👋

Trong lúc thực hiện capstone project — một chatbot RAG chạy trên Amazon EC2 và gọi Gemini API — nhóm mình gặp phải lỗi phổ biến khi tích hợp API của bên thứ ba: **HTTP 429 – Too Many Requests**.

Trên máy local, mọi thứ hoạt động ổn định và không có dấu hiệu bất thường. Tuy nhiên, khi ứng dụng được triển khai lên EC2 để nhiều người dùng thử cùng lúc, lượng request tăng nhanh khiến Gemini API trả về lỗi 429.

## 🤔 Tại sao local chạy tốt nhưng lên EC2 lại gặp lỗi?

Sau khi phân tích, nhóm mình nhận ra vấn đề không nằm ở EC2 mà xuất phát từ tải tăng đột biến:

- **Ở local:** Chỉ có một người thử nghiệm, mỗi phút phát sinh rất ít request nên khó chạm rate limit.
- **Trên EC2:** Nhiều người sử dụng cùng lúc và nhiều worker chạy song song, khiến request được gửi dồn dập trong thời gian ngắn và nhanh chóng vượt ngưỡng cho phép.

Nói vui là khi chỉ một người sử dụng thì API vẫn đáp ứng tốt, nhưng khi cả nhóm dùng đồng thời thì API lập tức “từ chối khéo” bằng lỗi 429. 😄

<figure>
  <img src="/images/blog-2-http-429-architecture.png" alt="Kiến trúc xử lý HTTP 429 với exponential backoff và Amazon Bedrock fallback" style="width: 100%; height: auto;">
  <figcaption>Luồng retry khi Gemini API trả về HTTP 429 và chuyển sang Amazon Bedrock khi vượt quá số lần thử.</figcaption>
</figure>

## ❗ Hệ lụy nếu không xử lý lỗi 429

Ban đầu nhóm mình nghĩ 429 chỉ là lỗi tạm thời và retry vài lần là đủ. Tuy nhiên, nếu không có cơ chế xử lý phù hợp, lỗi có thể dẫn đến nhiều vấn đề:

- Tác vụ bị gián đoạn giữa chừng. Ví dụ: hệ thống đang đọc file, gọi API rồi ghi vào database; nếu lỗi xảy ra ở bước gọi API, dữ liệu có thể bị thiếu hoặc sai lệch.
- Nếu exception không được bắt và xử lý, toàn bộ luồng của worker đang chạy trên EC2 có thể thất bại.
- Người dùng cuối chỉ nhận được một lỗi 500 chung chung và không biết nguyên nhân thực sự.

## 🛠️ Cách nhóm mình xử lý

Thay vì chỉ vá lỗi tại một vị trí, nhóm mình thiết kế lại luồng gọi API theo hướng có khả năng chịu lỗi tốt hơn.

### 1. Retry với Exponential Backoff và Jitter

Nếu gọi lại ngay lập tức, tình trạng nghẽn có thể trở nên nghiêm trọng hơn. Vì vậy, hệ thống tăng dần thời gian chờ sau mỗi lần thất bại:

- Lần thất bại thứ nhất: chờ 2 giây rồi thử lại.
- Lần thất bại thứ hai: chờ 4 giây.
- Lần thất bại thứ ba: chờ 8 giây.

Nhóm mình cũng bổ sung **jitter**, tức một khoảng trễ ngẫu nhiên nhỏ, chẳng hạn ±0,5 giây. Cách này tránh việc tất cả worker cùng retry tại đúng một thời điểm và tiếp tục gây nghẽn.

### 2. Batching và Chunking

Để hạn chế số request và tránh chạm rate limit quá nhanh, nhóm mình:

- Gom nhiều mục nhỏ vào cùng một request nếu API hỗ trợ.
- Chia dữ liệu lớn thành các phần có kích thước phù hợp thay vì gửi một payload quá lớn.
- Loại bỏ những trường dữ liệu không cần thiết khỏi payload.

### 3. Chuẩn bị phương án dự phòng với Amazon Bedrock

Nếu Gemini API liên tục thất bại do sự cố tạm thời hoặc hết quota, hệ thống sẽ chuyển sang **Amazon Bedrock**, một dịch vụ AI được AWS quản lý.

Chuyển sang Bedrock không có nghĩa là không còn giới hạn. Bedrock vẫn có quota riêng theo tài khoản, Region và mức sử dụng token. Tuy nhiên, phương án này giúp hệ thống không phụ thuộc hoàn toàn vào một nhà cung cấp duy nhất.

### 4. Theo dõi bằng Amazon CloudWatch

Nhóm mình gửi log lỗi như HTTP 429 và timeout từ EC2 về **Amazon CloudWatch Logs**, sau đó tạo metric filter để đếm số lần lỗi xuất hiện.

Khi số lỗi vượt ngưỡng trong một khoảng thời gian nhất định, **CloudWatch Alarm** gửi thông báo qua **Amazon SNS** đến email của nhóm. Nhờ đó, nhóm không cần theo dõi log thủ công liên tục.

## 💡 Những bài học nhóm mình rút ra

- Không nên cho rằng ứng dụng chạy tốt trên local cũng sẽ chạy tốt trong môi trường production. Khi tải và số người dùng tăng, các vấn đề chưa từng xuất hiện ở local có thể nhanh chóng bộc lộ.
- Retry không phải giải pháp cho mọi lỗi; chỉ nên áp dụng với lỗi tạm thời. Retry liên tục khi lỗi kéo dài sẽ gây lãng phí tài nguyên và làm hệ thống chậm hơn.
- Các thao tác có thể retry nên được thiết kế **idempotent**, nghĩa là gọi lại nhiều lần vẫn tạo ra kết quả đúng và không làm sai lệch dữ liệu.
- Luôn chuẩn bị phương án dự phòng cho các dịch vụ bên ngoài mà hệ thống không trực tiếp kiểm soát.

Đây là lần đầu nhóm mình thiết kế lại một luồng xử lý theo hướng resilient thay vì chỉ tập trung làm cho chức năng chạy được. Quá trình này giúp nhóm hiểu rõ hơn về rate limit, retry và cách xây dựng hệ thống có khả năng chịu lỗi.

## 📚 Tài liệu tham khảo

- [Exponential Backoff and Jitter – AWS Architecture Blog](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [REL05-BP03 Control and limit retry calls – AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_mitigate_interaction_failure_limit_retries.html)
- [Retry behavior – AWS SDKs and Tools Reference Guide](https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html)
- [Identity-based policy examples for Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/security_iam_id-based-policy-examples.html)
- [InvokeModel API Reference – Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html)
- [Alarming on logs – Amazon CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Alarm-On-Logs.html)
- [Creating a metric filter for a log group – Amazon CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CreateMetricFilterProcedure.html)

## Bài viết đã đăng

[Xem bài viết Blog 2 trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/?multi_permalinks=2230866751011618&notif_id=1785599445454996&notif_t=feedback_reaction_generic&ref=notif)

**#AWSStudyGroup #FCAJ #EC2 #GeminiAPI #AmazonBedrock #CloudWatch #Resilience**
