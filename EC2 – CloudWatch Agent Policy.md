EC2 CloudWatch agent permissions. CloudWatch metrics do not support resource-level permissions, so `cloudwatch:PutMetricData` uses `*`; log actions are scoped to the agent log group.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PutMetrics",
      "Effect": "Allow",
      "Action": [
        "cloudwatch:PutMetricData"
      ],
      "Resource": "*"
    },
    {
      "Sid": "WriteAgentLogs",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:REGION:ACCOUNT_ID:log-group:/aws/ec2/CloudWatchAgent:*"
    }
  ]
}
```

## Attached To
- [[EC2Role]]
- [[EC2Group]]
