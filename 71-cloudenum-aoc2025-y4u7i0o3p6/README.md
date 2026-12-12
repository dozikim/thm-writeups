# AWS Security - S3cret Santa

![71 AWS Security - S3cret Santa](../assets/cloudenum-aoc2025-y4u7i0o3p6.jpg)

- **Room:** https://tryhackme.com/room/cloudenum-aoc2025-y4u7i0o3p6
- **Difficulty:** Easy
- **Duration:** 30 min
- **Type:** Advent of Cyber 2025 — Day 23: AWS enumeration — IAM users, roles and policies, role assumption with STS, and retrieving a file from S3
- **Creator:** Not stated on the room page
- **Official description:** "Learn the basics of AWS enumeration."

## Learning objectives

- Learn the basics of AWS accounts.
- Enumerate the privileges granted to an account, from an attacker's perspective.
- Familiarise yourself with the AWS CLI.

## Tools used

The AWS CLI, pre-configured on the lab machine with credentials for the IAM user `sir.carrotbane` (the CLI reads them from `~/.aws/credentials`). The services exercised are IAM (users, groups, roles, policies), STS (Security Token Service — caller identity and temporary role credentials), and S3 (Simple Storage Service — buckets and objects). No other tooling is needed; every step is an `aws` command whose JSON output you read before deciding the next one.

## Diagrams

### Privilege-escalation chain

```mermaid
flowchart LR
    A[Leaked keys<br/>sir.carrotbane] -->|sts get-caller-identity| B[Confirm identity<br/>and account]
    B -->|iam list-user-policies<br/>+ get-user-policy| C[SirCarrotbanePolicy<br/>IAM enumeration<br/>+ sts:AssumeRole]
    C -->|iam list-roles| D[bucketmaster role<br/>trusts sir.carrotbane]
    D -->|iam get-role-policy| E[BucketMasterPolicy<br/>ListAllMyBuckets<br/>ListBucket, GetObject]
    E -->|sts assume-role<br/>export temp credentials| F[Acting as<br/>bucketmaster]
    F -->|s3api list-buckets<br/>list-objects, get-object| G[easter-secrets-123145<br/>cloud_password.txt]
```

*Diagram: the whole room is one chain — a weak user whose only interesting permission is assuming a stronger role. Diagram created for this writeup.*

### IAM building blocks

```mermaid
flowchart TD
    A[Policy<br/>JSON: Action, Resource,<br/>Condition, Principal] -->|attached or inline| B[User<br/>one identity,<br/>long-lived keys]
    A -->|attached or inline| C[Group<br/>many users,<br/>shared permissions]
    A -->|attached or inline| D[Role<br/>temporary identity,<br/>assumed via STS]
    D --> E[Trust policy<br/>who may assume it]
    E -->|sts:AssumeRole| B
```

*Diagram: policies describe permissions; users, groups and roles receive them. A role additionally has a trust policy naming who may assume it — that trust is the pivot in this room. Diagram created for this writeup.*

## Methodology

### 1. Introduction

The scenario: an infiltrated elf found cloud credentials left on Sir Carrotbane's desk, and the job is to use them to regain access to TBFC's cloud network. Start the lab machine (split view; give it about two minutes to boot) and open a terminal. The AWS CLI is already configured with an Access Key ID and Secret Access Key, so first confirm whose credentials you are holding. STS `get-caller-identity` reports the configured identity:

```bash
aws sts get-caller-identity
```

The output shows the user `sir.carrotbane` and the account number asked for in Task 1: `123456789012`. (The room's example screenshot shows a different account number — see the note under the answers table. Trust the live lab output, which the rest of the room's ARNs also use.)

**Answer: `123456789012`.**

### 2. IAM: Users, Roles, Groups and Policies

IAM (Identity and Access Management) controls who can do what in an AWS account. The four pieces:

- **Users** — a single identity with its own credentials (password and/or access keys); permissions can be granted directly to a user.
- **Groups** — collections of users, so permissions can be managed once for many people instead of per user.
- **Roles** — temporary identities that a user, a service, or an external account can *assume* to gain the role's permissions for a limited session.
- **Policies** — JSON documents that actually describe the permissions: which **Action** is allowed, on which **Resource**, under which **Condition**, and for which **Principal**. Policies are either *inline* (embedded in one identity, deleted with it) or *attached/managed* (reusable across identities).

Misconfigured IAM is behind many real cloud breaches, which is why enumerating it carefully is the skill this room teaches.

**Answer: `policy`.**

### 3. Practical: Enumerating a User's Permissions

Work outward from the identity you hold. List the account's users, then check every place `sir.carrotbane` could be getting permissions — inline policies, attached policies, and group membership:

```bash
aws iam list-users
aws iam list-user-policies --user-name sir.carrotbane
aws iam list-attached-user-policies --user-name sir.carrotbane
aws iam list-groups-for-user --user-name sir.carrotbane
```

There is one inline policy, `SirCarrotbanePolicy`; there are no attached policies and no group memberships. Read the inline policy document itself:

```bash
aws iam get-user-policy --policy-name SirCarrotbanePolicy --user-name sir.carrotbane
```

The policy is mostly read-only IAM enumeration (`iam:ListUsers`, `iam:ListRoles`, `iam:GetUserPolicy`, `iam:GetRolePolicy`, and similar `List*`/`Get*` actions on resource `*`) — useful for reconnaissance but not for touching data. The one action that changes what you can *become* is `sts:AssumeRole`: this user is allowed to assume roles. That is the thread to pull.

