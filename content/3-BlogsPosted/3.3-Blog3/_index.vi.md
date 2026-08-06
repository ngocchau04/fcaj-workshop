---
title: "Blog 3"
date: 2026-08-05
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Đừng hardcode Gemini API key trong ECS Task Definition — hãy dùng Parameter Store

Xin chào mọi người! 👋

Trong lúc nhóm mình nghiên cứu phương án đưa RAG chatbot fork từ Kotaemon lên Amazon ECS Fargate, một cách cấu hình ban đầu rất dễ nghĩ tới là nhập thẳng Gemini API key vào phần `environment` của ECS Task Definition.

Cách này đơn giản và container vẫn có thể chạy. Tuy nhiên, khi xem lại dưới góc độ bảo mật, nhóm mình nhận ra đây là một thói quen cần tránh: **secret không nên xuất hiện trực tiếp trong Task Definition**.

## 😬 Vì sao hardcode API key là một vấn đề?

Nếu API key được đặt trong trường `environment`, giá trị của nó trở thành một phần của Task Definition. Người có quyền xem cấu hình task có thể đọc được secret dù công việc của họ không yêu cầu sử dụng key.

Cách làm này còn tạo ra một số bất tiện:

- Secret dễ bị lộ khi chụp màn hình, xuất JSON hoặc chia sẻ cấu hình để review.
- Khi key thay đổi, nhóm phải chỉnh Task Definition và quản lý thêm revision mới.
- Quyền xem cấu hình và quyền đọc secret không được tách biệt rõ ràng.
- Nhóm có thể bảo vệ tốt Security Group và network nhưng vẫn bỏ quên dữ liệu nhạy cảm ở tầng cấu hình.

Nói vui thì đây giống như khóa cổng rất cẩn thận nhưng lại để chìa khóa ngay trước cửa. 😅

## 🔐 Giải pháp: AWS Systems Manager Parameter Store

Parameter Store cho phép lưu API key dưới dạng `SecureString`. Giá trị của parameter được mã hóa bằng AWS KMS, còn ECS Task Definition chỉ giữ tên hoặc ARN tham chiếu tới parameter.

<figure>
  <img src="/images/blog-3-ecs-parameter-store.jpeg" alt="So sánh hardcode API key trong ECS Task Definition với tham chiếu SecureString từ Parameter Store" style="width: 100%; height: auto;">
  <figcaption>Task Definition chỉ tham chiếu tới SecureString trong Parameter Store thay vì lưu trực tiếp API key. Tên parameter và ARN trong hình chỉ mang tính minh họa.</figcaption>
</figure>

Quy trình gồm bốn bước chính.

### 1. Tạo parameter kiểu SecureString

Có thể đặt tên parameter theo cấu trúc phân cấp để phân biệt ứng dụng và môi trường, chẳng hạn:

```text
/fcaj-rag-chat/prod/gemini-api-key
```

Khi tạo parameter, chọn `SecureString` và không đưa giá trị thật vào source code, tài liệu hoặc ảnh chụp. Nếu không chọn customer-managed KMS key, Parameter Store có thể sử dụng AWS managed key `alias/aws/ssm`.

### 2. Cấp quyền cho Task Execution Role

Với cách truyền parameter qua trường `secrets` của Task Definition, ECS sử dụng **Task Execution Role** để lấy giá trị trước khi khởi động container. Role cần quyền tối thiểu đối với đúng parameter:

```json
{
  "Effect": "Allow",
  "Action": "ssm:GetParameters",
  "Resource": "arn:aws:ssm:REGION:ACCOUNT_ID:parameter/fcaj-rag-chat/prod/gemini-api-key"
}
```

Nếu SecureString sử dụng **customer-managed KMS key**, role còn cần `kms:Decrypt` trên đúng key đó. Theo tài liệu ECS, quyền này không cần bổ sung cho trường hợp sử dụng AWS managed key mặc định.

Đây cũng là điểm dễ nhầm:

- **Task Execution Role** được ECS/Fargate dùng cho các thao tác như lấy secret trước khi container chạy.
- **Task Role** cấp quyền AWS cho mã ứng dụng đang chạy bên trong container.

