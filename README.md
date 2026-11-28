# AWS IAM Obsidian Vault — A Hands-On Course in Cloud Permissions

This repository is an [Obsidian](https://obsidian.md/) vault that models a small AWS environment: four roles, four IAM groups, and the policies that govern what each identity can do. It is deliberately tiny, but every note follows real AWS IAM syntax.

The goal of this README is to teach you IAM **from scratch** using the notes in the vault as worked examples. You do not need an AWS account to read it. If you have never written a JSON policy before, start at Module 2 and follow the links into the vault.

> **Safety note:** Every identifier in this vault is a placeholder (`REGION`, `ACCOUNT_ID`, `FUNCTION_NAME`, `TABLE_NAME`, `KEY_ID`, `nexora-*`). There are no real account IDs, access keys, or ARNs. The repository is public, so keep it that way.

## Architecture at a glance

![AWS IAM access architecture](<AWS IAM Access Architecture.png>)

The diagram above shows how the identities and policies in this vault fit together: which principals assume each role, which policies are attached to each identity, and where the resource-based permission fits. Use it as a map while you work through the modules below.

---

## Table of contents

- [Module 0 — What you are looking at](#module-0--what-you-are-looking-at)
- [Module 1 — Open the vault in Obsidian](#module-1--open-the-vault-in-obsidian)
- [Module 2 — The IAM mental model](#module-2--the-iam-mental-model)
- [Module 3 — Anatomy of a policy document](#module-3--anatomy-of-a-policy-document)
- [Module 4 — ARNs and placeholders](#module-4--arns-and-placeholders)
- [Module 5 — Map of the vault](#module-5--map-of-the-vault)
- [Module 6 — Guided lessons](#module-6--guided-lessons)
- [Module 7 — Two requests, end to end](#module-7--two-requests-end-to-end)
- [Module 8 — Security patterns to copy](#module-8--security-patterns-to-copy)
- [Module 9 — Common mistakes and FAQ](#module-9--common-mistakes-and-faq)
- [Module 10 — How to extend the vault safely](#module-10--how-to-extend-the-vault-safely)
- [Glossary](#glossary)
- [Self-test](#self-test)

---

## Module 0 — What you are looking at

**IAM** stands for *Identity and Access Management*. It is the AWS service that answers three questions:

1. **Who is making a request?** (a user, a role, an application, another AWS service)
2. **What are they trying to do?** (`s3:GetObject`, `ec2:StartInstances`, `logs:PutLogEvents`…)
3. **On which resource?** (a bucket, an instance, a log group, a table…)

An **Obsidian vault** is just a folder of Markdown files. Obsidian turns `[[double bracket links]]` into a navigable graph. That is why this repository is useful: you can click from a role to its policies, then follow the backlinks to see who else uses those policies.

**What you will learn by the end:**

- the difference between a user, a group, a role, and a principal;
- how a JSON policy statement is built (`Effect`, `Action`, `Resource`, `Condition`, `Principal`);
- why an explicit `Deny` beats every `Allow`;
- why some policies live on the identity and others live on the resource;
- how least privilege is applied in practice (scoping ARNs and adding conditions);
- how to read and extend this vault without breaking its link symmetry.

---

## Module 1 — Open the vault in Obsidian

1. Install Obsidian from [obsidian.md](https://obsidian.md/).
2. Choose **Open folder as vault** and select the `AWS` folder (the one containing the `.md` files and the hidden `.obsidian` folder).
3. Open **Graph view** (command palette → *Graph: Open graph view*). Each note is a dot; each wikilink is a line.
4. Open any role, for example `EC2Role.md`, and click a link such as `[[EC2 – S3 Read Policy]]`. Then look at the **Backlinks** panel at the bottom to see every note that points back.

Two conventions matter in this vault:

- Note names use an **en dash** (`–`), not a hyphen (`-`). Example: `Lambda – Execution Policy.md`. Obsidian links must match exactly.
- Wikilinks never include `.md`: write `[[EC2Role]]`, not `[[EC2Role.md]]`.

If you prefer not to install Obsidian, every file is plain Markdown and can be read on GitHub. The links will not be clickable there, but the content is identical.

---

## Module 2 — The IAM mental model

### 2.1 Identities and principals

| Term | Meaning | Vault example |
|---|---|---|
| **IAM user** | A human or a long-lived credential. Has permanent access keys or a password. | None yet — the vault models groups and roles, not individual users. |
| **IAM group** | A collection of **users**. Permissions are attached to the group and inherited by its members. Groups cannot be assumed. | `EC2Group`, `LambdaGroup`, `DeveloperGroup`, `AdminGroup` |
| **IAM role** | An identity with **no permanent credentials**. Something assumes it and gets temporary credentials. | `EC2Role`, `LambdaRole`, `DeveloperRole`, `AdminRole` |
| **Principal** | The generic word for whoever/whatever makes a request: a user, a role session, or an AWS service. | `ec2.amazonaws.com`, `lambda.amazonaws.com`, `s3.amazonaws.com` |

The single most common beginner mistake is thinking a group contains roles. **It does not.** A group contains users only. Roles are assumed by people or services. In this vault, the role links in group notes live under `## Same Access Profile As` and are explicitly labeled as comparison edges, because the vault is modeling "a similar access level", not real membership.

### 2.2 Permissions are attached, not baked in

An identity starts with **no permissions**. You attach policies to grant them. A role can have several identity-based policies at once, and the effective permissions are the union of all allows, minus any explicit deny.

```text
identity (role or group) ──attached──> policy ──contains──> statements
                                                  │
                                                  ├── Allow ...
                                                  ├── Allow ...
                                                  └── Deny  ...   ← wins over everything
```

### 2.3 The four kinds of policy in this vault

1. **Identity-based policies** — attached *to* a role or group. They say "this identity may do X".
   Examples: `S3ReadPolicy`, `Lambda – Execution Policy`, `AdministratorAccess`.
2. **Trust policies** — a special resource-based policy attached *to a role*. They say "these principals are allowed to assume this role". They always use the action `sts:AssumeRole`.
   Examples: `EC2Role – Trust Policy`, `LambdaRole – Trust Policy`, `DeveloperRole – Trust Policy`.
3. **Resource-based policies** — attached *to a resource* (an S3 bucket, a Lambda function, a KMS key). They contain a `Principal` field and say "this resource accepts requests from X".
   Example: `Lambda – S3 Invoke Permission`.
4. **Guardrails** — not identity-attached. An **SCP** (service control policy) limits whole accounts, and a **bucket policy** limits a bucket. The vault mentions both in notes but does not model them as separate notes.

A trust policy is technically a resource-based policy whose resource is the role itself. That is why its note uses `## Used By` instead of `## Attached To`.

### 2.4 Allow, default deny, and explicit deny

AWS evaluates a request roughly like this:

1. Is there an applicable **explicit Deny** anywhere (identity policy, SCP, bucket policy, permissions boundary)? → **denied, stop.**
2. Is there an applicable **Allow** in an identity policy or a resource-based policy? → **allowed.**
3. Nothing matched? → **denied** (this is called *default deny*).

`Explicit Deny – S3 Delete.md` demonstrates rule 1. Even though `EC2Role` and `LambdaRole` are allowed to write to the product-images bucket through other policies, they can never delete objects from it. It also carries a warning: a deny attached to a role can be detached by mistake, so for serious protection also enforce it in a bucket policy or an SCP.

### 2.5 Least privilege

*Least privilege* means granting only the actions, on only the resources, that a workload actually needs. In practice that means:

- prefer `arn:aws:s3:::nexora-product-images/*` over `arn:aws:s3:::*`;
- add a `Condition` so `StartInstances`/`StopInstances` only work on dev-tagged instances;
- scope log actions to a specific log group instead of `*`;
- avoid `AdministratorAccess` except for a tightly controlled break-glass role.

You will see each of these in the vault. You will also see two intentional `*` resources — Module 5 explains why.

---

## Module 3 — Anatomy of a policy document

Every policy in the vault is JSON. Here is the shape, using `Developer – Development Policy.md` as the example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DescribeInstances",
      "Effect": "Allow",
      "Action": ["ec2:DescribeInstances"],
      "Resource": "*"
    },
    {
      "Sid": "ManageDevelopmentInstances",
      "Effect": "Allow",
      "Action": ["ec2:StartInstances", "ec2:StopInstances"],
      "Resource": "arn:aws:ec2:REGION:ACCOUNT_ID:instance/*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/Environment": "dev"
        }
      }
    }
  ]
}
```

Field by field:

| Field | What it does | Notes from the example |
|---|---|---|
| `Version` | Policy language version. | Always `"2012-10-17"` in modern policies. |
| `Statement` | An array of statements. Order does not matter. | Two statements here: one read, one write. |
| `Sid` | A human-readable statement ID. Optional, but useful for debugging. | `DescribeInstances`, `ManageDevelopmentInstances`. |
| `Effect` | `Allow` or `Deny`. | No "default allow". |
| `Action` | The API operation(s). Format `service:Operation`. | `ec2:DescribeInstances`, `s3:GetObject`, `logs:PutLogEvents`. Wildcards like `s3:*` are possible but broad. |
| `Resource` | The ARN the action applies to. | `*` means "all resources", which is sometimes unavoidable. |
| `Condition` | Extra checks evaluated at request time. | `StringEquals` on a tag keeps the write actions on dev machines only. |
| `Principal` | Who is allowed/denied. Only in resource-based policies. | See `LambdaRole – Trust Policy.md` and `Lambda – S3 Invoke Permission.md`. |

**Read the second statement out loud:** *"Allow starting and stopping EC2 instances, but only instances in this account/region whose `Environment` tag equals `dev`."* The `DescribeInstances` statement has no condition and uses `*`, because EC2 describe actions historically do not support resource-level permissions.

Conditions are operators plus keys. The vault uses three:

- `StringEquals` — exact string match (`aws:ResourceTag/Environment`, `aws:SourceAccount`).
- `ArnLike` — wildcard match on an ARN (`aws:SourceArn`).
- `BoolIfExists` — boolean check that also passes if the key is absent. See the MFA caveat in Module 9.

---

## Module 4 — ARNs and placeholders

An **ARN** (Amazon Resource Name) uniquely identifies an AWS resource:

```text
arn:aws:s3:::nexora-product-images/*
│   │   │  │  │
│   │   │  │  └── resource identifier (here: all objects in the bucket)
│   │   │  └────── region (empty for S3, which is global)
│   │   └───────── service (s3, ec2, logs, dynamodb, secretsmanager, iam…)
│   └───────────── partition (aws, aws-cn, aws-us-gov)
└───────────────── literal "arn"
```

A full ARN with region and account looks like:

```text
arn:aws:ec2:REGION:ACCOUNT_ID:instance/*
arn:aws:logs:REGION:ACCOUNT_ID:log-group:/aws/lambda/FUNCTION_NAME:*
arn:aws:dynamodb:REGION:ACCOUNT_ID:table/nexora-TABLE_NAME
arn:aws:iam::ACCOUNT_ID:root
```

Placeholder meanings:

| Placeholder | Replace with | Where it appears |
|---|---|---|
| `REGION` | An AWS region such as `eu-west-1`. | EC2, logs, DynamoDB, Secrets Manager, KMS ARNs. |
| `ACCOUNT_ID` | Your 12-digit AWS account ID. | Any ARN that needs an account. Never write the real one in a public repo. |
| `FUNCTION_NAME` | Your Lambda function name. | Lambda log group ARN. |
| `TABLE_NAME` | Your DynamoDB table suffix. | `nexora-TABLE_NAME`. |
| `KEY_ID` | A KMS key ID. | Only in the explanatory note about Secrets Manager. |
| `nexora-*` | The fictional application prefix used throughout the vault. | Buckets, secrets, tables. |

Notice the subtle but important S3 distinction:

- `arn:aws:s3:::nexora-product-images` → the **bucket** itself. Needed for `s3:ListBucket`.
- `arn:aws:s3:::nexora-product-images/*` → the **objects** inside it. Needed for `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`.

`getObject` on a bucket ARN does not work, and `ListBucket` on an object ARN does not work. `S3ReadPolicy.md` contains both statements precisely to teach this.

---

## Module 5 — Map of the vault

### Roles

| Note | Purpose |
|---|---|
| `EC2Role.md` | Assumed by an EC2 application server; five attached policies plus a trust policy. |
| `LambdaRole.md` | Assumed by Lambda functions; execution policy, explicit deny, AWS managed policy, trust policy, and one context link. |
| `DeveloperRole.md` | Assumed by developers to manage infrastructure; dev-tag condition policy and MFA-gated trust policy. |
| `AdminRole.md` | Full administrator role; links to `AdministratorAccess` and preserves an original `[[EC2Role]]` note link. |

### IAM groups

| Note | Purpose |
|---|---|
| `EC2Group.md` | Same access profile as `EC2Role`, with a warning that groups hold humans, not services. |
| `LambdaGroup.md` | Same access profile as `LambdaRole`, with the same warning. |
| `DeveloperGroup.md` | Same access profile as `DeveloperRole`. |
| `AdminGroup.md` | Administrator group with an explicit MFA warning. |

### Identity-based policies

| Note | Teaches |
|---|---|
| `S3ReadPolicy.md` | `GetObject` on objects **and** `ListBucket` on the bucket. |
| `EC2 – S3 Read Policy.md` | An older duplicate; cross-linked with `## Duplicate Of`. |
| `EC2 – Database Secret Access Policy.md` | Secrets Manager read plus a KMS note. |
| `Explicit Deny – S3 Delete.md` | Explicit deny beats allows; enforce guardrails outside the role too. |
| `Lambda – Execution Policy.md` | S3 read/write, scoped logs, DynamoDB state actions. |
| `Developer – Development Policy.md` | Unscoped describe + tag-conditioned start/stop. |
| `EC2 – CloudWatch Agent Policy.md` | Metrics with `*` plus tightly scoped log writes. |
| `AWSLambdaBasicExecutionRole.md` | AWS managed logging policy. |
| `AdministratorAccess.md` | `"Action": "*", "Resource": "*"` — the anti-pattern to reserve for break-glass use. |

### Trust policies

| Note | Principal | Extra condition |
|---|---|---|
| `EC2Role – Trust Policy.md` | Service `ec2.amazonaws.com` | none |
| `LambdaRole – Trust Policy.md` | Service `lambda.amazonaws.com` | none |
| `DeveloperRole – Trust Policy.md` | AWS account root `arn:aws:iam::ACCOUNT_ID:root` | `BoolIfExists aws:MultiFactorAuthPresent = "true"` |

### Resource-based policy and other files

| Note | Purpose |
|---|---|
| `Lambda – S3 Invoke Permission.md` | Lets S3 invoke a Lambda function, with `aws:SourceArn` and `aws:SourceAccount` conditions. Linked as `## Context`, not as an attached policy. |
| `create a link.md` | Empty placeholder file left untouched. |

### Why two resources use `*`

`AdministratorAccess` uses `*` because that is its definition. `cloudwatch:PutMetricData` uses `*` because CloudWatch metrics do not support resource-level permissions — there is no narrower ARN to write. In `EC2 – CloudWatch Agent Policy.md` and `Lambda – Execution Policy.md`, the *log* actions are still scoped to a specific log group. A `*` forced by the service is very different from a lazy `*`.

---

## Module 6 — Guided lessons

Work through these in order. Each lesson names the note to open and the question to answer before you move on.

### Lesson 1 — A role is an identity with a trust policy

Open `EC2Role.md`, then `EC2Role – Trust Policy.md`.

- The role note has `## Attached Policies` (what it can do) and `## Trust Policy` (who may become it).
- The trust policy has `## Used By` pointing back to the role. That backlink is what keeps the graph symmetric.
- Question: **why is `sts:AssumeRole` in the trust policy and not in `S3ReadPolicy`?** Because assuming a role is a permission on the role itself, not on S3.

### Lesson 2 — Object permissions vs bucket permissions

Open `S3ReadPolicy.md`. Find the two statements. Then open `EC2 – S3 Read Policy.md`.

- `GetObject` uses the object ARN with `/*`; `ListBucket` uses the bucket ARN without it.
- Both notes are attached to `EC2Role` and `EC2Group`. They are cross-linked with `## Duplicate Of` because their content came from a duplicate in the original vault. Only `S3ReadPolicy.md` was hardened with `ListBucket`.
- Question: **which statement would fail if you removed the `/*` from `GetObject`?** The read of an image object.

### Lesson 3 — Secrets need a key story

Open `EC2 – Database Secret Access Policy.md`.

- The JSON allows `secretsmanager:GetSecretValue` on `nexora/database-credentials-*`.
- The `## Note` explains that if the secret is encrypted with a **customer-managed KMS key**, the caller also needs `kms:Decrypt` on that key. With the AWS-managed `aws/secretsmanager` key, no extra statement is needed.
- Question: **why wasn't `kms:Decrypt` added to the JSON?** Because it depends on which key the secret actually uses; the note documents the decision instead of guessing.

### Lesson 4 — Deny wins, and guardrails should live higher up

Open `Explicit Deny – S3 Delete.md`.

- It denies both `s3:DeleteObject` and `s3:DeleteObjectVersion`. The second one matters: versioned buckets keep deleted versions, and without it a caller could still erase history.
- It is attached to four identities (two roles, two groups) with matching backlinks.
- The note warns that role-attached denies can be detached. Real protection belongs in a bucket policy or an SCP.
- Question: **can an `Allow` somewhere else cancel this `Deny`?** No. An explicit deny always wins.

### Lesson 5 — When `*` is acceptable

Open `EC2 – CloudWatch Agent Policy.md`.

- `cloudwatch:PutMetricData` must use `*` because the service does not support resource-level permissions for it.
- `logs:CreateLogStream` and `logs:PutLogEvents` are scoped to `/aws/ec2/CloudWatchAgent:*`.
- Question: **what is the difference between this `*` and the one in `AdministratorAccess`?** One is a service limitation applied to a single harmless action; the other grants everything.

### Lesson 6 — A Lambda role that does real work

Open `Lambda – Execution Policy.md` and `AWSLambdaBasicExecutionRole.md`.

- The execution policy reads from `nexora-product-images`, writes to `nexora-processed-images`, writes logs to `/aws/lambda/FUNCTION_NAME`, and stores state in `nexora-TABLE_NAME` with `PutItem`, `GetItem`, `UpdateItem`, `Query`.
- `dynamodb:Query` on a table ARN covers the table; querying a secondary index would additionally need the index ARN.
- `AWSLambdaBasicExecutionRole` is an AWS managed policy that logs to `*`. It is attached to `LambdaRole` only.
- Question: **why can one role have both a custom logging statement and the AWS managed logging policy?** Permissions are additive. In a real account you would usually choose one to avoid duplication — the vault keeps both to show the two styles.

### Lesson 7 — Three ways to trust someone

Compare the three trust notes.

- EC2 and Lambda trust a **service principal** so the service can assume the role on your behalf.
- DeveloperRole trusts an **account principal** plus an MFA condition, meaning "an identity in this account that authenticated with MFA".
- All three use `## Used By` back to their role; all three roles use `## Trust Policy` back to the trust note.

### Lesson 8 — Resource-based policies and the confused deputy

Open `Lambda – S3 Invoke Permission.md`.

- The `Principal` is `s3.amazonaws.com`, and the action is `lambda:InvokeFunction`.
- It is attached to the **function**, not to `LambdaRole`. That is why the link is `## Context` rather than `## Attached Policies`.
- `aws:SourceArn` restricts which bucket may trigger the function, and `aws:SourceAccount` blocks a cross-account attacker from using S3 as a confused deputy.
- Question: **would adding this to `LambdaRole` make sense?** No. A role policy has no `Principal` and cannot grant S3 the right to invoke the function.

### Lesson 9 — Groups are for humans, roles are for workloads

Open `EC2Group.md`, `LambdaGroup.md`, and `AdminGroup.md`.

- Each group has `## Attached Policies` and a `## Same Access Profile As` comparison link to the corresponding role.
- `EC2Group` and `LambdaGroup` carry a `## Note` explaining the policies are meant for roles and are kept for modeling only.
- `AdminGroup` carries a `## Note` requiring MFA for all members.
- Question: **if a human needs EC2 access, what is the cleanest design?** Put them in an IAM group with the appropriate policies, or let them assume a role via a trust policy with an MFA condition. Do not give them permanent access keys.

---

## Module 7 — Two requests, end to end

### Scenario A — The web server starts up

1. The EC2 instance launches with an instance profile and calls `sts:AssumeRole` for `EC2Role`.
   `EC2Role – Trust Policy.md` allows `ec2.amazonaws.com` to do this.
2. The app lists images in `nexora-product-images`.
   `S3ReadPolicy.md` allows `s3:ListBucket` **on the bucket**.
3. The app downloads `nexora-product-images/logo.png`.
   `S3ReadPolicy.md` allows `s3:GetObject` **on the object ARN**.
4. The app reads its database password.
   `EC2 – Database Secret Access Policy.md` allows `secretsmanager:GetSecretValue`.
5. The app sends a custom metric.
   `EC2 – CloudWatch Agent Policy.md` allows `cloudwatch:PutMetricData` (with `*`).
6. Someone tries `s3:DeleteObject` on the same bucket.
   `Explicit Deny – S3 Delete.md` blocks it, even though no allow ever granted deletion anyway.

### Scenario B — A new image triggers Lambda

1. An object is uploaded to `nexora-product-images`. S3 needs to call the function.
   `Lambda – S3 Invoke Permission.md` allows `s3.amazonaws.com` to call `lambda:InvokeFunction`, but only when `aws:SourceArn` is that bucket and `aws:SourceAccount` is this account.
2. Lambda assumes `LambdaRole`.
   `LambdaRole – Trust Policy.md` allows `lambda.amazonaws.com`.
3. The function downloads the image (`s3:GetObject`) and writes the processed version to `nexora-processed-images` (`s3:PutObject`).
4. It saves state with `dynamodb:PutItem` / `UpdateItem` and reads it with `GetItem` / `Query`.
5. It writes logs to `/aws/lambda/FUNCTION_NAME`. Two policies could cover this: the custom `Lambda – Execution Policy.md` and the AWS managed `AWSLambdaBasicExecutionRole.md`.
6. It tries to delete the original object.
   The explicit deny attached to `LambdaRole` stops it.

---

## Module 8 — Security patterns to copy

| Pattern | Where to see it | Why it matters |
|---|---|---|
| **Default deny + explicit allow** | Every identity policy | Nothing works until you grant it. |
| **Explicit deny for protected actions** | `Explicit Deny – S3 Delete.md` | Overrides all allows, including future ones. |
| **Defense in depth** | Same note's `## Note` | Bucket policy / SCP survives a role policy being detached. |
| **Resource scoping** | `Developer – Development Policy.md`, `EC2 – CloudWatch Agent Policy.md` | Narrow ARNs reduce blast radius. |
| **Attribute-based conditions** | `aws:ResourceTag/Environment = dev` | One policy can be safe across many resources. |
| **Confused-deputy guard** | `aws:SourceArn`, `aws:SourceAccount` | Stops another account from invoking your function through AWS services. |
| **MFA on human assumption** | `DeveloperRole – Trust Policy.md`, `AdminGroup.md` | Compromised passwords alone are not enough. |
| **Encryption key awareness** | Secrets note | Reading a secret can also require `kms:Decrypt`. |
| **Service-justified wildcards** | CloudWatch metric note, managed policy notes | Document *why* a `*` is there. |
| **Bidirectional links** | Every note | Makes the graph trustworthy and reviewable. |

---

## Module 9 — Common mistakes and FAQ

**1. "Can I attach a policy to an IAM group to let an EC2 instance use it?"**
No. Groups are for users. Use a role and attach the policy to the role. The group notes in this vault are comparison models, explicitly flagged in their `## Note` sections.

**2. "What is the difference between a trust policy and an execution policy?"**
The trust policy decides *who can assume the role*. The execution (permissions) policy decides *what the role can do after being assumed*. Both are required.

**3. "Why does `ListBucket` use a different ARN from `GetObject`?"**
Because they act on different things: the bucket and the objects inside it. See Module 4.

**4. "Why do two notes have almost the same S3 policy?"**
They came from a duplicate in the original material. Rather than delete either, the vault keeps both and cross-links them with `## Duplicate Of`. Only `S3ReadPolicy.md` has `ListBucket`.

**5. "Is `BoolIfExists aws:MultiFactorAuthPresent = true` a strict MFA requirement?"**
Not quite. `BoolIfExists` evaluates to true when the key is absent. For a role assumed by an identity in the same account the key is normally present, but for a strict guarantee many teams use a `Deny` with `BoolIfExists ... "false"` or a `Null` check. The vault keeps the requested form; treat this as a nuance to verify against your real account.

**6. "Does `AdministratorAccess` belong on a normal workload role?"**
No. Reserve it for controlled break-glass administrators. The vault includes it to document the admin access profile, and `AdminGroup.md` requires MFA.

**7. "Why is `Principal` missing from most policies?"**
Identity-based policies are attached to an identity, so AWS already knows the principal. `Principal` only appears in resource-based policies such as trust policies and the S3 invoke permission.

**8. "Can I copy these JSON blocks into production as-is?"**
Only after replacing every placeholder and re-checking the scope. In particular, replace `FUNCTION_NAME`, `TABLE_NAME`, `KEY_ID`, and `ACCOUNT_ID`, and decide whether you really want both logging policies on LambdaRole.

**9. "Are there real secrets in this repo?"**
No. Scan results found no 12-digit account IDs, no `AKIA` access keys, and no real ARNs. Keep it that way — the repo is public.

---

## Module 10 — How to extend the vault safely

### Editing rules

1. **Append or minimally edit.** Never rewrite an existing JSON block wholesale.
2. **Exact names.** Use the en dash (`–`) in note names and wikilinks, omit `.md` from links.
3. **Stable headings.** Roles/groups use `## Attached Policies`; policies use `## Attached To`. Check for an existing heading before adding one — no duplicates.
4. **Symmetry.** Every role/group → policy link needs a matching policy → role/group backlink. Trust policies use `## Used By`; roles use `## Trust Policy`. Resource-based context uses `## Context` on both sides.
5. **Placeholders only.** No real account IDs, keys, or resource names.

### Template for a new identity-based policy

````markdown
Short description of what this policy grants.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ShortName",
      "Effect": "Allow",
      "Action": ["service:Operation"],
      "Resource": "arn:aws:service:REGION:ACCOUNT_ID:resource/*"
    }
  ]
}
```

## Attached To
- [[SomeRole]]
- [[SomeGroup]]
````

Then add `- [[Your New Policy]]` under `## Attached Policies` in each of those identity notes.

### Template for a new trust policy

````markdown
What may assume this role.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {"Service": "service.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Used By
- [[SomeRole]]
````

Then add a `## Trust Policy` section in `SomeRole.md` linking back.

### Verification script

Run this after any change:

```bash
python3 - <<'PY'
from pathlib import Path
import re, json
d = Path("/home/ant-caffien/Desktop/aws/AWS")
notes = {p.stem: p for p in sorted(d.glob("*.md"))}

def links(t): return re.findall(r"\[\[(.*?)\]\]", t)

for p in notes.values():
    t = p.read_text()
    headings = re.findall(r"^## .*", t, re.M)
    assert len(headings) == len(set(headings)), f"duplicate heading in {p.name}"
    for l in links(t):
        assert l and l in notes, f"broken link {l!r} in {p.name}"
    m = re.search(r"```json\s*(.*?)```", t, re.S) or re.search(r"\s*(\{.*?\})\s*(?:\n##|\Z)", t, re.S)
    if m:
        json.loads(m.group(1))
print("headings, wikilinks and JSON OK")
PY
```

Also grep for secrets:

```bash
grep -rEn '[0-9]{12}|AKIA[0-9A-Z]{16}|arn:aws:[a-z0-9-]+:[a-z0-9-]*:[0-9]{12}:' .
```

There should be no matches.

### Syncing to GitHub

The vault folder is **not** a local git repository. `git push` will not work there. Sync with the GitHub MCP `push_files` tool:

- owner: `berkal749`
- repo: `aws-iam-obsidian-vault`
- branch: `main`
- files: the changed/new `.md` files with their content

Use a descriptive commit message. The current HEAD is `9269eed8312afae1c251cd6be3ff54d97b433b02` — `Harden policies, add trust/DynamoDB/CloudWatch/Admin notes`.

---

## Glossary

| Term | Plain-English definition |
|---|---|
| **Action** | An AWS API operation, written `service:Operation`. |
| **ARN** | A unique address for an AWS resource. |
| **Condition** | An extra test (tag, MFA, source account…) applied when a policy is evaluated. |
| **Default deny** | If no policy allows a request, it is rejected. |
| **Explicit deny** | A `Deny` statement that overrides every allow. |
| **Identity-based policy** | A policy attached to a user, group, or role. |
| **IAM group** | A set of IAM users; not a set of roles. |
| **IAM role** | An identity with temporary credentials, assumed by a principal. |
| **Least privilege** | Granting the minimum permissions needed. |
| **Principal** | Whoever makes the request. |
| **Resource-based policy** | A policy attached to a resource, containing a `Principal`. |
| **SCP** | Service control policy: an account-wide guardrail in AWS Organizations. |
| **Statement** | One Allow or Deny rule inside a policy. |
| **Trust policy** | A resource-based policy on a role that says who may assume it. |
| **Wikilink** | An Obsidian `[[note name]]` link. |

---

## Self-test

1. An explicit `Allow` and an explicit `Deny` both match a request. What happens?
2. Which ARN do you use for `s3:ListBucket`?
3. What field appears in a resource-based policy but not in an identity-based policy?
4. What action is always present in a trust policy?
5. Why does `EC2 – CloudWatch Agent Policy.md` use `"Resource": "*"`?
6. Can a role be a member of an IAM group?
7. What extra permission may be needed when a Secrets Manager secret uses a customer-managed KMS key?

<details>
<summary>Answers</summary>

1. The request is denied. An explicit deny always wins.
2. The bucket ARN, `arn:aws:s3:::nexora-product-images` — without `/*`.
3. `Principal`.
4. `sts:AssumeRole`.
5. CloudWatch `PutMetricData` does not support resource-level permissions; the log actions in the same policy are scoped instead.
6. No. Groups contain users only. The role links in group notes are comparison edges.
7. `kms:Decrypt` on the customer-managed key ARN.

</details>

---

**Repository:** https://github.com/berkal749/aws-iam-obsidian-vault
**Branch:** `main`
**Vault location in Obsidian:** the `AWS` folder containing the `.md` notes and `.obsidian` configuration.
