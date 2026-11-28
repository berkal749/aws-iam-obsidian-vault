
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadDatabaseSecret",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:REGION:ACCOUNT_ID:secret:nexora/database-credentials-*"
    }
  ]
}

## Note
If the secret uses a customer-managed KMS key, add `kms:Decrypt` on that key ARN (for example `arn:aws:kms:REGION:ACCOUNT_ID:key/KEY_ID`). Do not add it to the JSON here.

## Attached To
- [[EC2Role]]
- [[EC2Group]]