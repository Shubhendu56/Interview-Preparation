# Senior DevOps Engineer: Interview Questions with Detailed Answers

How to use this: the answers are written as you would say them in an interview, with enough depth for follow-ups. Replace the generic examples with your own real projects and numbers wherever you can.

---

# 1. Terraform

## 1.1 How do you structure a Terraform repo for multiple environments and accounts?

There are three common approaches. I pick based on team size and blast-radius needs.

| Approach | How it works | Pros | Cons |
|---|---|---|---|
| **Workspaces** | One codebase, `terraform workspace` per env | Minimal duplication | Same backend/credentials for all envs; easy to apply to the wrong env; hard to have env-specific differences |
| **Directory per environment** | `envs/dev`, `envs/stage`, `envs/prod`, each calling shared modules | Explicit, separate state and backend per env, easy to review | Some boilerplate repeated |
| **Terragrunt (or similar)** | DRY wrapper that generates backend/provider config and passes inputs | Very little duplication, dependency management between stacks | Extra tool to learn and maintain |

My preferred layout for multi-account AWS:

```
infra/
├── modules/                 # reusable, versioned modules
│   ├── s3-static-site/
│   ├── cloudfront/
│   └── lambda-api/
├── live/
│   ├── dev/       (account A)
│   │   ├── network/
│   │   ├── app/
│   │   └── backend.tf
│   ├── stage/     (account B)
│   └── prod/      (account C)
└── .gitlab-ci.yml
```

Key principles:
- **One state per environment per component** (network, app, data), not one giant state. This reduces blast radius and speeds up plans.
- **One AWS account per environment**, with the pipeline assuming a role in the target account.
- Modules are versioned (Git tags) and consumed via `source = "git::...//modules/x?ref=v1.4.0"`, so prod can lag dev deliberately.
- Workspaces are fine for short-lived, identical copies (for example, per-branch preview environments), but not for dev/stage/prod.

## 1.2 How do you design a reusable module?

A good module has a **small, clear purpose** and a **stable interface**.

**Structure**
```
modules/s3-static-site/
├── main.tf
├── variables.tf
├── outputs.tf
├── versions.tf        # required_version + required_providers
└── README.md          # generated with terraform-docs
```

**Variables**
- Give every variable a `description` and a `type`. Use `validation` blocks for constraints.
- Provide **safe defaults** only where a default is genuinely sensible (for example, versioning enabled). Leave required inputs without defaults (`name`, `environment`).
- Prefer a few well-typed objects over dozens of booleans.

```hcl
variable "bucket_name" {
  type        = string
  description = "Globally unique bucket name"
  validation {
    condition     = can(regex("^[a-z0-9.-]{3,63}$", var.bucket_name))
    error_message = "Bucket name must be 3-63 chars, lowercase, digits, dots or hyphens."
  }
}

variable "tags" {
  type    = map(string)
  default = {}
}
```

**Outputs**
- Expose only what consumers need (ARN, ID, domain name). Outputs are the module's public API, so changing them is a breaking change.

**Defaults and security**
- Bake in secure defaults: block public access, encryption on, versioning on, least-privilege policies.

**Versioning**
- Use semantic versioning with Git tags: MAJOR for breaking interface changes, MINOR for new optional inputs, PATCH for fixes.
- Pin provider versions with `~>` in `versions.tf`.
- Keep a changelog and test the module before tagging (see 1.7).

**Avoid**
- Provider configuration inside modules (pass providers in instead).
- "God modules" that create everything. Compose small modules instead.

## 1.3 How do you set up remote state in AWS and protect it?

**Backend config**
```hcl
terraform {
  backend "s3" {
    bucket       = "myorg-tfstate-prod"
    key          = "prod/app/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    kms_key_id   = "alias/tfstate"
    use_lockfile = true   # S3 native locking (Terraform >= 1.10)
  }
}
```

**Locking**
- Historically this used a **DynamoDB table** with a `LockID` key (`dynamodb_table = "tf-locks"`). The DynamoDB approach is now deprecated in favour of **S3-native locking** (`use_lockfile = true`, Terraform 1.10+). On older versions, use DynamoDB.
- Locking prevents two applies from corrupting state concurrently.

**Protecting the state bucket**
- **Versioning enabled**, so you can roll back a corrupted or deleted state file.
- **Encryption at rest** (SSE-KMS) and TLS-only access via a bucket policy (`aws:SecureTransport`).
- **Block Public Access** on.
- **Tight IAM**: only the CI role and a small admin group can read/write; use a bucket policy and, ideally, a dedicated "state" account.
- **Access logging / CloudTrail data events** on the bucket for auditing.
- **MFA delete or Object Lock** for critical environments.
- Remember: **state contains secrets in plaintext** (passwords, keys). Treat read access to state as read access to secrets.

**Bootstrap problem**: the state bucket itself is created by a small separate Terraform config (or CloudFormation) with local state, then migrated with `terraform init -migrate-state`.

## 1.4 Someone changed a resource in the console and state has drifted. How do you detect and fix it?

**Detect**
- `terraform plan` (or `terraform plan -refresh-only`) compares real infrastructure to state and config and shows differences.
- Run **scheduled drift-detection pipelines** (nightly `plan -detailed-exitcode`; exit code 2 means changes were detected) and alert on them.
- Use **AWS Config** and CloudTrail to find *who* changed it and when.

**Decide which side is right**
1. **The manual change was wrong**: run `terraform apply`. Terraform reverts the resource to match code.
2. **The manual change was right** (for example, an emergency fix): update the `.tf` code to match, then run `plan` to confirm "no changes".
3. **Only state is stale**: `terraform apply -refresh-only` updates state to reflect reality without changing infrastructure.

**Prevent**
- Restrict console write access (read-only for humans, with break-glass roles).
- Use SCPs/IAM so only the pipeline role can modify managed resources.
- Tag resources `ManagedBy=terraform`.
- Make the drift report visible to the team.

## 1.5 Explain `terraform import`, `moved` blocks and `state mv`

| Tool | Purpose | Example |
|---|---|---|
| **`terraform import`** / `import {}` block | Bring an **existing real resource** under Terraform management (adds it to state) | You have a click-ops S3 bucket and want to manage it |
| **`moved` block** | Tell Terraform a resource **was renamed or moved** in code, so it does not destroy and recreate | Renaming `aws_s3_bucket.a` to `aws_s3_bucket.site` or moving it into a module |
| **`terraform state mv`** | Imperatively move a resource address inside state | Same intent as `moved`, but a one-off CLI action |

```hcl
# Declarative import (Terraform >= 1.5), reviewable in a plan
import {
  to = aws_s3_bucket.site
  id = "my-existing-bucket"
}

# Refactor without destroy/recreate
moved {
  from = aws_s3_bucket.a
  to   = aws_s3_bucket.site
}
```

**When to use which**
- Prefer **`moved` blocks** for refactors: they are in code, reviewed in MRs, and work for everyone who applies, including other workspaces and environments.
- Prefer **`import` blocks** over the CLI command: they appear in `plan`, so you can review before anything changes.
- Use **`state mv`** for quick one-offs, or when moving resources between *separate state files* (`state mv -state-out=...`), and always back up state first.
- Afterwards, run `plan` and confirm it shows no unintended changes.

## 1.6 `count` vs `for_each`: when does each cause problems?

- **`count`** indexes resources by position: `aws_instance.web[0]`, `[1]`, `[2]`.
  - **Problem**: if you remove an item from the *middle* of a list, every later index shifts, so Terraform wants to destroy and recreate resources that did not really change.
  - Good for: simple on/off toggles (`count = var.enabled ? 1 : 0`) or truly identical copies.
- **`for_each`** indexes by a **stable key**: `aws_s3_bucket.b["logs"]`.
  - Removing one key affects only that resource.
  - **Problem 1**: keys must be known at plan time. If keys come from a resource that does not exist yet ("known after apply"), you get an error. Use static keys or a `-target` apply as a workaround, or restructure.
  - **Problem 2**: it needs a map or a set of strings (use `toset()`), not a list with duplicates.

```hcl
resource "aws_s3_bucket" "b" {
  for_each = toset(["logs", "assets", "backups"])
  bucket   = "myorg-${each.key}"
}
```

Rule of thumb: **`for_each` for collections, `count` only for conditional creation.**

## 1.7 How do you test Terraform changes?

A layered approach, from cheapest to most expensive:

1. **`terraform fmt -check`**: style.
2. **`terraform validate`**: syntax and internal consistency.
3. **`tflint`**: provider-specific linting (invalid instance types, deprecated args).
4. **Static security scanning**: `checkov`, `tfsec`/`trivy config`, to catch public buckets, open security groups and unencrypted storage before deploy.
5. **Policy as code**: OPA/Conftest or Sentinel against the JSON plan (for example, "all resources must have tags", "no `0.0.0.0/0` on port 22").
6. **`terraform plan` in the merge request**: saved as an artifact, with the plan summary posted as an MR comment so reviewers see exactly what will change.
7. **Native `terraform test`** (1.6+) or **Terratest** (Go): spin up the module in a sandbox account, assert outputs and real behavior (HTTP 200 from CloudFront, for example), then destroy.
8. **Apply to dev/stage first**, then promote to prod via the same code and a manual approval.

## 1.8 How do you handle a failed apply that left resources half-created?

1. **Don't panic and don't re-run blindly.** Read the error. Terraform records every resource that *did* succeed in state.
2. **Check state and reality**: `terraform state list`, and look in the AWS console/CLI for partially created resources.
3. **Fix the root cause** (IAM permission, quota limit, name conflict, dependency ordering) and **re-run `plan`, then `apply`**. Terraform is mostly idempotent and continues from where it stopped.
4. **If a resource is created in AWS but not in state** (a crash during apply), `import` it, or delete the orphan manually and re-apply.
5. **If a resource is tainted or broken**: `terraform apply -replace="aws_x.y"` (the modern replacement for `taint`).
6. **If the lock is stuck** (the runner died): confirm no apply is running, then `terraform force-unlock <LOCK_ID>`.
7. **If state itself is corrupted**: restore the previous version from S3 versioning.
8. **Post-mortem**: why did it fail? Add validation, a pre-check, or a retry. Large applies can be split into smaller stacks.

## 1.9 How do you manage secrets in Terraform without leaking them into state?

Honest answer: **you can't fully keep a secret out of state if Terraform needs to read or set it.** So you reduce exposure:

