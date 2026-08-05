---
title: "Backup and restore"
date: 2026-08-05
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## Create a private S3 bucket

**Objective:** keep a copy independent of EC2/EBS; S3 is not Kotaemon's live storage.

In the **S3 Console**, create `BUCKET_NAME` in `ap-southeast-1`. The bucket name must be globally unique. Keep **Block all public access** enabled and choose **SSE-S3** default encryption. Create these prefixes:

```text
ktem_app_data/
evidence/
sample-docs/
backup/
```

Expected result: a private, encrypted Singapore bucket with Block Public Access enabled. Do not use a public bucket policy or ACL.

## Create an EC2 IAM Role

**Objective:** let EC2 access only the target bucket with temporary credentials and no Access Key stored on the server.

In the **IAM Console**, create a role with **AWS service → EC2** as its trusted entity. Attach the following customer-managed policy after replacing `BUCKET_NAME` in all three locations:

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

Attach the role through EC2 Actions → Security → Modify IAM role. **EC2 Ubuntu:**

```bash
aws sts get-caller-identity
```

Expected result: the CLI receives credentials from the instance profile. The output contains an account ID and ARN; redact both before capture or sharing.

## Back up data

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

`sync` copies new or changed files. Do not add `--delete` to the default procedure because destination objects may be removed when absent from the source. The expected result is an object list and total size matching the retained data.

## Test restore

**Objective:** restore into a new directory without overwriting live data.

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

Mark restore successful only after comparing file counts/sizes and running Kotaemon against the restored directory in an isolated test to verify the PDF, index, and citation. Do not change the primary container mount without a backup.

{{% notice warning %}}
**Evidence TODO:** the report includes `aws s3 sync` evidence but no complete restore record. Add sync output, before/after comparison, and a UI check against restored data; do not claim success before all three are available.
{{% /notice %}}
