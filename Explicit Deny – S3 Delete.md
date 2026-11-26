{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PreventImageDeletion",
      "Effect": "Deny",
      "Action": [
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::nexora-product-images/*"
    }
  ]
}

## Attached To
- [[EC2Role]]
- [[LambdaRole]]
- [[EC2Group]]
- [[LambdaGroup]]