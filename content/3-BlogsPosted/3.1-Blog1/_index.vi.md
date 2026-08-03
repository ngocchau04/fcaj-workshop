---
title: "Blog 1"
date: 2026-08-03
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# EC2 tưởng đơn giản mà không đơn giản — vài điều mình học được khi làm lab AWS

Xin chào mọi người! 👋

Trong quá trình làm các bài lab thực hành trên AWS, EC2 chắc chắn là dịch vụ mà bất kỳ ai học Cloud cũng phải tiếp xúc từ sớm. Nghe thì đơn giản — chỉ là “thuê một máy ảo” — nhưng càng làm nhiều lab, mình càng nhận ra có một số điểm rất dễ hiểu lầm nếu không để ý kỹ. Dưới đây là những kinh nghiệm mình đã rút ra.

## 1. Stop khác với Terminate

Ban đầu mình nghĩ rằng chỉ cần tắt máy trong hệ điều hành là xong. Tuy nhiên, instance vẫn tồn tại ở trạng thái **Stopped** và EBS volume đính kèm vẫn có thể phát sinh chi phí lưu trữ, dù không còn tính phí compute.

Chỉ khi chọn **Terminate**, instance mới bị xóa hoàn toàn. EBS volume mặc định cũng sẽ bị xóa theo, trừ khi người dùng đã cấu hình giữ lại volume.

Đây là điểm người mới rất dễ nhầm: **Stop** tạo cảm giác tài nguyên đã được tắt hoàn toàn, nhưng chi phí lưu trữ vẫn có thể phát sinh nếu các volume không còn cần thiết chưa được dọn dẹp.

## 2. Free Tier tính theo tổng số giờ, không phải theo từng instance

Trong mô hình Free Tier theo giờ EC2, hạn mức 750 giờ mỗi tháng được cộng dồn cho tất cả instance đủ điều kiện, không phải mỗi instance đều được cấp riêng 750 giờ.

Nếu chạy nhiều instance song song để thử nghiệm hoặc quên tắt tài nguyên sau khi hoàn thành lab, số giờ miễn phí sẽ được sử dụng nhanh hơn nhiều so với dự tính ban đầu. Vì vậy, người học nên thường xuyên kiểm tra các instance đang chạy và theo dõi trang Billing.

## 3. Tự động hóa việc tắt instance thay vì phụ thuộc vào trí nhớ

Một giải pháp mình thấy hữu ích là kết hợp **Amazon EventBridge** và **AWS Lambda** để tự động dừng EC2 instance vào một khung giờ cố định mỗi ngày, chẳng hạn 23:00, thay vì phải nhớ tắt thủ công sau mỗi buổi lab.

EventBridge kích hoạt theo lịch, Lambda nhận sự kiện và gọi API `StopInstances` để dừng các instance thử nghiệm đã được xác định trước. Với người mới học hoặc thường xuyên quên dọn tài nguyên, cách này giúp giảm nguy cơ phát sinh chi phí ngoài ý muốn.

<figure>
  <img src="/images/blog-1-ec2-automation.png" alt="Kiến trúc tự động dừng EC2 bằng Amazon EventBridge và AWS Lambda" style="width: 100%; height: auto;">
  <figcaption>Amazon EventBridge kích hoạt AWS Lambda theo lịch để gọi API StopInstances.</figcaption>
</figure>

## Vài điều nên làm sau mỗi buổi lab

- ✅ Kiểm tra EC2 Dashboard xem còn instance nào ở trạng thái **Running** hay không.
- ✅ Đặt tên rõ ràng cho instance, có thể kèm ngày tạo, để dễ nhận biết tài nguyên cần giữ hoặc xóa.
- ✅ Cân nhắc tự động hóa việc dừng instance bằng Lambda và EventBridge đối với tài nguyên chỉ dùng để thử nghiệm ngắn hạn.
- ✅ Bật Billing Alerts để nhận cảnh báo sớm nếu chi phí vượt ngưỡng mong muốn.

EC2 là một dịch vụ nền tảng quan trọng để tìm hiểu AWS. Tuy nhiên, chính vì cách sử dụng ban đầu khá quen thuộc nên người mới dễ bỏ qua những chi tiết nhỏ về trạng thái tài nguyên và chi phí. Hy vọng những kinh nghiệm trên sẽ hữu ích cho các bạn đang học Cloud và thực hành với EC2.

## Bài viết đã đăng

[Xem bài viết Blog 1 trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2226675271430766/?rdid=jKpkmemdPn01Oswv#)

**#AWSStudyGroup #FCAJ #EC2 #CostOptimization**