- **Never hardcode secrets** in `.tf` or `.tfvars` committed to Git.
- **Don't create secret values in Terraform.** Create the *container* (`aws_secretsmanager_secret`) in Terraform and set the value out-of-band, or use services that generate and manage the secret themselves (for example, RDS `manage_master_user_password = true`, which stores it in Secrets Manager and never in state).
- **Reference, don't read**: pass the secret's *ARN* to Lambda/ECS and let the application fetch it at runtime, instead of using a data source to read the value into Terraform.
- **Use write-only / ephemeral values**: Terraform 1.10+ introduced `ephemeral` resources and 1.11 introduced write-only arguments, which are never persisted to state or plan.
- **Mark variables `sensitive = true`**. This hides them from CLI output but *not* from state.
- **Protect the state itself**: encrypted bucket, KMS, tight IAM, audit logs.
- **Inject CI secrets** via masked/protected GitLab variables or OIDC-fetched credentials, never committed.
- **Scan for leaks**: pre-commit hooks and GitLab secret detection.

---

# 2. AWS

## 2.1 Walk through a request path: user → CloudFront → API Gateway → Lambda → S3/DB. Where can it fail?

```
User ─DNS(Route53)→ CloudFront (edge cache + WAF + TLS)
        ├─ /static/*  → S3 (via OAC)
        └─ /api/*     → API Gateway → Lambda → DynamoDB / S3 / RDS
```

| Hop | What happens | Typical failures |
|---|---|---|
| **DNS** | Alias/CNAME to CloudFront | Wrong record, TTL delays, missing alias |
| **CloudFront** | TLS termination, caching, WAF | Cert not in `us-east-1`, domain not in alternate domain names (CNAMEs), stale cache, WAF blocking (403), origin timeout (504), wrong behavior path pattern |
| **API Gateway** | Auth, throttling, routing, mapping | 403 (auth/WAF/resource policy), 429 (throttled), 502/504 (integration issues), CORS misconfig |
| **Lambda** | Executes code | Timeout, OOM, unhandled exception, cold starts, concurrency limits (throttle), bad IAM role, VPC without NAT/endpoints so it cannot reach AWS APIs |
| **S3/DB** | Data access | AccessDenied (IAM/bucket policy/KMS), throttling, connection exhaustion (RDS), missing keys |

**How I would debug**: trace the request **hop by hop** with a correlation ID. Check CloudFront logs and `X-Cache` header, then API Gateway access/execution logs, then Lambda CloudWatch logs and X-Ray traces, then downstream service metrics.

## 2.2 How would you set up a private S3 bucket served via CloudFront (OAC vs OAI)?

