EC2 application access group.

IAM user groups contain IAM users, not roles. Members inherit the policies attached below.

## Attached Policies
- [[S3ReadPolicy]]
- [[EC2 – S3 Read Policy]]
- [[EC2 – Database Secret Access Policy]]
- [[Explicit Deny – S3 Delete]]
- [[EC2 – CloudWatch Agent Policy]]

## Same Access Profile As
- [[EC2Role]]

Comparison edge only — roles are not members of IAM groups.

## Note
IAM groups contain human users, not services. These policies are meant for roles. Keep attached for modeling only.