**Answer: `SirCarrotbanePolicy`.**

### 4. Assuming Roles

List the roles in the account and inspect the interesting one:

```bash
aws iam list-roles
aws iam list-role-policies --role-name bucketmaster
aws iam list-attached-role-policies --role-name bucketmaster
aws iam get-role-policy --role-name bucketmaster --policy-name BucketMasterPolicy
```

There is a single role, `bucketmaster`, and its trust policy names `sir.carrotbane` as an allowed principal for `sts:AssumeRole` — exactly the permission found in Task 3. Its inline policy, `BucketMasterPolicy`, grants three S3 actions: `s3:ListAllMyBuckets` (on `*`), `s3:ListBucket` (on the buckets `easter-secrets-123145` and `bunny-website-645341`), and `s3:GetObject` (on objects in `easter-secrets-123145`). So besides GetObject and ListBucket, the extra action is ListAllMyBuckets.

Assume the role through STS, which returns temporary credentials (AccessKeyId, SecretAccessKey, SessionToken):

```bash
aws sts assume-role --role-arn arn:aws:iam::123456789012:role/bucketmaster --role-session-name TBFC
```

Export the three returned values into your shell environment so subsequent `aws` calls run as the role, then verify the switch:

```bash
export AWS_ACCESS_KEY_ID="<AccessKeyId from the assume-role output>"
export AWS_SECRET_ACCESS_KEY="<SecretAccessKey from the assume-role output>"
export AWS_SESSION_TOKEN="<SessionToken from the assume-role output>"
aws sts get-caller-identity
```

The identity now shows the assumed `bucketmaster` role (session name `TBFC`) instead of the user. If you need to start over, `unset` the three variables to fall back to the original credentials.

**Answer: `ListAllMyBuckets`.**

### 5. Grabbing a file from S3

S3 (Simple Storage Service) is AWS object storage: files ("objects") live in named containers called buckets. With the role's permissions, enumerate the buckets, look inside the promising one, and download the file:

```bash
aws s3api list-buckets
aws s3api list-objects --bucket easter-secrets-123145
aws s3api get-object --bucket easter-secrets-123145 --key cloud_password.txt cloud_password.txt
cat cloud_password.txt
```

`list-buckets` confirms the buckets named in the role policy; `easter-secrets-123145` contains `cloud_password.txt`, and `get-object` copies it locally. Its contents are the room's flag.

**Answer: `THM{more_like_sir_cloudbane}`.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | Run `aws sts get-caller-identity`. What is the number shown for the "Account" parameter? | `123456789012` |
| 2 | What IAM component is used to describe the permissions to be assigned to a user or a group? | `policy` |
| 3 | What is the name of the policy assigned to `sir.carrotbane`? | `SirCarrotbanePolicy` |
| 4 | Apart from GetObject and ListBucket, what other action can be taken by assuming the bucketmaster role? | `ListAllMyBuckets` |
| 5 | What are the contents of the cloud_password.txt file? | `THM{more_like_sir_cloudbane}` |

Note: 5 entries (5 tasks) — 5 scored answers and no checkbox questions, all published and cross-checked, so none needed a "Verify in lab" marker. Verification: the official room page at the URL above confirms the title, description, learning objectives, all five tasks and questions, the IAM concepts, every command, the `bucketmaster` trust policy and `BucketMasterPolicy` contents, and the bucket/file names; it also labels the room "Advent of Cyber 2025 - Day 23". Difficulty Easy and duration 30 min are from Bharat's completed-list card for this room (verified 2026-12-12); some walkthroughs describe the level as intermediate/Medium, and the fetched room text does not state a creator, so that field says so rather than guessing. All five answers agree across multiple independent walkthroughs. Conflicts to be aware of: (1) the room's Task 1 example screenshot shows Account `332173347248`, but the live lab output reported by walkthroughs — and every ARN used later in the room itself (role ARN, assumed-role ARN) — uses `123456789012`, which is the accepted answer in the table; (2) the Task 2 answer appears capitalised as "Policy" in one walkthrough and lowercase `policy` in others, so the table uses lowercase; (3) the room prose and one walkthrough shorten the Task 4 action to "ListAllBuckets" (that is the policy statement's Sid), but the actual action in `BucketMasterPolicy` is `s3:ListAllMyBuckets` and the accepted answer is `ListAllMyBuckets` without the `s3:` prefix.

## Key takeaways

- **Leaked keys are the breach** — a long-lived IAM access key left lying around gave away the whole chain; treat access keys like passwords and prefer short-lived credentials.
- **Enumerate before you escalate** — `get-caller-identity` → user policies (inline, attached, groups) → roles → role policies is the standard attacker loop; each answer tells you what to ask next.
- **`sts:AssumeRole` is a privilege-escalation primitive** — a user with only read-only IAM permissions still reached sensitive S3 data because a role trusted them.
- **Trust policies are attack surface** — who may assume a role matters as much as what the role can do; audit both sides of every role.
- **Policies are the unit of permission** — Action + Resource (+ Condition/Principal) in JSON; reading the document, not the policy name, tells you the real power.
- **Least privilege would have stopped this** — scoping `sts:AssumeRole` and S3 actions to the minimum, and not storing secrets in a bucket a broadly-assumable role can read, breaks the chain at several points.

## Sources

- Official room: https://tryhackme.com/room/cloudenum-aoc2025-y4u7i0o3p6