1. Create the S3 bucket with **Block Public Access ON**, encryption on, versioning optional.
2. Create a CloudFront distribution with the S3 bucket as origin using the **REST endpoint** (not the website endpoint), and an **Origin Access Control (OAC)**.
3. Add a **bucket policy** that allows only that distribution:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowCloudFrontOAC",
    "Effect": "Allow",
    "Principal": { "Service": "cloudfront.amazonaws.com" },
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::my-bucket/*",
    "Condition": {
      "StringEquals": {
        "AWS:SourceArn": "arn:aws:cloudfront::111122223333:distribution/EDFDVBD6EXAMPLE"
      }
    }
  }]
}
```

4. Set a **default root object** (`index.html`) and **custom error responses** (for SPAs, map 403/404 to `/index.html` with 200).

**OAC vs OAI**
- **OAI (legacy)**: older mechanism, does not support SSE-KMS, newer regions, or PUT/POST well.
- **OAC (current, recommended)**: uses SigV4, supports SSE-KMS, all S3 features and all regions, and uses a service principal with `SourceArn` conditions, which gives finer security.
- Migrate OAI to OAC where possible.

## 2.3 CloudFront returns stale content after a deploy. How do you debug it?

**Step 1: confirm it's the cache.**
```bash
curl -sI https://example.com/app.js | grep -iE 'x-cache|age|cache-control|etag|last-modified|via'
```
- `X-Cache: Hit from cloudfront` and a high `Age` mean it is served from edge cache.

**Step 2: check what controls TTL.**
- Origin `Cache-Control` / `Expires` headers, plus the cache policy's min/default/max TTL.
- `max-age`/`s-maxage` set to something long (for example a day) on `index.html`.

**Step 3: check the cache key.**
- Query strings, headers and cookies are included in the key only if the cache policy says so. A mismatch can cause both stale hits and fragmentation.

**Step 4: check other layers**: the browser cache (`Cache-Control: max-age` honored locally), a corporate proxy, S3 object versioning (was the new object actually uploaded?), and the deploy script (`aws s3 sync` run, wrong bucket or prefix?).

**Fixes**
- **Immutable, hashed filenames** for assets (`app.3f9a1c.js`) with long TTL (`max-age=31536000, immutable`).
- **Short or no-cache for `index.html`** (`Cache-Control: no-cache`, or a low TTL) so it always points to new hashed assets.
- **Invalidate** on deploy for files that cannot be versioned: `aws cloudfront create-invalidation --distribution-id X --paths "/index.html" "/"`. The first 1,000 paths per month are free; avoid wildcard-heavy invalidations on every deploy.
- Use cache policies that respect origin headers, and set correct `Content-Type`/`Cache-Control` metadata at upload time (`aws s3 cp --cache-control ...`).

## 2.4 Lambda is timing out or has cold starts. What do you check?

**Timeouts**
- **Function timeout** setting (max 15 minutes), and the **API Gateway integration timeout** (default 29 seconds for REST APIs, 30 seconds for HTTP APIs), which cuts off long requests with a 504 even if Lambda would finish later.
- **Downstream latency**: slow DB queries, third-party APIs, DNS. Use X-Ray to see time per segment.
- **VPC networking**: Lambda in a VPC without a NAT gateway or VPC endpoints will hang trying to reach the internet or AWS APIs until timeout.
- **Memory/CPU**: CPU scales with memory. Doubling memory often cuts duration (use AWS Lambda Power Tuning).
- **Connection handling**: create SDK and DB clients *outside* the handler to reuse across invocations; use RDS Proxy for relational DBs.
- **Concurrency throttling**: reserved concurrency set too low, or the account limit hit, causes throttles (429s), not timeouts, but they look similar to clients.
- **Retry and idempotency**: for async invocations, check DLQ and retry behavior.

**Cold starts**
- Causes: new execution environment init (runtime start + your init code + package download).
- Mitigations:
  - Smaller deployment package and fewer imports; lazy-load heavy libraries.
  - A lighter runtime (Node, Python, Go) over heavy JVM; for Java use **SnapStart**.
  - **Provisioned Concurrency** for latency-critical endpoints.
  - Avoid unnecessary VPC attachment (modern Hyperplane ENIs made this much better, but it still adds some init time).
  - Increase memory (faster init).
  - arm64 (Graviton) is often faster and cheaper.

## 2.5 API Gateway returns 403, 502 or 504. What are the likely causes?

**403 Forbidden**
- Missing or invalid auth: IAM signature, Cognito/JWT/Lambda authorizer denying the request.
- **"Missing Authentication Token"** is often just a **wrong path or stage** (the route does not exist).
- Resource policy blocking the source IP/VPC.
- **WAF rule** blocking the request.
- API key required but missing; usage plan issues.
- CORS preflight failing (the browser reports it as a CORS error).
- Lambda authorizer returned a policy that doesn't cover the resource (or cached an old policy).

**502 Bad Gateway**
- **Malformed Lambda proxy response**: the function must return `{ statusCode, headers, body }` with a *string* body. A bad shape or non-JSON-serializable body causes 502.
- Lambda crashed or threw an unhandled exception before returning.
- Lambda response too large (6 MB sync limit).
- Backend (HTTP integration) closed the connection or returned an invalid response.

**504 Gateway Timeout**
- The integration did not respond within the integration timeout (default ~29s for REST). Causes: slow Lambda or backend, Lambda cold start plus long work, network path problems (VPC link, private integration).

**How to debug**: enable **execution logging and access logging** on the stage, use the **API Gateway test console**, check **CloudWatch logs for the Lambda** (match by request ID), and use **X-Ray**.

## 2.6 How do you write a least-privilege IAM policy? Explain identity vs resource policies, permission boundaries, SCPs and AssumeRole.

**Least-privilege process**
1. Start with **what the workload actually needs** (specific actions on specific resources).
2. Grant narrow actions (`s3:GetObject`, not `s3:*`), scoped resources (`arn:aws:s3:::bucket/prefix/*`), and **conditions** (`aws:SourceArn`, `aws:PrincipalOrgID`, `aws:RequestedRegion`, MFA, tags).
3. Refine with data: **IAM Access Analyzer policy generation** from CloudTrail activity, and "last accessed" info to remove unused permissions.
4. Review regularly; use Access Analyzer to detect external/unused access.

**Policy types**

| Type | Attached to | Role |
|---|---|---|
| **Identity-based policy** | User/Role/Group | "What can this principal do?" |
| **Resource-based policy** | The resource (S3 bucket, KMS key, SQS, Lambda, role trust policy) | "Who can access this resource?" Can grant **cross-account** access directly |
| **Permission boundary** | A user/role | Sets the **maximum** permissions an identity can have. Effective permissions = identity policy ∩ boundary. Used to safely delegate role creation |
| **SCP (Service Control Policy)** | AWS Organizations OU/account | A **guardrail** for an entire account. It never *grants*, only limits what is allowed. Applies even to the account root user (not the management account) |
| **Session policy** | Passed at AssumeRole | Further restricts a session |

**Evaluation logic (simplified)**: explicit **Deny** always wins → SCP must allow → resource policy / identity policy must allow (same-account: either is enough; cross-account: *both* sides must allow) → permission boundary and session policies must also allow.

**AssumeRole**
- A principal calls `sts:AssumeRole` and gets **temporary credentials** for a role.
- Two things must align: the **role's trust policy** (who may assume it) and the **caller's permissions** (allowed to call `sts:AssumeRole` on that role).
- Used for cross-account access, CI pipelines, and service roles (Lambda execution role). Use `ExternalId` for third-party access and OIDC/SAML federation to avoid long-lived keys.

## 2.7 "AccessDenied" on cross-account S3 access. How do you troubleshoot it?

Work through the layers systematically:

1. **Identify the principal**: `aws sts get-caller-identity`. Which account and role is actually making the call?
2. **Identity policy** in the caller account: does it allow `s3:GetObject` on that bucket/prefix? (For cross-account, *both* sides must allow.)
3. **Bucket policy** in the bucket account: does it allow the *caller's account or role ARN*? Is there an explicit Deny (for example, `aws:SecureTransport`, VPC endpoint condition, IP condition)?
4. **KMS**: if the object is encrypted with SSE-KMS, the caller needs `kms:Decrypt` in their policy *and* the **key policy** must allow them. This is a very common cause.
5. **Object ownership / ACLs**: objects uploaded by another account may be owned by that account. Use **Bucket owner enforced** (ACLs disabled) to avoid this.
6. **Block Public Access** settings or an **Access Point policy** interfering.
7. **SCPs / permission boundaries** in either account.
8. **VPC endpoint policy**, if access goes through a gateway endpoint.
9. **Role chaining or session tags**: assumed-role session policies may restrict.
10. **Use tools**: IAM Policy Simulator, CloudTrail (the `errorMessage` often names the layer), Access Analyzer, and `aws s3api get-object --debug`.

## 2.8 How would you design a multi-account setup?

**Foundation: AWS Organizations + Control Tower / Landing Zone**

```
Root
├── Management account (billing + Organizations only; no workloads)
├── Security OU
│   ├── Log Archive account (CloudTrail, Config, VPC flow logs; immutable)
│   └── Security Tooling account (GuardDuty, Security Hub, Access Analyzer admin)
├── Infrastructure OU
│   ├── Network account (Transit Gateway, shared VPCs, DNS, egress)
│   └── Shared Services (CI runners, artifact registry)
├── Workloads OU
│   ├── Dev  / Stage / Prod accounts (per app or team)
└── Sandbox OU (cost-capped experimentation)
```

**Key design decisions**
- **Account per environment (and often per workload)** for blast-radius and billing isolation.
- **SCPs** as guardrails: deny leaving the Organization, disable CloudTrail, use unapproved regions, create IAM users with access keys, or make S3 public.
- **Identity**: IAM Identity Center (SSO) tied to your IdP; humans use short-lived roles, no IAM users.
- **Centralized logging**: org-wide CloudTrail and Config to the Log Archive account with Object Lock.
- **Networking**: Transit Gateway or shared VPCs, central egress/inspection, Route53 Resolver rules, private endpoints.
- **Automation**: account vending via **Account Factory for Terraform (AFT)** or Control Tower, baseline stacks applied to every new account (logging, IAM roles, budgets, security tooling).
- **Cost**: consolidated billing, cost allocation tags, budgets per account.
- **CI/CD**: the pipeline assumes a deploy role in each target account (via OIDC).

## 2.9 How do you reduce AWS cost?

1. **Visibility first**: Cost Explorer, CUR + Athena, cost allocation tags (`team`, `env`, `app`), budgets and anomaly detection.
2. **Right-size**: use Compute Optimizer; reduce over-provisioned instances, Lambda memory (Power Tuning), RDS classes.
3. **Commitment discounts**: Savings Plans / Reserved Instances for steady baseline usage; Spot for fault-tolerant workloads (CI runners, batch).
4. **Storage**: S3 lifecycle rules (Intelligent-Tiering, Glacier, expire old versions and incomplete multipart uploads), delete unattached EBS volumes and old snapshots, gp2 → gp3.
5. **Data transfer**: use CloudFront (cheaper egress and caching), VPC endpoints instead of NAT for S3/DynamoDB (gateway endpoints are free), keep traffic in-region/AZ.
6. **NAT Gateway** is a classic hidden cost: consolidate, use endpoints, reduce cross-AZ traffic.
7. **Schedule non-prod**: turn off dev/stage at night and on weekends.
8. **Serverless where it fits**: pay per use; Graviton (arm64) for ~20% savings.
9. **Observability cost**: set CloudWatch log retention, sample traces, avoid high-cardinality custom metrics.
10. **Governance**: tag enforcement (SCP or Config), regular review, and showback/chargeback to teams.

## 2.10 VPC basics

- **Public subnet**: route table has `0.0.0.0/0 → Internet Gateway`. Resources with public IPs are reachable from the internet.
- **Private subnet**: no direct route to the IGW. Outbound internet goes via a **NAT Gateway** (placed in a public subnet).
- **NAT Gateway**: lets private resources initiate outbound connections only. It costs per hour plus per GB, so deploy one per AZ for HA in prod.
- **VPC endpoints**
  - **Gateway endpoints**: S3 and DynamoDB only. Free, implemented as route-table entries.
  - **Interface endpoints (PrivateLink)**: ENIs with private IPs for most other services (Secrets Manager, STS, ECR, SQS...). Charged per hour and per GB.
  - Benefit: private connectivity without NAT or the internet, plus endpoint policies for control.
- **Security groups vs NACLs**

| | Security Group | Network ACL |
|---|---|---|
| Level | Instance/ENI | Subnet |
| State | **Stateful** (return traffic auto-allowed) | **Stateless** (must allow both directions, including ephemeral ports) |
| Rules | Allow only | Allow and Deny, evaluated in rule-number order |
| Default | Deny all inbound, allow all outbound | Default NACL allows all |

- Use security groups as the primary control (reference other SGs instead of CIDRs), and NACLs as a coarse extra layer (for example, blocking a bad CIDR).

---

# 3. Docker

## 3.1 How do you make an image small and secure?

```dockerfile
# ---- build stage ----
FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# ---- runtime stage ----
FROM python:3.12-slim
RUN useradd -r -u 10001 appuser
WORKDIR /app
COPY --from=builder /install /usr/local
COPY --chown=appuser:appuser src/ .
USER appuser
EXPOSE 8080
HEALTHCHECK CMD python -c "import urllib.request;urllib.request.urlopen('http://localhost:8080/health')"
ENTRYPOINT ["python", "app.py"]
```

Checklist:
- **Multi-stage builds**: compile or install in a builder stage; copy only artifacts into the runtime image (no compilers, no build tools).
- **Minimal base image**: `-slim`, `alpine` (watch musl compatibility), or **distroless/scratch** for static binaries.
- **Run as non-root** (`USER`), with a read-only root filesystem and dropped capabilities at runtime.
- **Pin versions** (specific tag, ideally the digest `@sha256:...`) for reproducibility and supply-chain safety, not `latest`.
- **`.dockerignore`** to exclude `.git`, `node_modules`, secrets, and local env files.
- **No secrets in the image or build args** (they remain in layer history). Use BuildKit secrets (3.4).
- **Fewer layers, combined `RUN`**, and clean package caches in the same layer (`apt-get install --no-install-recommends ... && rm -rf /var/lib/apt/lists/*`).
- **Scan** images (3.5) and keep the base updated.
- Add a `HEALTHCHECK` and handle signals properly (use `exec` form so PID 1 receives SIGTERM).

## 3.2 How does layer caching work, and how do you order a Dockerfile?

- Each instruction (`RUN`, `COPY`, `ADD`) creates a **layer**. Docker caches a layer if the instruction and its inputs (file checksums for `COPY`) are unchanged **and all previous layers were cache hits**.
- Once one layer's cache is invalidated, **every layer after it rebuilds**.

**Therefore: order from least- to most-frequently changing.**
```dockerfile
FROM node:20-slim
WORKDIR /app
COPY package*.json ./        # changes rarely
RUN npm ci                    # cached unless dependencies change
COPY . .                      # changes constantly
RUN npm run build
```

Additional techniques:
- Copy dependency manifests first, install, *then* copy source.
- Use BuildKit cache mounts: `RUN --mount=type=cache,target=/root/.cache/pip pip install ...`.
- In CI (ephemeral runners), persist the cache with `--cache-from`/`--cache-to` (registry cache or inline cache), or use BuildKit remote caching.
- Use `.dockerignore` so irrelevant file changes don't bust the `COPY . .` cache.

## 3.3 A container keeps restarting or exits immediately. How do you debug it?

```bash
docker ps -a                          # status and exit code
docker logs --tail 200 <container>    # app output/stack trace
docker inspect <container> --format '{{.State.ExitCode}} {{.State.OOMKilled}} {{.State.Error}}'
docker events                         # restart/die events
```

**Read the exit code**
- `0`: the main process finished normally (a container lives only as long as PID 1; a foreground process is needed).
- `1`: application error.
- `125/126/127`: Docker error / command not executable / command not found (bad `ENTRYPOINT`, missing binary, wrong path, CRLF line endings in the script, missing shebang or exec permission).
- `137`: SIGKILL, usually **OOM killed** (check `OOMKilled: true` and memory limits).
- `139`: segfault.
- `143`: SIGTERM (graceful stop).

**Other common causes**
- Missing environment variables or config files, failed DB connection at startup.
- Wrong file permissions/user (non-root user can't write to a path).
- Port already in use.
- Failing health check with an orchestrator restarting the task.
- A restart policy (`--restart always`) hiding a crash loop.

**Techniques**
- Override the entrypoint to explore: `docker run -it --entrypoint sh image`.
- `docker exec -it <c> sh` if it stays up long enough.
- Run the same command locally with `docker run` and full logging.
- In ECS, check the stopped task's `stoppedReason`; in Kubernetes, `kubectl describe pod` and `kubectl logs --previous`.

## 3.4 `CMD` vs `ENTRYPOINT`, `COPY` vs `ADD`, and secrets at build time

**CMD vs ENTRYPOINT**
- **`ENTRYPOINT`**: the executable that always runs. Args passed to `docker run image args` are *appended*.
- **`CMD`**: default arguments (or default command) that can be **overridden** entirely by `docker run image other-command`.
- Combined pattern: `ENTRYPOINT ["python","app.py"]` + `CMD ["--port","8080"]`.
- Use the **exec form** (`["a","b"]`) not shell form so signals reach the process directly.

**COPY vs ADD**
- `COPY`: copies local files. **Preferred**, because it's predictable.
- `ADD`: also auto-extracts local tarballs and can fetch URLs. That "magic" is why it's discouraged. Use `ADD` only when you need tar auto-extraction, and fetch remote files with `curl` + checksum verification instead.

**Secrets at build time**
- **Never** use `ARG`/`ENV` or `COPY` for secrets. They persist in image layers and `docker history`.
- Use **BuildKit secret mounts**, which are available only during that `RUN` and never stored in a layer:
```dockerfile
# syntax=docker/dockerfile:1
RUN --mount=type=secret,id=npm_token \
    NPM_TOKEN=$(cat /run/secrets/npm_token) npm ci
```
```bash
docker build --secret id=npm_token,src=./npm_token.txt .
```
- For SSH-based private repos: `RUN --mount=type=ssh`.
- At runtime, inject secrets via the orchestrator (ECS task secrets from Secrets Manager/SSM), not baked in.

## 3.5 How do you scan images for vulnerabilities, and handle findings in a base image?

**Scanning**
- Tools: **Trivy**, Grype, Snyk, Docker Scout, **Amazon ECR scanning** (basic or Inspector enhanced scanning).
- Scan **in CI** (fail on HIGH/CRITICAL with a known fix) *and* **continuously in the registry**, because new CVEs appear after the build.
- Generate an **SBOM** (Syft/Trivy) and sign images (Cosign) for supply-chain integrity.

**Handling findings**
1. **Triage**: is it exploitable in your context? Is there a **fix available**? Is the package even used at runtime?
2. **Base image CVE**: rebuild on the **latest patched base** (`docker build --pull --no-cache`), or move to a smaller base (distroless) that eliminates the vulnerable package entirely.
3. **App dependency CVE**: upgrade the library; if no fix exists, mitigate or document.
4. **No fix available / false positive**: add a time-boxed **exception** (`.trivyignore` with justification and expiry) approved by security.
5. **Automate**: scheduled rebuilds (weekly) and Renovate/Dependabot for base image bumps, so patching is routine, not heroic.
6. Track SLAs (for example, critical within 7 days).

---

# 4. GitLab CI/CD

## 4.1 How do you build reusable pipeline templates?

Tools GitLab provides:
- **`include`** (`local`, `project`, `remote`, `template`, `component`): pull shared YAML from a central repo.
- **`extends`**: inherit from hidden job templates (jobs starting with `.`).
- **`!reference`**: reuse specific parts (script, rules) of another job.
- **CI/CD Components** (versioned, with typed `spec: inputs:`): the modern, catalog-style approach.
- **`rules`**: conditional logic (replaces `only/except`).
- **`parallel: matrix`**: run the same job across env/regions.

Example, in a central `ci-templates` project:
```yaml
# templates/terraform.yml
spec:
  inputs:
    tf_dir:
      default: "."
    environment:
      type: string
---
.tf-base:
  image:
    name: hashicorp/terraform:1.9
    entrypoint: [""]
  before_script:
    - cd $[[ inputs.tf_dir ]]
    - terraform init -input=false

tf-plan-$[[ inputs.environment ]]:
  extends: .tf-base
  stage: plan
  script:
    - terraform plan -out=tfplan -input=false
  artifacts:
    paths: ["$[[ inputs.tf_dir ]]/tfplan"]
```
Consumer project:
```yaml
include:
  - project: platform/ci-templates
    ref: v2.3.0              # pin a version
    file: templates/terraform.yml
    inputs:
      tf_dir: infra/live/prod
      environment: prod
```

Best practices: **version and pin** templates (tags, not `main`), document inputs, keep jobs small and composable, and test templates in a sandbox project.

## 4.2 How do you run Terraform in a pipeline?

Typical flow:

```
 MR pipeline:     fmt/validate → tflint → checkov → plan (artifact + MR comment)
 main pipeline:   plan → [manual approval] → apply (using the SAME saved plan)
```

```yaml
stages: [validate, plan, apply]

validate:
  stage: validate
  script:
    - terraform fmt -check -recursive
    - terraform init -backend=false && terraform validate
    - tflint --recursive
    - checkov -d . --quiet

plan:
  stage: plan
  script:
    - terraform init -input=false
    - terraform plan -out=tfplan -input=false
    - terraform show -json tfplan > plan.json
  artifacts:
    paths: [tfplan, plan.json]
    reports:
      terraform: plan.json     # shows plan summary in the MR widget
    expire_in: 1 week

apply:
  stage: apply
  script:
    - terraform init -input=false
    - terraform apply -input=false tfplan
  dependencies: [plan]
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
  environment: production
  resource_group: terraform-prod     # serializes runs, avoids concurrent applies
```

Key points:
- **Apply the exact plan artifact** that was reviewed, to avoid drift between plan and apply.
- **`resource_group`** serializes jobs for one environment.
- **Protected branches and protected environments** with required approvers for prod.
- State locking in S3 as a second safeguard.
- Separate jobs/roles for plan (read-mostly) and apply (write), following least privilege.
- Notify on failure; run scheduled `plan` for drift detection.

## 4.3 How do you authenticate GitLab to AWS without long-lived keys? (OIDC)

Use **OpenID Connect**: GitLab issues a short-lived JWT per job, and AWS exchanges it for temporary credentials.

**AWS side (Terraform)**
```hcl
resource "aws_iam_openid_connect_provider" "gitlab" {
  url             = "https://gitlab.com"
  client_id_list  = ["https://gitlab.com"]   # the audience
}

resource "aws_iam_role" "gitlab_deploy" {
  name = "gitlab-terraform-deploy"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Federated = aws_iam_openid_connect_provider.gitlab.arn }
      Action    = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = { "gitlab.com:aud" = "https://gitlab.com" }
        StringLike   = { "gitlab.com:sub" = "project_path:mygroup/myproject:ref_type:branch:ref:main" }
      }
    }]
  })
}
```

**GitLab side**
```yaml
.aws-auth:
  id_tokens:
    GITLAB_OIDC_TOKEN:
      aud: https://gitlab.com
  before_script:
    - >
      export $(printf "AWS_ACCESS_KEY_ID=%s AWS_SECRET_ACCESS_KEY=%s AWS_SESSION_TOKEN=%s"
      $(aws sts assume-role-with-web-identity
      --role-arn $ROLE_ARN --role-session-name "gitlab-$CI_JOB_ID"
      --web-identity-token $GITLAB_OIDC_TOKEN --duration-seconds 3600
      --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' --output text))
```

Why it matters: no stored `AWS_ACCESS_KEY_ID`, credentials expire in about an hour, and the **trust policy `sub` condition** restricts *which project and branch* can assume the role (for example, only `main` can assume the prod role). Always scope the `sub` claim; a wildcard is a serious risk.

## 4.4 Protected vs masked variables, file vs env variables. Where should secrets live?

| Setting | Meaning |
|---|---|
| **Protected** | Variable is exposed *only* to pipelines running on protected branches/tags. Stops feature branches from reading prod credentials |
| **Masked** | Value is hidden in job logs (must meet format requirements). Masking is best-effort: a script can still leak it (base64, echo with transformation) |
| **Hidden** | Value can't be revealed again in the UI after creation |
| **Environment-scoped** | Limits a variable to a specific environment (`production`) |
| **Env type** | Injected as an environment variable |
| **File type** | GitLab writes the value to a temp file and sets the variable to its **path**. Good for certificates, kubeconfig, JSON service keys, multi-line values |

**Where secrets should live**
- **Best**: not in GitLab at all. Use **OIDC** to get short-lived cloud credentials, and have jobs/applications fetch secrets from **AWS Secrets Manager / SSM Parameter Store / HashiCorp Vault** at runtime (GitLab supports `secrets:` with Vault natively).
- **Acceptable**: protected + masked (+ hidden) CI variables, scoped by environment, for things that can't be fetched dynamically.
- Rotate regularly, audit access, and never print variables (`env`, `set -x`).
- Run secret detection to catch accidental commits.

## 4.5 Runners: shared vs self-hosted, Docker vs Kubernetes executor, scaling and securing

| Choice | Notes |
|---|---|
| **Shared (GitLab-hosted) runners** | Zero maintenance, clean ephemeral VMs. Limited minutes/cost, can't reach private networks, less control |
| **Self-hosted runners** | Access to private VPC resources, custom sizes, cost control. You own patching and security |

| Executor | Notes |
|---|---|
| **Shell** | Runs directly on the host. Fast but job-to-job contamination risk; avoid for untrusted code |
| **Docker** | Each job in a fresh container. Most common. Docker-in-Docker needs `privileged` (risky) or use Kaniko/BuildKit rootless |
| **Kubernetes** | Each job is a pod. Elastic, good isolation, autoscaling via cluster autoscaler/Karpenter |
| **Docker Autoscaler / Fleeting (AWS)** | Spawns EC2 instances on demand, scales to zero |

**Scaling**: autoscaling groups/Karpenter, spot instances for non-critical jobs, tags to route jobs (`gpu`, `prod-deploy`), `concurrent` limits, and cache in S3.

**Securing**
- **Ephemeral** runners (fresh per job) so no data persists.
- Avoid `privileged: true`; use Kaniko/BuildKit rootless for image builds.
- Separate runners for **untrusted** (MR from forks) vs **trusted/prod** jobs; protected runners only run protected branches.
- Runner IAM role is least-privilege (prefer OIDC per job over a broad instance role).
- Restrict network egress, patch regularly, and keep the runner token secret and rotated.

## 4.6 How do you speed up a slow pipeline?

1. **Measure first**: look at job durations and the critical path.
2. **`needs:` (DAG)**: let jobs start as soon as their dependencies finish instead of waiting for the whole stage.
3. **Parallelize**: split test suites (`parallel: N`), `parallel: matrix`, run independent lint/scan jobs concurrently.
4. **Cache dependencies** (`cache: key: files: [lockfile]`), cache Docker layers (BuildKit registry cache), and use an S3 distributed cache for runners.
5. **Right-size runners** and use pre-baked images that already include tools (no `apt install` on every run).
6. **Smaller artifacts and images**; avoid passing huge artifacts (`dependencies: []` where not needed).
7. **Run only what changed**: `rules: changes:` and monorepo path filters; skip heavy jobs for docs-only changes.
8. **Fail fast**: put quick checks (lint, unit tests) before slow ones; use `interruptible: true` to cancel superseded pipelines.
9. **Shallow clones**: `GIT_DEPTH: 20` and `GIT_STRATEGY` tweaks.
10. **Move slow, non-blocking tasks** (full security scans, E2E) to nightly or post-merge pipelines.

## 4.7 How do you add security scanning without blocking developers unnecessarily?

- Use GitLab's built-in templates: **SAST, Dependency Scanning, Container Scanning, Secret Detection, IaC scanning (KICS), DAST**.
- **Shift left, with tiers**:
  - On **MRs**: fast scans (secret detection, SAST, dependency) with results shown in the MR widget.
  - **Block** only on high-confidence critical issues (leaked secrets, critical CVEs with fixes) via **merge request approval policies / scan execution policies**.
  - **Warn** on medium/low: create issues or track in the vulnerability report instead of failing builds.
  - Heavy scans (DAST, full container scans) run on schedule or on the default branch.
- Set `allow_failure: true` initially while tuning, then tighten (a **gradual rollout** builds trust).
- **Reduce noise**: tune rules, dismiss false positives with documented reasons, and only fail on *fixable* issues.
- Give developers fast, clear remediation guidance, and track metrics (mean time to remediate, open critical count) rather than just counting findings.

---

# 5. Python and Linux

## 5.1 Script to find unattached EBS volumes or untagged resources across accounts

```python
#!/usr/bin/env python3
"""Find unattached EBS volumes across accounts/regions."""
import logging
import sys
import boto3
from botocore.config import Config
from botocore.exceptions import ClientError

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger("ebs-audit")

CFG = Config(retries={"max_attempts": 10, "mode": "adaptive"})
ROLE_NAME = "OrganizationAuditRole"
ACCOUNTS = ["111111111111", "222222222222"]       # or list via organizations API
REGIONS = ["ap-south-1", "us-east-1"]


def session_for(account_id: str) -> boto3.Session:
    sts = boto3.client("sts", config=CFG)
    creds = sts.assume_role(
        RoleArn=f"arn:aws:iam::{account_id}:role/{ROLE_NAME}",
        RoleSessionName="ebs-audit",
        DurationSeconds=900,
    )["Credentials"]
    return boto3.Session(
        aws_access_key_id=creds["AccessKeyId"],
        aws_secret_access_key=creds["SecretAccessKey"],
        aws_session_token=creds["SessionToken"],
    )


def unattached_volumes(session, region):
    ec2 = session.client("ec2", region_name=region, config=CFG)
    paginator = ec2.get_paginator("describe_volumes")
    for page in paginator.paginate(Filters=[{"Name": "status", "Values": ["available"]}]):
        yield from page["Volumes"]


def main() -> int:
    findings, errors = [], 0
    for acct in ACCOUNTS:
        try:
            sess = session_for(acct)
        except ClientError as e:
            log.error("Cannot assume role in %s: %s", acct, e)
            errors += 1
            continue
        for region in REGIONS:
            try:
                for v in unattached_volumes(sess, region):
                    findings.append((acct, region, v["VolumeId"], v["Size"]))
            except ClientError as e:
                log.error("%s/%s failed: %s", acct, region, e)
                errors += 1
    for f in findings:
        log.info("UNATTACHED account=%s region=%s volume=%s size=%sGiB", *f)
    log.info("Total unattached: %d", len(findings))
    return 1 if errors else 0


if __name__ == "__main__":
    sys.exit(main())
```

Talking points: assume a read-only role per account, use **paginators**, handle per-account failures without aborting everything, and make it **read-only by default** (a separate `--delete` flag with dry run). For untagged resources, the **Resource Groups Tagging API** (`get_resources`) or **AWS Config rules** (`required-tags`) are more scalable than per-service scripts.

## 5.2 How do you handle pagination, retries and rate limiting in boto3?

**Pagination**: API responses are truncated (for example, 1,000 keys per `list_objects_v2`). Use **paginators**:
```python
paginator = s3.get_paginator("list_objects_v2")
for page in paginator.paginate(Bucket="b", Prefix="logs/"):
    for obj in page.get("Contents", []):
        ...
```
Not every API has a paginator; fall back to looping on `NextToken`/`Marker`.

**Retries**: botocore has built-in retries. Configure them:
```python
from botocore.config import Config
cfg = Config(retries={"max_attempts": 10, "mode": "adaptive"})   # or "standard"
client = boto3.client("ec2", config=cfg)
```
- `standard` mode: exponential backoff with jitter for throttling and transient errors.
- `adaptive` mode: adds client-side rate limiting that adjusts to throttling responses.

**Rate limiting / throttling**
- Catch `ClientError` and check `e.response["Error"]["Code"]` (`Throttling`, `ThrottlingException`, `RequestLimitExceeded`).
- Add your own **exponential backoff with jitter** for non-AWS calls.
- Cap **concurrency** when using threads (`ThreadPoolExecutor(max_workers=5)`), and use **batch APIs** where possible.
- Make operations **idempotent** so a retry is safe (client tokens, check-before-create).
- Also set **timeouts** (`connect_timeout`, `read_timeout`) so a hung call doesn't hang the script.

## 5.3 How do you structure logging and error handling in an automation script?

- Use the `logging` module (not `print`): **levels** (DEBUG for details, INFO for progress, WARNING for recoverable issues, ERROR for failures), timestamps, and structured/JSON format when logs go to CloudWatch or a log pipeline.
- Include **context** (account, region, resource ID) in every message, and **never log secrets**.
- **Catch specific exceptions** (`ClientError`, `botocore.exceptions.NoCredentialsError`), not bare `except:`. Re-raise or record, and never swallow errors silently.
- **Exit codes**: `0` success, non-zero failure, so CI/cron can detect problems (`sys.exit(1)`).
- **Idempotency**: running the script twice must not duplicate or break things (check existence, use `--dry-run` by default for destructive actions).
- **Fail loudly on partial failure**: continue processing the rest but report a summary and return non-zero.
- Use `argparse` for params, environment variables for config, type hints, and unit tests with `moto` (mocked AWS).
- Add timeouts and retries (5.2), and a final summary (counts of success, skipped, failed).

## 5.4 A script works in my shell but fails in cron or CI. Why?

The execution environment differs from your interactive shell:

| Cause | Detail and fix |
|---|---|
| **PATH** | Cron's PATH is minimal (`/usr/bin:/bin`). Use absolute paths or set `PATH` in the crontab |
| **Environment variables** | `.bashrc`/`.profile` aren't loaded. Export what you need explicitly, or source a file |
| **Working directory** | Cron runs from `$HOME` or `/`. Use absolute paths or `cd` at the start |
| **Permissions / user** | Runs as a different user; file not executable (`chmod +x`), no write access to the log dir |
| **Credentials** | AWS profile/SSO session not available. Use an instance role/OIDC in CI, not local credentials |
| **Shell differences** | `sh` vs `bash` (missing bashrc features, `[[ ]]` not supported in `sh`). Use the right shebang (`#!/usr/bin/env bash`) |
| **Interactive prompts / TTY** | No terminal in CI, so anything waiting for input hangs |
| **Python version / virtualenv** | The system Python differs from your venv. Use `/path/to/venv/bin/python` |
| **Locale / timezone** | `LANG`, `TZ` differences break parsing |
| **`%` in crontab** | `%` must be escaped as `\%` |
| **Network** | Different egress/proxy/allowlist in CI |

**Debug**: redirect output (`>> /var/log/job.log 2>&1`), add `set -x`, print `env`, `which`, and `pwd`, and reproduce with `env -i bash --noprofile --norc script.sh`.

## 5.5 How do you find what is eating CPU, memory, disk or file descriptors?

```bash
# CPU / memory (overall + per process)
top  / htop
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
vmstat 1 5                 # run queue, swap, IO wait
free -h                    # memory (look at "available", not "free")

# Load average context: compare to CPU count
uptime; nproc

# Disk space and inodes
df -h
df -i                      # inode exhaustion looks like "disk full"
du -xh --max-depth=1 / 2>/dev/null | sort -h | tail
ncdu /var

# Disk I/O
iostat -xz 1               # %util, await per device
iotop                      # per-process IO

# File descriptors / open files
lsof -p <PID> | wc -l
ls /proc/<PID>/fd | wc -l
cat /proc/<PID>/limits     # "Max open files"
lsof +L1                   # deleted-but-still-open files holding disk space

# Network
ss -tulpn                  # listening sockets and owners
ss -s                      # socket summary
# Kernel / OOM
dmesg -T | grep -i -E 'oom|killed process'
journalctl -k -p err
```

Method: **USE** (Utilization, Saturation, Errors) for each resource: CPU, memory, disk, network. High load with low CPU often means **I/O wait**. Memory "used" can be mostly cache, so check `available`. A "disk full" with free space often means **inodes** or **deleted files held open**.

## 5.6 File permissions, chmod/chown, setuid, umask

- Permissions are three triplets: **user (owner) / group / others**, each `r`(4) `w`(2) `x`(1). `-rwxr-xr--` = 754.
- For **directories**: `r` = list names, `w` = create/delete entries, `x` = enter/traverse.
- **`chmod`** changes permissions: `chmod 640 file`, `chmod u+x,g-w file`, `chmod -R` for recursion.
- **`chown user:group file`** changes ownership (requires root for changing owner).
- **Special bits**
  - **setuid (4xxx)**: executable runs with the *file owner's* privileges (for example, `passwd`). Security-sensitive.
  - **setgid (2xxx)**: runs as the file's group; on a directory, new files inherit the directory's group.
  - **sticky bit (1xxx)**: on a directory, only a file's owner can delete it (`/tmp`).
- **umask**: a mask *subtracted* from default permissions on new files (default 666 for files, 777 for dirs). `umask 022` → new files 644, dirs 755. `umask 077` → private files (600/700).
- Audit setuid files: `find / -perm -4000 -type f 2>/dev/null`.

## 5.7 Linux boot process, systemd units, and troubleshooting a failed service

**Boot process**
1. **Firmware** (BIOS/UEFI) runs POST and finds the boot device.
2. **Bootloader** (GRUB2) loads the kernel and initramfs.
3. **Kernel** initializes hardware, mounts the initramfs, then the real root filesystem.
4. Kernel starts **PID 1: systemd**.
5. systemd reaches the **default target** (`multi-user.target` / `graphical.target`) by starting units in dependency order (in parallel).

**systemd unit example**
```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My App
After=network-online.target
Wants=network-online.target

[Service]
User=myapp
ExecStart=/opt/myapp/bin/run
Restart=on-failure
RestartSec=5
EnvironmentFile=/etc/myapp/env

[Install]
WantedBy=multi-user.target
```
```bash
systemctl daemon-reload
systemctl enable --now myapp
```

**Troubleshooting a failed service**
```bash
systemctl status myapp                 # state, exit code, last log lines
journalctl -u myapp -n 100 --no-pager  # full logs
journalctl -u myapp -b -p err          # errors this boot
systemctl cat myapp                    # effective unit file
systemd-analyze verify /etc/systemd/system/myapp.service
systemctl list-dependencies myapp
systemd-analyze blame                  # slow boot units
```
Common causes: wrong `ExecStart` path or no exec permission, wrong `User`, missing env file, port conflict, dependency ordering (`After=` vs `Requires=`), SELinux/AppArmor denials (`ausearch -m avc`), `Type=` mismatch (`simple` vs `forking`), and start-limit hit (`systemctl reset-failed`).

## 5.8 Practical shell: grep/awk/sed/xargs, pipes, `set -euo pipefail`

**Safe script header**
```bash
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'
```
- `-e`: exit on any command failure.
- `-u`: error on undefined variables (catches typos).
- `-o pipefail`: a pipeline fails if *any* stage fails (not just the last).
- Caveats: `-e` has edge cases (conditionals, `||`), so handle expected failures explicitly (`cmd || true`).
- Add `trap 'echo "failed at line $LINENO"' ERR` and `trap cleanup EXIT`. Quote variables (`"$var"`).

**Examples**
```bash
# Top 10 IPs hitting a web server
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head

# 5xx responses
grep -E '" 5[0-9]{2} ' access.log | wc -l

# Sum column 3
awk -F, '{sum+=$3} END {print sum}' data.csv

# In-place replace
sed -i 's/old/new/g' file.conf

# Delete files older than 7 days (handle spaces safely)
find /var/log/app -type f -mtime +7 -print0 | xargs -0 rm -f

# Run in parallel
cat hosts.txt | xargs -P 4 -I{} ssh {} uptime

# Parse JSON
aws ec2 describe-instances | jq -r '.Reservations[].Instances[] | [.InstanceId,.State.Name] | @tsv'
```

---

# 6. Observability and Production Support

## 6.1 The three pillars (logs, metrics, traces)

| Pillar | What | Best for | Example tools |
|---|---|---|---|
| **Logs** | Discrete, timestamped events with detail | Debugging *what happened* and the specific error | CloudWatch Logs, ELK/OpenSearch, Loki |
| **Metrics** | Numeric time series (aggregated) | Dashboards, alerting, trends, capacity; cheap and fast | CloudWatch Metrics, Prometheus, Grafana |
| **Traces** | End-to-end path of a request across services with timing | Finding *where* latency or errors occur in distributed systems | X-Ray, OpenTelemetry, Jaeger, Tempo |

How they work together: **metrics tell you something is wrong** (alert fires: error rate up), **traces show where** (the slow downstream call), and **logs explain why** (the exception message). Link them with a **correlation/trace ID** in every log line. A fourth, useful signal is **events/profiles** (deploy markers, continuous profiling).

## 6.2 What do you monitor and alert on for a serverless web platform?

**Use the golden signals: latency, traffic, errors, saturation.**

| Layer | Metrics |
|---|---|
| **CloudFront** | 4xx/5xx error rate, cache hit ratio, origin latency, total requests, WAF blocked requests |
| **API Gateway** | `Count`, `4XXError`, `5XXError`, `Latency`, `IntegrationLatency` (p50/p95/p99), throttles |
| **Lambda** | `Errors`, `Throttles`, `Duration` (p95/p99), `ConcurrentExecutions`, `IteratorAge` (streams), DLQ depth, cold-start/init duration |
| **DynamoDB/RDS** | Throttled requests, latency, consumed capacity, connections, CPU, replica lag |
| **S3** | 4xx/5xx, replication lag |
| **Business/synthetic** | Synthetic canary (CloudWatch Synthetics) hitting key user journeys, conversion or login success rate |

**Alert on symptoms, not causes**
- **Page** (urgent): user-facing 5xx rate above a threshold for N minutes, p99 latency breach, canary failing, SLO burn-rate alerts.
- **Ticket/notify** (non-urgent): rising Lambda throttles, nearing quotas, cert expiry in 30 days, cost anomalies.
- Use **composite alarms** and `treat-missing-data` carefully, route by severity (PagerDuty/Opsgenie vs Slack), and attach a **runbook link** to every alert.

## 6.3 How do you set up distributed tracing across API Gateway, Lambda and downstream services?

**With AWS X-Ray**
- Enable **active tracing** on API Gateway (stage setting) and on Lambda (`tracing_config { mode = "Active" }`).
- The trace header `X-Amzn-Trace-Id` propagates automatically between API Gateway and Lambda.
- Instrument the SDK calls in code (the X-Ray SDK or OpenTelemetry) so downstream AWS calls, HTTP calls and DB queries appear as **subsegments**.
- Add **annotations** (indexed, searchable, such as `userTier`) and **metadata** (non-indexed).
- Result: a **service map** and per-request timelines showing where time is spent.

**With OpenTelemetry (vendor-neutral, preferred for portability)**
- Use the **AWS Distro for OpenTelemetry (ADOT) Lambda layer** or the OTel SDK; export to X-Ray, Grafana Tempo, Datadog, etc.
- Propagate **W3C `traceparent`** headers across service boundaries, including async hops (SQS/SNS message attributes).

**Operational points**
- Use **sampling** (for example, 5% baseline plus 100% of errors) to control cost.
- Put the **trace ID in structured logs** so you can jump from a trace to its logs.
- Terraform all of this (API stage `xray_tracing_enabled`, Lambda tracing mode, IAM permissions `xray:PutTraceSegments`).

## 6.4 Describe the last production incident you handled (answer framework)

Use this structure, and fill it with a **real** incident:

1. **Context**: system, scale, your role. (*"Our CloudFront+API Gateway+Lambda platform serving X req/min..."*)
2. **Detection**: how it was found (alarm, customer report, canary) and the time to detect.
3. **Triage and mitigation first**: stabilize before root-causing (rollback, disable a feature flag, scale up, fail over, block a bad IP with WAF).
4. **Diagnosis**: how you narrowed it down (metrics → traces → logs; recent deploys; dependency health).
5. **Resolution**: the actual fix.
6. **Communication**: status updates to stakeholders at a regular cadence; an incident commander and roles.
7. **Postmortem (blameless)**: timeline, root cause, contributing factors, what went well and badly.
8. **Action items**: concrete, owned and dated (alert added, runbook written, guardrail in the pipeline, load test).
9. **Impact and outcome**: duration, users affected, and measurable improvement afterwards (for example, MTTR reduced from 45 to 12 minutes).

*Example skeleton:* "After a deploy, p99 latency tripled and 5xx hit 4%. Alarm fired within 3 minutes. I rolled back via the pipeline (mitigation in 8 minutes), then found through X-Ray that a new Lambda was opening a DB connection per invocation, exhausting RDS connections. Fix: RDS Proxy and client reuse. We added a connection-count alarm and a load test stage to the pipeline."

## 6.5 How do you reduce alert noise? Explain SLI/SLO/error budget.

**Definitions**
- **SLI (Service Level Indicator)**: a measured metric of user experience (for example, % of requests returning non-5xx; % of requests under 300 ms).
- **SLO (Service Level Objective)**: the target for the SLI over a window (for example, **99.9% availability over 30 days**).
- **SLA**: the contractual promise (with penalties), usually looser than the SLO.
- **Error budget** = 100% − SLO. For 99.9% over 30 days: 0.1% × 43,200 minutes ≈ **43.2 minutes** of allowed unreliability.

**How it's used**
- Budget remaining → ship faster and take risks. Budget exhausted → freeze risky releases and focus on reliability. This gives a data-driven balance between velocity and stability.
- **Burn-rate alerts**: alert when the budget is being consumed too quickly (for example, burning 14× the sustainable rate over 1 hour = page; 2× over 6 hours = ticket). This is far better than static thresholds.

**Reducing alert noise**
- Alert on **user-impacting symptoms** and SLO burn, not on every CPU spike.
- Every alert must be **actionable and urgent**; if nobody needs to act, make it a dashboard or ticket.
- Add **duration conditions** (must persist N minutes), use **anomaly detection** or percentiles over averages, deduplicate and group (Alertmanager/PagerDuty), and set maintenance windows.
- **Review alerts after incidents and monthly**: delete or tune flappy and ignored alerts, and track pages per on-call shift.
- Attach **runbooks** and severity levels.

## 6.6 A page is slow for some users only. How do you investigate?

1. **Characterize "some"**: which region, ISP, device, browser, user segment, logged-in or not? Use RUM data (CloudWatch RUM, browser Real User Monitoring), CloudFront logs, and support tickets.
2. **Reproduce with HTTP tooling**:
```bash
curl -o /dev/null -s -w "dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer} total:%{time_total}\n" https://site/page
curl -sI -H "Accept-Encoding: gzip" https://site/page     # headers, X-Cache, Age, Via, X-Amz-Cf-Pop
```
   Slow DNS, slow TLS, high TTFB (backend) and slow download (large payload) point to different layers.
3. **CDN**: is it a cache **miss** for those users (`X-Cache: Miss`, different cache key due to cookies, headers or query strings)? Is a specific **edge location (POP)** slow? Is Origin Shield missing, or origin far from users?
4. **Regional / network**: compare by country/POP; test from different locations (synthetics, WebPageTest); check the route and ISP.
5. **Backend**: compare p99 vs p50 (tail latency), traces for slow requests, a **cold start** hitting some requests, throttling, a slow DB query for specific data (certain accounts with huge datasets).
6. **Client side**: large JS bundles, third-party scripts, blocked or slow assets. Use a **HAR file** from an affected user and browser DevTools' Network and Performance tabs.
7. **Differences by segment**: A/B or feature flags, personalization endpoints that bypass cache, geo-routing or WAF rules challenging some IPs (bot control), IPv6 vs IPv4, HTTP/2 vs HTTP/3.
8. Form a hypothesis, test, and **confirm with data** before changing anything.

## 6.7 Key HTTP headers

| Header | Purpose |
|---|---|
| **`Cache-Control`** | Caching rules. `max-age=N` (browser TTL), `s-maxage=N` (shared caches/CDN), `no-cache` (must revalidate), `no-store` (never store), `public`/`private`, `immutable`, `stale-while-revalidate` |
| **`ETag` / `If-None-Match`** | A validator for conditional requests. The client sends the ETag back; the server returns **304 Not Modified** if unchanged, saving bandwidth |
| **`Last-Modified` / `If-Modified-Since`** | Time-based validator (a weaker alternative to ETag) |
| **`Vary`** | Tells caches which request headers alter the response (for example, `Vary: Accept-Encoding`). Too much variation (`Vary: Cookie` or `User-Agent`) **fragments the cache** and destroys hit ratio |
| **`Content-Type`** | The media type and charset. Wrong values cause rendering and security problems (MIME sniffing); pair with `X-Content-Type-Options: nosniff` |
| **`Content-Encoding`** | gzip/br compression |
| **CORS headers** | `Access-Control-Allow-Origin`, `-Methods`, `-Headers`, `-Credentials`, `-Max-Age`. The browser sends a **preflight `OPTIONS`** request for non-simple requests; the server must answer with allowed origins/methods/headers. You can't use `*` with credentials. Note that API Gateway/Lambda must return CORS headers on error responses too |
| **`Set-Cookie`** | Cookies (`Secure`, `HttpOnly`, `SameSite`) and also a cache-bypass signal for CDNs |
| **`Location`** | Redirect target |
| **`X-Cache`, `Age`, `Via`** | Debug headers showing cache state and hops |

---

# 7. Security

## 7.1 How would you protect a public site?

Defense in depth at the edge:

- **AWS WAF** attached to CloudFront (or API Gateway/ALB):
  - **Managed rule groups**: Core Rule Set (OWASP-style), Known Bad Inputs, SQL injection, IP reputation, Anonymous IP list.
  - **Rate-based rules** to throttle abusive IPs (login and API endpoints especially).
  - **Bot Control** and **Account Takeover Prevention** (ATP) for sensitive flows.
  - **Geo/IP allow/deny lists** where justified, and custom rules for known attack patterns.
  - Start in **Count mode** to tune false positives, then switch to **Block**. Enable **WAF logging** (to S3/CloudWatch/Firehose) and review.
- **AWS Shield Standard** (automatic L3/L4 DDoS protection) and **Shield Advanced** for high-risk apps (DDoS response team, cost protection).
- **CloudFront**: HTTPS only (redirect HTTP→HTTPS), modern TLS policy (TLSv1.2_2021 minimum), OAC so the S3 origin is private, restricted origin access (custom header/secret or managed prefix list so the origin only accepts CloudFront traffic), signed URLs/cookies for private content, geo restrictions if needed.
- **API Gateway**: authentication (Cognito/JWT/IAM), throttling and usage plans, request validation, resource policies.
- **Application-level**: input validation, security headers (7.2), dependency patching, least-privilege roles.
- **Monitoring**: GuardDuty, Security Hub, alerts on WAF block spikes, and a tested incident-response runbook.

## 7.2 Which security headers do you set, and why?

| Header | Purpose / typical value |
|---|---|
| **`Strict-Transport-Security` (HSTS)** | Forces HTTPS: `max-age=31536000; includeSubDomains; preload`. Prevents downgrade and SSL-strip attacks |
| **`Content-Security-Policy` (CSP)** | Whitelists allowed sources for scripts, styles, images and frames, mitigating **XSS**. Example: `default-src 'self'; script-src 'self'; object-src 'none'; frame-ancestors 'none'`. Roll out with `Content-Security-Policy-Report-Only` first |
| **`X-Frame-Options`** (or CSP `frame-ancestors`) | `DENY`/`SAMEORIGIN` prevents **clickjacking** |
| **`X-Content-Type-Options: nosniff`** | Stops browsers from MIME-sniffing a response into an executable type |
| **`Referrer-Policy`** | `strict-origin-when-cross-origin` limits URL leakage to third parties |
| **`Permissions-Policy`** | Disables unneeded browser features (camera, geolocation, microphone) |
| **`Cross-Origin-Opener-Policy` / `-Resource-Policy` / `-Embedder-Policy`** | Cross-origin isolation, mitigating Spectre-class and cross-origin data leaks |
| **Cookies** | `Secure; HttpOnly; SameSite=Lax/Strict` |

**How to implement on AWS**: a **CloudFront Response Headers Policy** (managed `SecurityHeadersPolicy` or custom), defined in Terraform (`aws_cloudfront_response_headers_policy`), so headers apply at the edge for every response, including S3 origins that can't set headers. Verify with securityheaders.com or Mozilla Observatory.

## 7.3 How does TLS work? ACM certificate management, TLS 1.2 vs 1.3

**TLS handshake (simplified, 1.3)**
1. Client sends **ClientHello**: supported TLS versions, cipher suites, a key share, and SNI (hostname).
2. Server replies with **ServerHello**, its key share and its **certificate** (chain). The client validates the chain to a trusted CA, the hostname match, and expiry/revocation.
3. Both sides derive **shared session keys** (ephemeral Diffie-Hellman, giving forward secrecy).
4. Server proves possession of the private key (signs the handshake transcript); both send **Finished**.
5. Application data is encrypted with **symmetric** keys (AES-GCM/ChaCha20).

**TLS 1.2 vs 1.3**
| | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Handshake | 2 round trips | **1 round trip** (0-RTT optional resumption) |
| Ciphers | Many, including weak/legacy (RSA key exchange, CBC, SHA-1) | Only strong AEAD suites; **forward secrecy mandatory** |
| Features removed | n/a | Renegotiation, compression, static RSA, MD5/SHA-1 |
| Security / speed | Good if configured well | More secure and faster |

**AWS Certificate Manager (ACM)**
- Free **public certificates** for use with CloudFront, ALB, API Gateway; **automatic renewal** (DNS validation is preferred, since a CNAME record added once enables renewals).
- **CloudFront certificates must be in `us-east-1`**; ALB and API Gateway use the certificate in their own region.
- Private certificates via ACM Private CA.
- Manage as code (`aws_acm_certificate` + `aws_route53_record` for validation + `aws_acm_certificate_validation`), monitor expiry (ACM publishes `DaysToExpiry` and EventBridge events), and set a minimum TLS security policy on endpoints.
- Cert not renewing is usually due to a missing or deleted DNS validation record.

## 7.4 Secrets Manager vs SSM Parameter Store, and rotation

| | **Secrets Manager** | **SSM Parameter Store** |
|---|---|---|
| Purpose | Secrets (DB creds, API keys) | Config values and (secure) secrets |
| **Rotation** | **Built-in** automatic rotation (Lambda-based; native for RDS, Redshift, DocumentDB) | None built in (DIY with Lambda/EventBridge) |
| Cost | ~$0.40/secret/month + API calls | **Standard tier free**; Advanced paid |
| Size | Up to 64 KB | 4 KB standard / 8 KB advanced |
| Cross-account sharing | Yes, via resource policy | Limited (advanced tier with RAM sharing) |
| Multi-region replication | Yes | No |
| Encryption | KMS always | KMS for `SecureString` |
| Versioning | Staging labels (`AWSCURRENT`, `AWSPREVIOUS`) | Version history |

**Rule of thumb**: **Secrets Manager** for credentials that need **rotation, replication or cross-account sharing**; **Parameter Store** for non-secret config and low-cost simple secrets.

**Rotation approach (Secrets Manager)**
- Four-step Lambda: `createSecret` → `setSecret` (apply to the DB) → `testSecret` → `finishSecret` (swap staging labels).
- Applications must **fetch at runtime** (with short-lived caching, using the Secrets Manager caching library or Lambda extension), not bake values in, so rotation doesn't break them.
- For zero-downtime, use the **alternating-users** strategy so old credentials remain valid until the new ones are active.
- Prefer **IAM auth / short-lived credentials** where a service supports it, eliminating passwords entirely.

## 7.5 A credential was leaked in a Git repo. What do you do, step by step?

1. **Revoke and rotate immediately.** Assume it is compromised the moment it was pushed. Deactivate or delete the key (`aws iam update-access-key --status Inactive`), then create a replacement. *Do this first, before cleaning Git.*
2. **Assess the blast radius**: check **CloudTrail** (by access key ID) for use from unknown IPs or regions, unexpected resources (crypto-mining EC2, new IAM users/roles, S3 exfiltration), and GuardDuty findings. Also review any other secrets the key could read.
3. **Contain**: if misuse occurred, attach a deny-all inline policy to the principal, revoke active sessions, delete unauthorized resources and backdoors (new access keys, roles, Lambda functions, trust-policy changes).
4. **Remove from Git history** (secondary, since the secret is already burned): `git filter-repo` or BFG Repo-Cleaner, force-push, and have collaborators re-clone. Delete forks and caches, and contact the host (GitLab) to purge cached views. Remember that mirrors and clones may still hold it, so **rotation is the real fix**.
5. **Notify** security/management per policy; follow compliance and customer disclosure rules if data was exposed. AWS may also have contacted you (and may have applied a quarantine policy).
6. **Postmortem and prevention**
   - **Pre-commit hooks** (gitleaks, detect-secrets) and **GitLab Secret Detection** with push rules.
   - Move to **OIDC/short-lived credentials** and secret managers.
   - Developer training, and least-privilege so a leaked key has limited impact.
   - Alerts for key creation and use from unusual locations.

## 7.6 How do you enforce IAM least privilege at scale?

- **Eliminate long-lived users**: IAM Identity Center (SSO) for humans and roles/OIDC for workloads.
- **Guardrails with SCPs**: deny dangerous actions org-wide (disable CloudTrail, leave org, unapproved regions, create access keys).
- **Permission boundaries** for delegated role creation, so teams can create roles but never exceed an approved ceiling.
- **IAM Access Analyzer**:
  - *External access* findings (public or cross-account resources).
  - *Unused access* findings (unused roles, keys, permissions).
  - *Policy generation* from CloudTrail, to right-size policies.
  - *Policy validation/checks* in CI (`aws accessanalyzer validate-policy`, custom policy checks) so over-broad policies fail the pipeline.
- **IaC review and policy-as-code**: all IAM defined in Terraform and reviewed in MRs; checkov/OPA rules to ban `Action: "*"` / `Resource: "*"` patterns.
- **Standard reusable role modules** (read-only, deployer, break-glass) so teams don't invent policies.
- **Continuous review**: CloudTrail/Athena queries, IAM credential report, "last accessed" data, and periodic access recertification.
- **Conditions and tags (ABAC)** to scale permissions without constantly editing policies.
- **Detection**: alerts on privilege escalation paths (`iam:PassRole`, `iam:CreatePolicyVersion`, `sts:AssumeRole` anomalies).

## 7.7 How do you support compliance?

- **Frameworks**: map controls to the relevant standard (CIS AWS Foundations, SOC 2, ISO 27001, PCI-DSS, HIPAA, GDPR) and use **AWS Audit Manager** and **Security Hub standards** to track.
- **Detective controls**
  - **AWS Config** rules and conformance packs (encryption on, no public S3, required tags, MFA on root), with auto-remediation where safe.
  - **Security Hub** aggregates findings (GuardDuty, Inspector, Macie, Config) across accounts in a delegated admin account.
  - **GuardDuty** threat detection; **Inspector** for EC2/ECR/Lambda vulnerabilities.
- **Preventive controls**: SCPs, IAM boundaries, policy-as-code in CI, hardened base images/AMIs, and encryption by default.
- **Audit logging**: org-wide **CloudTrail** (management + critical data events) with log file validation, to an immutable (Object Lock) bucket in the Log Archive account; VPC Flow Logs; WAF and CloudFront logs; retention per policy.
- **Evidence and change management**: everything as code in Git with MR approvals gives an automatic audit trail (who changed what, who approved).
- **Vulnerability management**: scan, SLA-based remediation, and reporting.
- **Operations**: access reviews, key rotation, backup/restore and DR testing, incident-response runbooks, and documented, regularly reviewed policies.

---

# 8. Scenario and Design Questions

## 8.1 Design a full stack for a static site plus API on AWS with Terraform and GitLab CI

**Architecture**
```
Route53 ──► CloudFront (WAF, ACM cert, response-headers policy)
              ├─ default behavior ──► S3 (private, OAC)        [static site]
              └─ /api/*            ──► API Gateway ─► Lambda ─► DynamoDB/RDS
CloudWatch + X-Ray + alarms ─► SNS/PagerDuty ;  Secrets Manager / SSM for config
```

**Environments**: separate AWS accounts for dev, stage and prod, each with its own state; the same modules with different variables.

**Terraform layout**: reusable modules (`static-site`, `cloudfront`, `lambda-api`, `waf`, `monitoring`), `live/<env>` stacks, an S3 backend with encryption and locking.

**Pipeline (GitLab)**
1. **MR**: fmt, validate, tflint, checkov, unit tests, `terraform plan` posted to the MR, SAST and dependency scans.
2. **Merge to main → dev**: auto plan and apply, deploy Lambda (zip or container image), build the frontend, `aws s3 sync` with correct cache headers, CloudFront invalidation for `index.html`, smoke tests.
3. **Stage**: auto promote, integration and E2E tests.
4. **Prod**: **manual approval**, apply the reviewed plan, deploy, run a canary and smoke test.
- Auth via **OIDC** with a role per environment, restricted to the protected branch.

**Deployment and rollback**
- Frontend: hashed assets plus a versioned S3 prefix, or S3 versioning to restore the previous `index.html`; roll back by redeploying the previous Git tag.
- Lambda: **versions and aliases** with **weighted/canary traffic shifting** (CodeDeploy or alias routing) and auto-rollback on CloudWatch alarms.
- Infrastructure: revert the Git commit and re-apply; state versioning as a safety net.
- Use **backwards-compatible** API/DB changes (expand/contract) so rollbacks are safe.

**Monitoring**: golden-signal dashboards, alarms (5xx, latency p99, Lambda errors and throttles, WAF blocks), X-Ray tracing, structured logs with retention, synthetic canaries, and SLOs with burn-rate alerts.

**Security**: WAF managed rules and rate limiting, private S3 via OAC, TLS 1.2+ with ACM, security headers, least-privilege per-function IAM roles, secrets in Secrets Manager, KMS encryption, GuardDuty and Config, and org SCP guardrails.

**Cost and ops**: tags, budgets, log retention, and runbooks.

## 8.2 Your Terraform pipeline applied a change that broke production. How do you respond and prevent a repeat?

**Respond**
1. **Declare the incident**, assign an incident commander and communicate (stakeholders, status page).
2. **Stop the bleeding**: freeze further applies (disable the pipeline/`resource_group`), then **mitigate fast**. Usually that means **revert the commit** and apply the previous known-good config, or manually restore the affected resource if that's faster, then reconcile code and state afterward.
3. **Verify recovery** with metrics, health checks and smoke tests.
4. **Reconcile**: ensure code, state and reality match (`plan` shows no diff); fix any drift you introduced.
5. **Blameless postmortem**: what changed, why the plan review didn't catch it, why detection or mitigation took the time it did.

**Prevent**
- **Better plan review**: highlight destructive changes (`destroy`/`replace`) with automated checks that fail the pipeline unless explicitly approved.
- **Policy-as-code** (OPA) and `lifecycle { prevent_destroy = true }` on critical resources (state buckets, databases, DNS zones).
- **Promote through environments**: dev → stage → prod with the same plan; test in a prod-like stage.
- **Smaller changes** and **targeted state splits** to limit blast radius.
- **Apply the reviewed plan artifact**, with required approvals for prod.
- **Post-deploy verification** (smoke tests, canary) with **automatic rollback**.
- Use `create_before_destroy` and blue/green patterns for risky replacements, and keep state versioned and backed up.
- Add the incident's failure mode as a **test or check** so it can't recur.

## 8.3 You inherit an AWS account with no IaC and click-ops resources. How do you bring it under Terraform safely?

1. **Discover and inventory**: AWS Config / Resource Explorer, the Tag Editor, Cost Explorer (to find what's costing money), and CloudTrail. Identify **owners**, criticality and dependencies. Don't touch anything yet.
2. **Set up foundations**: remote state backend, CI/CD pipeline, OIDC roles, standards (naming, tags), and a module library. Add **read-only** guardrails first.
3. **Prioritize**: start with low-risk, high-value or stateless layers (IAM roles, S3, DNS, security groups); leave fragile or stateful production databases for later and treat them with extra care.
4. **Import, don't recreate**:
   - Write the Terraform config for the existing resource, then use **`import` blocks**.
   - Tools: **`terraform plan -generate-config-out=generated.tf`** (Terraform 1.5+) to scaffold config, Terraformer, or `aws2tf`.
   - Iterate until **`terraform plan` shows no changes**. A clean plan proves the code matches reality.
5. **Add `prevent_destroy` and `ignore_changes`** on sensitive resources during transition, to avoid accidents.
6. **Lock down the console gradually**: once a resource group is managed, restrict manual edits (read-only for humans, with break-glass access), and run scheduled drift detection.
7. **Refactor into modules** after everything is imported and stable (use `moved` blocks to avoid recreation).
8. **Document, communicate and train** the team; migrate in small increments and track progress.
- Don't try to do it all in one big bang. Treat it as a phased program.

## 8.4 Roll out a new IAM or SCP guardrail across 30 accounts without breaking teams

1. **Define the policy and intent** with security and stakeholders, with a clear threat or compliance reason.
2. **Measure impact first (no enforcement)**:
   - Query **CloudTrail** (Athena) for existing usage of the actions you plan to deny.
   - Use **IAM Access Analyzer** and **Config** to see who would be affected.
   - For SCPs, there is no native "audit mode", so use detective controls (Config rules/EventBridge) or CloudTrail analysis to simulate.
3. **Pilot on a Sandbox OU** and then a low-risk **dev OU**; monitor for `AccessDenied` events (CloudTrail alarm on `errorCode=AccessDenied` from the SCP).
4. **Communicate early**: announce the change, timeline, rationale, exceptions process and who to contact. Give teams time to remediate.
5. **Roll out progressively**: sandbox → dev → stage → prod OUs (or a canary subset of accounts), validating at each ring. Attach SCPs at the **OU level via Terraform** (reviewed in MRs) so it's versioned and reversible.
6. **Design for safety**:
   - Use **conditions to exempt** break-glass and automation roles (`ArnNotLike` on `aws:PrincipalArn`).
   - Prefer targeted **Deny** statements over complex allow-lists (the Allow-list "FullAWSAccess" model is simpler to maintain).
   - Mind SCP **size limits** (5,120 characters) and the quota of SCPs per target.
7. **Have a rollback plan**: detaching the SCP is immediate; keep the previous version in Git.
8. **Monitor after rollout**, handle exception requests through a documented process, and review periodically.

## 8.5 Developers complain deployments take 40 minutes. How do you diagnose and improve?

**Diagnose (measure before optimizing)**
- Break the pipeline into stages and find the **critical path** (GitLab pipeline graph/analytics, job durations; also check **queue time**, since waiting for a runner can be a big part).
- Typical culprits: slow tests, repeated dependency installs, building Docker images with no cache, serial stages, slow `terraform plan` on a giant state, long manual approvals, big artifacts, and undersized runners.

**Improve (highest-impact first)**
1. **Parallelize and use `needs:`** so independent jobs overlap.
2. **Caching**: dependency caches, Docker/BuildKit layer cache, Terraform provider plugin cache (`TF_PLUGIN_CACHE_DIR`).
3. **Prebuilt CI images** with tools installed; use smaller images.
4. **Split tests**: run fast unit tests first, shard long suites, and move slow E2E to post-merge or nightly.
5. **Run only what changed** (`rules: changes`), and split a monolithic Terraform state into smaller stacks so plans take seconds rather than minutes.
6. **More/faster runners**: autoscaling, spot instances, to eliminate queueing.
7. **Optimize the deploy step itself**: `aws s3 sync` with parallelism, targeted invalidations, Lambda deploys by alias, and blue/green or canary instead of slow all-at-once.
8. **Cancel redundant pipelines** (`interruptible: true`, auto-cancel).
9. **Track metrics** (lead time, pipeline duration, queue time), set a target (for example, under 10 minutes), and share the before and after results with the developers.

---

# 9. Behavioral Questions

Use the **STAR** format: **S**ituation → **T**ask → **A**ction → **R**esult. Keep each story to about 2 minutes, with numbers.

## 9.1 Tell me about a time you pushed back on a risky change

**What they're testing**: judgment, courage, collaboration, and risk awareness.

**Structure**
- *Situation*: a risky change was proposed (a Friday prod deploy, skipping approval, a broad IAM policy, an untested migration).
- *Action*: explain the **specific risk with data**, propose an **alternative** (staged rollout, feature flag, test in stage, deploy Monday with rollback plan), and keep the tone collaborative, aimed at helping deliver safely rather than blocking.
- *Result*: what happened (an issue avoided or caught early, or a compromise reached) and what you learned or what process improved.

*Example:* "A team wanted to apply a Terraform change replacing a production RDS instance to hit a deadline. The plan showed a `replace`. I showed that it would cause ~20 minutes of downtime and data risk, proposed a snapshot-based blue/green migration in a maintenance window, and added `prevent_destroy`. We shipped two days later with zero downtime, and I added a pipeline check that flags destructive plans."

## 9.2 How do you balance speed and security with development teams?

- **Treat security as an enabler**: build "paved roads" (secure-by-default templates, modules and pipelines) so the secure path is the easy path.
- **Automate checks in CI** (fast, with clear feedback) rather than manual gates; block only on high-severity, fixable issues; track the rest.
- **Risk-based decisions**: apply stricter controls to prod and sensitive data, and lighter ones to experiments.
- **Collaborate early**: involve developers in threat modeling and design, explain the "why", and provide a quick exception process with an expiry.
- **Measure both**: lead time and deployment frequency *and* vulnerability remediation time; show that they can improve together.

## 9.3 Describe a time you automated something that saved significant time

**Structure**: the manual pain (frequency × minutes × people) → what you built (a Terraform module, a pipeline template, a Python script, self-service tooling) → measurable result.

*Example:* "Provisioning a new environment took ~2 days of manual work and was error-prone. I built a Terraform module and a GitLab template that created the full stack (S3, CloudFront, API, monitoring) from one MR. Provisioning dropped to ~20 minutes, config drift incidents fell to zero for those environments, and about 8 teams adopted it, saving roughly X engineer-hours per month." **Always quantify** (time saved, cost, error reduction, adoption).

## 9.4 How do you document and hand over knowledge?

- **Docs live with the code**: READMEs generated with `terraform-docs`, architecture diagrams (diagrams-as-code), and ADRs (Architecture Decision Records) explaining *why* decisions were made.
- **Runbooks** for common operations and each alert (symptoms → diagnosis → fix → escalation), kept in a searchable wiki.
- **Postmortems** captured and shared; lessons turned into automation or docs.
- **Onboarding guide** and "first-week" tasks for new teammates.
- **Active transfer**: pair on tasks, shadow and reverse-shadow on-call, brown-bag sessions, recorded walkthroughs.
- **Review regularly**: docs go stale, so assign owners and check them in post-incident reviews. Avoid single points of knowledge.

## 9.5 How do you handle being on call and prioritize multiple incidents?

- **Be prepared**: know the runbooks, have access and tooling verified before the shift, and use a clear escalation path and a **sustainable rotation** (follow-the-sun, secondary on-call, compensation or time off).
- **Triage by impact**: user-facing, revenue and security impact first. Use severity levels (SEV1–SEV4).
- **Mitigate before you root-cause**: restore service first (rollback, failover, scale), then investigate.
- **Multiple incidents**: handle the highest-severity one, **delegate or escalate** the others (call in the secondary), keep one **incident commander**, and communicate status regularly. Don't let one person debug three things at once.
- **Communicate clearly**: a single channel, timestamps, and frequent updates to stakeholders.
- **Afterwards**: blameless postmortem, fix the alerts and automation that caused toil, and track on-call load, aiming to reduce pages over time.

---

# 10. Final Preparation Tips

- **Prepare 2 or 3 real stories with numbers**: cost saved, deploy time cut, incidents reduced, MTTR improved (STAR format).
- **Expect follow-ups**: for every technology you mention, be ready for "why did you choose that?", "what are the trade-offs?" and "what would you do differently?"
- **Know your own resume cold.** Anything listed (Terraform modules, CloudFront, WAF) can be probed deeply.
- **Hands-on practice**: write a small Terraform module (S3 + CloudFront + OAC), a `.gitlab-ci.yml` with plan/apply and OIDC, a multi-stage Dockerfile, and a `boto3` script. Time yourself.
- **Think aloud** during troubleshooting questions: state hypotheses, check the cheapest/most likely causes first, and describe how you'd verify.
- **Be honest** about gaps: say what you know, how you'd find out, and what related experience you have.
- **Ask good questions** at the end: on-call model, incident process, IaC maturity, how teams consume platform modules, security posture, and growth.