Nếu ứng dụng tự gọi AWS SDK để đọc Parameter Store trong lúc chạy, quyền đọc parameter phải được cấp cho Task Role thay vì chỉ dựa vào Task Execution Role.

### 3. Tham chiếu parameter trong Task Definition

Thay vì đặt key thật trong `environment`, khai báo biến trong `secrets`:

```json
{
  "name": "GEMINI_API_KEY",
  "valueFrom": "arn:aws:ssm:REGION:ACCOUNT_ID:parameter/fcaj-rag-chat/prod/gemini-api-key"
}
```

Khi task bắt đầu, ECS lấy SecureString và truyền giá trị vào container dưới dạng biến môi trường. Task Definition chỉ hiển thị tham chiếu, không hiển thị plaintext API key.

### 4. Khởi chạy task mới sau khi đổi key

Giá trị secret được đưa vào container tại thời điểm container khởi động. Nếu parameter được cập nhật sau đó, task đang chạy không tự nhận giá trị mới. Nhóm cần khởi chạy task mới hoặc chọn **Force new deployment** cho ECS Service.

## ✅ Lợi ích của cách làm này

- Không còn plaintext API key trong Task Definition.
- Có thể tách quyền xem Task Definition khỏi quyền đọc hoặc giải mã parameter.
- Việc đổi key không yêu cầu sửa trực tiếp giá trị secret trong Task Definition.
- Có thể tổ chức parameter theo ứng dụng và môi trường như `dev`, `staging`, `prod`.
- Giảm nguy cơ lộ key khi chia sẻ JSON hoặc ảnh cấu hình.

## ⚠️ Parameter Store không giải quyết mọi rủi ro

Khi ECS đưa secret vào container dưới dạng biến môi trường, process bên trong container vẫn có thể đọc giá trị đó. Vì vậy, ứng dụng không được ghi toàn bộ environment hoặc API key ra log.

Parameter Store `SecureString` phù hợp với cấu hình mã hóa có quy mô nhỏ và không cần quy trình rotation phức tạp. Nếu cần automatic rotation, quản lý vòng đời secret, cross-Region replication hoặc khả năng audit chuyên biệt hơn, AWS Secrets Manager là lựa chọn nên được xem xét.

Ngoài ra, Parameter Store chỉ mã hóa **giá trị** của SecureString; tên parameter và metadata không được mã hóa. Vì vậy không nên đưa thông tin nhạy cảm vào tên parameter.

## 💡 Bài học nhóm mình rút ra

- “Chạy được” chưa có nghĩa là cấu hình đã an toàn.
- Không nên hardcode secret trong source code, Docker image, file cấu hình được commit hoặc ECS Task Definition.
- Cần phân biệt Task Execution Role và Task Role để cấp quyền đúng nơi.
- IAM policy nên giới hạn đúng parameter và KMS key thay vì dùng quyền rộng như `Resource: "*"`.
- Sau khi cập nhật secret được truyền qua environment variable, phải tạo task mới để container nhận giá trị mới.
- Không nên mô tả một phương án kiến trúc là đã triển khai nếu mới chỉ dừng ở mức nghiên cứu hoặc thiết kế.

Đây là một thay đổi nhỏ trong cách cấu hình nhưng giúp nhóm nhìn rõ hơn vai trò của secret management và nguyên tắc least privilege khi triển khai container trên AWS.

## 📚 Tài liệu tham khảo

- [Pass Systems Manager parameters through Amazon ECS environment variables](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-ssm-paramstore.html)
- [Amazon ECS task execution IAM role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html)
- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [Parameter Store parameter types and SecureString](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-a-parameter.html)
- [Creating a Parameter Store parameter using the AWS CLI](https://docs.aws.amazon.com/systems-manager/latest/userguide/param-create-cli.html)

## Bài viết đã đăng

[Mình từng hardcode API Key ngay trong task definition ECS – đây là cách tụi mình sửa lại bằng AWS Systems Manager Parameter Store](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2235479093883717&ref=share)

**#AWSStudyGroup #FCAJ #AmazonECS #AWSFargate #ParameterStore #IAM #Security #GeminiAPI**
