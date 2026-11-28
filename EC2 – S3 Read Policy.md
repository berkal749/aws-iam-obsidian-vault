{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadProductImages",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::nexora-product-images/*"
    }
  ]
}

## Duplicate Of
- [[S3ReadPolicy]]

## Attached To
- [[EC2Role]]
- [[EC2Group]]