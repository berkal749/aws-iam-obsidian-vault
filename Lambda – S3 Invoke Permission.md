Resource-based permission allowing S3 to invoke the Lambda function. This is not an identity policy and is not attached to the role.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3Invoke",
      "Effect": "Allow",
      "Principal": {
        "Service": "s3.amazonaws.com"
      },
      "Action": "lambda:InvokeFunction",
      "Condition": {
        "ArnLike": {
          "aws:SourceArn": "arn:aws:s3:::nexora-product-images"
        },
        "StringEquals": {
          "aws:SourceAccount": "ACCOUNT_ID"
        }
      }
    }
  ]
}
```

## Context
- [[LambdaRole]]
