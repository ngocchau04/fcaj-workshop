---
title: "Sao lưu và khôi phục"
date: 2026-08-05
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## Tạo bucket S3 riêng tư

**Mục tiêu:** tạo bản sao độc lập với EC2/EBS; S3 không phải live storage của Kotaemon.

Trong **S3 Console**, tạo `BUCKET_NAME` tại `ap-southeast-1`. Tên bucket phải duy nhất toàn cầu. Giữ **Block all public access** bật và chọn mã hóa mặc định **SSE-S3**. Tạo các prefix:

```text
ktem_app_data/
evidence/
sample-docs/
backup/
```

Kết quả mong đợi: bucket ở Singapore, private, bật Block Public Access và encryption. Không dùng bucket policy hoặc ACL công khai.

## Tạo IAM Role cho EC2

**Mục tiêu:** cho EC2 truy cập đúng bucket bằng credential tạm thời, không lưu Access Key trên máy.

Trong **IAM Console**, tạo role với trusted entity là **AWS service → EC2**. Gắn customer-managed policy sau khi thay `BUCKET_NAME` ở cả ba vị trí:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListBackupPrefixes",
      "Effect": "Allow",
      "Action": ["s3:GetBucketLocation", "s3:ListBucket"],
      "Resource": "arn:aws:s3:::BUCKET_NAME",
      "Condition": {
        "StringLike": {
          "s3:prefix": [
            "ktem_app_data/*",
            "evidence/*",
            "sample-docs/*",
            "backup/*"
          ]
        }
      }
    },
    {
      "Sid": "ReadWriteBackupObjects",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": [
        "arn:aws:s3:::BUCKET_NAME/ktem_app_data/*",
        "arn:aws:s3:::BUCKET_NAME/evidence/*",
        "arn:aws:s3:::BUCKET_NAME/sample-docs/*",
        "arn:aws:s3:::BUCKET_NAME/backup/*"
      ]
    }
  ]
}
```

Gắn role vào EC2 bằng Actions → Security → Modify IAM role. **EC2 Ubuntu:**

```bash
aws sts get-caller-identity
```

Kết quả mong đợi: CLI nhận credential từ instance profile. Output có account ID/ARN; phải che trước khi chụp hoặc chia sẻ.

## Sao lưu dữ liệu

**EC2 Ubuntu:**

```bash
BUCKET_NAME="BUCKET_NAME"
aws s3 sync \
  /opt/fcaj/ktem_app_data/ \
  "s3://${BUCKET_NAME}/ktem_app_data/" \
  --region ap-southeast-1

aws s3 ls \
  "s3://${BUCKET_NAME}/ktem_app_data/" \
  --recursive \
  --summarize \
  --region ap-southeast-1
```

`sync` sao chép tệp mới hoặc thay đổi. Không thêm `--delete` vào quy trình mặc định vì tệp ở S3 có thể bị xóa khi không còn ở nguồn. Kết quả mong đợi là danh sách object và tổng dung lượng phù hợp với dữ liệu cần giữ.

## Kiểm thử khôi phục

**Mục tiêu:** khôi phục vào thư mục mới mà không ghi đè live data.

```bash
sudo install -d -m 0750 -o "$USER" -g "$USER" /opt/fcaj/restore_test
aws s3 sync \
  "s3://${BUCKET_NAME}/ktem_app_data/" \
  /opt/fcaj/restore_test/ \
  --region ap-southeast-1

du -sh /opt/fcaj/ktem_app_data /opt/fcaj/restore_test
find /opt/fcaj/ktem_app_data -type f | wc -l
find /opt/fcaj/restore_test -type f | wc -l
```

Chỉ đánh dấu restore thành công sau khi đối chiếu số tệp/dung lượng và chạy Kotaemon với thư mục khôi phục trong một lần kiểm thử cô lập để xác nhận PDF, index và citation. Không thay mount của container chính khi chưa sao lưu.

{{% notice warning %}}
**TODO bằng chứng:** báo cáo có bằng chứng `aws s3 sync` nhưng chưa có biên bản restore hoàn chỉnh. Cần bổ sung output sync, đối chiếu trước/sau và giao diện đọc được dữ liệu khôi phục; không tuyên bố restore đã thành công trước khi có đủ ba bằng chứng.
{{% /notice %}}
