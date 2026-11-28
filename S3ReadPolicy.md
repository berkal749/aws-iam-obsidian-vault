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
    },
    {
      "Sid": "ListProductImagesBucket",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::nexora-product-images"
    }
  ]
}

## Attached To
- [[EC2Role]]
- [[EC2Group]]

## Duplicate Of
- [[EC2 – S3 Read Policy]]