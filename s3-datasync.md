
# AWS DataSync: Syncing S3 Buckets Across AWS Accounts

> This guide provides a step-by-step process to configure AWS DataSync for duplicating and syncing an S3 bucket across two different AWS accounts.

> Based on [this article](https://medium.com/@nayanarora55/cross-account-s3-migration-aws-datasync-does-it-so-you-dont-have-to-9b85a23d1464)

---

## Account Definitions

- **Source Account**: The AWS account that contains the original S3 bucket you want to duplicate.
- **Destination Account**: The AWS account where the S3 bucket will be duplicated.

---

## Prerequisites

You must have the AWS CLI configured on your local machine or server.

To verify your configuration, run:

```bash
aws sts get-caller-identity
```

If configured correctly, you'll see your Account ID, User ID, and ARN. If not, [install and configure the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) first.

---

## Step 1: Configure an IAM Role in the Source Account

Create an IAM role in the **Source Account** that AWS DataSync can assume to access both the source and destination buckets:

1. Navigate to the **IAM console** in the Source Account.
2. Go to **Roles** and click **Create role**.
3. For the **Trusted entity type**, select **AWS service**.
4. For the **Use case**, choose **DataSync** and click **Next**.
5. Click **Next** again to skip adding permissions policies for now.
6. Give the role a name (e.g., `data-sync-role`) and click **Create role**.
7. Open the newly created `data-sync-role`.
8. Under the **Permissions** tab, click **Add permissions** and select **Create inline policy**.
9. Select the **JSON** tab and paste the following policy (replace `sourceBucket` and `destinationBucket` with your actual bucket ARNs):

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": [
                "s3:GetBucketLocation",
                "s3:ListBucket",
                "s3:ListBucketMultipartUploads"
            ],
            "Effect": "Allow",
            "Resource": "arn:aws:s3:::sourceBucket"
        },
        {
            "Action": [
                "s3:AbortMultipartUpload",
                "s3:DeleteObject",
                "s3:GetObject",
                "s3:ListBucket",
                "s3:ListMultipartUploadParts",
                "s3:PutObject",
                "s3:GetObjectTagging",
                "s3:PutObjectTagging"
            ],
            "Effect": "Allow",
            "Resource": "arn:aws:s3:::sourceBucket/*"
        },
        {
            "Action": [
                "s3:GetBucketLocation",
                "s3:ListBucket",
                "s3:ListBucketMultipartUploads"
            ],
            "Effect": "Allow",
            "Resource": "arn:aws:s3:::destinationBucket"
        },
        {
            "Action": [
                "s3:AbortMultipartUpload",
                "s3:DeleteObject",
                "s3:GetObject",
                "s3:ListBucket",
                "s3:ListMultipartUploadParts",
                "s3:PutObject",
                "s3:GetObjectTagging",
                "s3:PutObjectTagging"
            ],
            "Effect": "Allow",
            "Resource": "arn:aws:s3:::destinationBucket/*"
        }
    ]
}
```

Name the policy and save it.

10. Go to the **Trust relationships** tab for the `data-sync-role` and ensure the policy looks like this:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "datasync.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```

---

## Step 2: Update S3 Bucket Policies and Permissions

Configure permissions on both the source and destination S3 buckets to allow communication and access for the `data-sync-role`.

### On the Source Account's S3 Bucket

1. Navigate to the S3 console and select your source bucket.
2. Go to the **Permissions** tab.
3. In the **Bucket policy** section, click **Edit** and add the following policy (replace `your_account_id` and bucket ARNs):

```json
{
  "Version": "2008-10-17",
  "Statement": [
    {
      "Sid": "DataSyncCreateS3LocationAndTaskAccess",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::your_account_id:role/data-sync-role"
      },
      "Action": [
        "s3:GetBucketLocation",
        "s3:ListBucket",
        "s3:ListBucketMultipartUploads",
        "s3:AbortMultipartUpload",
        "s3:DeleteObject",
        "s3:GetObject",
        "s3:ListMultipartUploadParts",
        "s3:PutObject",
        "s3:GetObjectTagging",
        "s3:PutObjectTagging"
      ],
      "Resource": [
        "arn:aws:s3:::sourceBucket",
        "arn:aws:s3:::sourceBucket/*"
      ]
    }
  ]
}
```

4. In the **Object Ownership** section, select **Bucket owner preferred**.
5. In the **Access control list (ACL)** section, grant **Read and Write** permissions to the Destination Account by adding its Canonical ID.

> **Note:** You can find an account's Canonical ID in the S3 console by clicking your account name in the top right and selecting **Security credentials**, then navigating to the **Account identifiers** section.

### On the Destination Account's S3 Bucket

1. Navigate to the S3 console in the Destination Account and select your destination bucket.
2. Go to the **Permissions** tab.
3. In the **Bucket policy** section, add the following policy (replace `source-account-id`, user ARN, and bucket ARNs):

```json
{
    "Version": "2008-10-17",
    "Statement": [
        {
            "Sid": "DataSyncCreateS3LocationAndTaskAccess",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::source-account-id:role/data-sync-role"
            },
            "Action": [
                "s3:GetBucketLocation",
                "s3:ListBucket",
                "s3:ListBucketMultipartUploads",
                "s3:AbortMultipartUpload",
                "s3:DeleteObject",
                "s3:GetObject",
                "s3:ListMultipartUploadParts",
                "s3:PutObject",
                "s3:GetObjectTagging",
                "s3:PutObjectTagging"
            ],
            "Resource": [
                "arn:aws:s3:::destinationBucket",
                "arn:aws:s3:::destinationBucket/*"
            ]
        },
        {
            "Sid": "DataSyncCreateS3Location",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::source-account-id:role/data-sync-role"
            },
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::destinationBucket"
        },
        {
            "Sid": "UserDataSyncCreateS3Location",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::source-account-id:user/awsUser"
            },
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::destinationBucket"
        }
    ]
}
```

4. In the **Object Ownership** section, select **Bucket owner preferred**.
5. In the **Access control list (ACL)** section, grant **Read and Write** permissions to the Source Account by adding its Canonical ID.

---

## Step 3: Create and Run the DataSync Task

All configurations are now done from the **Source Account**.

### 1. Create the DataSync Location (Critical Step)

Before using the console, create the DataSync location for the destination bucket using the AWS CLI. Run this command from the terminal configured for your Source Account (replace the bucket ARN and role ARN):

```bash
aws datasync create-location-s3 \
  --s3-bucket-arn arn:aws:s3:::destinationBucket \
  --s3-config '{"BucketAccessRoleArn":"arn:aws:iam::source-account-id:role/data-sync-role"}'
```

A successful command will return a `LocationArn`. If you encounter an **Access Denied** error, carefully review the IAM role permissions and bucket policies from the previous steps.

### 2. Create the Task

1. Navigate to the **DataSync console** in the Source Account.
2. Click **Create task**.
3. For the **source location**, select **Amazon S3**, choose the region of your source bucket, select the source bucket, and choose the `data-sync-role` as the IAM role.
4. Click **Next**.
5. For the **destination location**, choose **Choose an existing location**. You should see the location you created with the CLI in the dropdown.
6. Click **Next**.

### 3. Configure Settings

1. Give your task a descriptive name.
2. Configure task settings like **Verify data**, **Bandwidth limit**, and set a schedule for recurring syncs. If you don't set a schedule, you will have to run the task manually.
3. Review your configuration and click **Create task**.

### 4. Start the Task

1. From the **DataSync Tasks** page, select the task you just created.
2. Click the **Start** button to begin the initial sync.
3. You can monitor the progress in the **History** tab.
