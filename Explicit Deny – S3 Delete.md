{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PreventImageDeletion",
      "Effect": "Deny",
      "Action": [
        "s3:DeleteObject",
        "s3:DeleteObjectVersion"
      ],
      "Resource": "arn:aws:s3:::nexora-product-images/*"
    }
  ]
}

## Note
Also enforce via S3 bucket policy or SCP, since role-attached denies can be detached.

## Attached To
- [[EC2Role]]
- [[LambdaRole]]
- [[EC2Group]]
- [[LambdaGroup]]