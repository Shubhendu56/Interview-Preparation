# GitOps Complete End-to-End Hands-On Guide
## Beginner to Advanced with Architecture, Workflow, Concepts, Interview Q&A, Failure Scenarios and Production Best Practices

---

# Table of Contents

1. What is GitOps?
2. Why GitOps?
3. Problems with Traditional CI/CD
4. Core GitOps Principles
5. GitOps Architecture
6. End-to-End Flow Diagram
7. Step-by-Step Detailed Workflow
8. Components Involved
9. Repository Structure
10. CI Pipeline Flow
11. GitOps Deployment Flow
12. ArgoCD Deep Dive
13. Kubernetes Objects Used in GitOps
14. Multi-Environment Strategy
15. Drift Detection & Self-Healing
16. Rollback Strategy
17. Image Automation
18. Security Best Practices
19. Monitoring & Alerting
20. Hands-On Implementation
21. Failure Scenarios
22. Complete Interview Questions & Answers
23. GitOps Cheat Sheet

---

# 1. What is GitOps?

GitOps is an operational framework that uses Git as the Single Source of Truth (SSOT) for both application and infrastructure deployments.

In GitOps:

- Git stores the desired state.
- Kubernetes stores the current state.
- ArgoCD continuously compares both.
- If differences exist, ArgoCD synchronizes the cluster.

Simply put:

```text
Git says what SHOULD exist
Kubernetes shows what DOES exist

ArgoCD continuously matches them
```

---

# 2. Why GitOps?

Before GitOps, deployments were mostly manual.

Example:

```bash
kubectl apply -f deployment.yaml
```

Problems:

- No audit trail
- No rollback visibility
- Human errors
- Outdated configurations
- Configuration drift

GitOps solves these problems through automation.

Benefits:

✅ Version Control

✅ Auditability

✅ Security

✅ Automated Deployments

✅ Easy Rollbacks

✅ Compliance Tracking

✅ Self-Healing

✅ Environment Consistency

---

# 3. Problems with Traditional CI/CD

Traditional Deployment:

```text
Developer
    │
    ▼
 Jenkins
    │
 kubectl apply
    │
    ▼
 Kubernetes
```

## Problems

### Problem 1: Cluster Credentials in CI

Jenkins needs direct cluster access.

Risk:

```text
Credential Leak
=
Cluster Compromise
```

---

### Problem 2: Manual Changes

Engineers often execute:

```bash
kubectl edit deployment nginx
```

Git is unaware.

---

### Problem 3: Configuration Drift

Git:

```yaml
replicas: 3
```

Cluster:

```yaml
replicas: 10
```

Mismatch occurs.

---

# 4. Core GitOps Principles

---

## Principle 1: Declarative Configuration

Instead of commands:

```bash
kubectl scale deployment nginx --replicas=5
```

Use:

```yaml
replicas: 5
```

Everything is defined declaratively.

---

## Principle 2: Git is the Source of Truth

Git contains:

- Kubernetes manifests
- Helm charts
- Configurations
- Infrastructure definitions

---

## Principle 3: Version Controlled

Every change is tracked.

Example:

```text
Commit
Author
Timestamp
Reason
```

Everything becomes auditable.

---

## Principle 4: Automated Reconciliation

Tool continuously compares:

```text
Desired State
vs
Actual State
```

and fixes differences.

---

# 5. GitOps Architecture

```text
┌──────────────────────┐
│ Developer            │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ GitLab Repository    │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Jenkins Pipeline     │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ SonarQube Scan       │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Docker Build         │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ ECR / ACR / GCR      │
└──────────┬───────────┘
           │
Update Manifest
           │
           ▼
┌──────────────────────┐
│ GitOps Repository    │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ ArgoCD               │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Kubernetes Cluster   │
└──────────────────────┘
```

---

# 6. Complete End-to-End GitOps Flow

```text
Developer
    │
    ▼
Source Code Commit
    │
    ▼
GitLab
    │
Webhook
    ▼
Jenkins
    │
Build & Test
    ▼
SonarQube
    │
Quality Gate
    ▼
Docker Build
    │
    ▼
Container Registry
(ECR/ACR/GCR)
    │
Update Image Tag
    ▼
GitOps Repository
    │
    ▼
ArgoCD
    │
Sync
    ▼
Kubernetes
    │
    ▼
Application Running
```

---

# 7. Detailed Step-by-Step Workflow

---

# STEP 1: Developer Writes Code

Developer creates:

```java
Controller
Service
API
Logic
```

Example:

```text
Feature Development
Bug Fix
Enhancement
```

Goal:

Create application functionality.

---

# STEP 2: Code Push To GitLab

Developer executes:

```bash
git add .
git commit -m "Payment feature"
git push origin main
```

What happens?

GitLab stores:

- Source Code
- History
- Branches
- Tags

Benefits:

- Version tracking
- Collaboration
- Backup

---

# STEP 3: Webhook Triggers Jenkins

GitLab sends event:

```text
Push Event
```

to Jenkins.

Example:

```text
New Commit Detected
```

Pipeline starts automatically.

No manual intervention needed.

---

# STEP 4: Jenkins Pipeline Starts

Purpose:

Automate CI process.

Pipeline stages:

```text
Checkout
Build
Test
Scan
Package
Deploy
```

Jenkins acts as CI engine.

---

# STEP 5: Build Stage

For Maven:

```bash
mvn clean package
```

Output:

```text
app.jar
```

Purpose:

Compile source code.

---

# STEP 6: Unit Testing

Example:

```bash
mvn test
```

Checks:

- Method functionality
- Business logic
- Calculations

Purpose:

Catch bugs early.

---

# STEP 7: SonarQube Analysis

Command:

```bash
mvn sonar:sonar
```

SonarQube checks:

### Bugs

Potential logical issues.

### Vulnerabilities

Security weaknesses.

### Code Smells

Poor coding practices.

### Duplications

Repeated code blocks.

### Maintainability

Future code supportability.

---

# STEP 8: Quality Gate Evaluation

Example Rules:

```text
Coverage > 80%
No Critical Vulnerabilities
No Blocker Issues
```

If Passed:

```text
Continue Pipeline
```

If Failed:

```text
Stop Pipeline
```

Deployment blocked.

---

# STEP 9: Docker Image Build

Docker packages application.

Example:

```bash
docker build -t payment:v1 .
```

Output:

```text
Container Image
```

Benefits:

- Portable
- Consistent
- Reproducible

---

# STEP 10: Push Image To Registry

Example:

```bash
docker push aws_account.ecr.amazonaws.com/payment:v1
```

Registry Examples:

- AWS ECR
- Azure ACR
- DockerHub
- GCR

Purpose:

Store images centrally.

---

# STEP 11: Update GitOps Manifest

Previous:

```yaml
image: payment:v1
```

New:

```yaml
image: payment:v2
```

Jenkins updates deployment manifest.

---

# STEP 12: Commit To GitOps Repository

Example:

```bash
git commit -m "Updated image tag v2"
git push
```

Important:

Actual deployment is still NOT done.

Only desired state updated.

---

# STEP 13: ArgoCD Detects Change

ArgoCD continuously polls Git.

Comparison:

```text
Git = v2

Cluster = v1
```

Status:

```text
OutOfSync
```

---

# STEP 14: ArgoCD Synchronization

ArgoCD performs:

```bash
kubectl apply
```

internally.

Cluster updated.

---

# STEP 15: Kubernetes Rolling Update

Before:

```text
Pod1 v1
Pod2 v1
Pod3 v1
```

After:

```text
Pod1 v2
Pod2 v2
Pod3 v2
```

Zero downtime deployment.

---

# STEP 16: Application Available

Users access:

```text
Ingress
LoadBalancer
API Gateway
```

Latest version becomes available.

---

# 8. What ArgoCD Does Internally

1. Reads Git Repository
2. Reads Kubernetes State
3. Compares Both States
4. Detects Drift
5. Syncs Differences
6. Self-Heals Manual Changes

---

# 9. Drift Detection Example

Engineer changes:

```bash
kubectl scale deployment app --replicas=20
```

Git:

```yaml
replicas: 3
```

Cluster:

```yaml
replicas: 20
```

ArgoCD:

```text
OUT OF SYNC
```

Auto Fix:

```yaml
replicas: 3
```

Restored.

---

# 10. Self-Healing

If Pod deleted:

```bash
kubectl delete pod app123
```

Kubernetes recreates pod.

If Deployment modified manually:

```bash
kubectl edit deployment
```

ArgoCD reverts changes.

---

# 11. Rollback Process

Suppose release fails.

Current:

```text
v3
```

Need rollback:

```text
v2
```

Execute:

```bash
git revert
git push
```

ArgoCD redeploys v2.

No manual deployment needed.

---

# 12. Multi-Environment GitOps

```text
gitops-repo

├── dev
├── qa
├── uat
└── prod
```

Benefits:

- Environment Isolation
- Controlled Promotions
- Easier Testing

---

# 13. Monitoring Flow

```text
Application
     │
     ▼
Prometheus
     │
     ▼
Grafana
```

Metrics:

- CPU
- Memory
- Disk
- Requests
- Errors
- Latency

---

# 14. GitOps Security

Never store:

```text
Passwords
Tokens
Keys
Secrets
```

inside Git.

Use:

- Vault
- AWS Secrets Manager
- Azure Key Vault
- External Secrets Operator

---

# 15. Production Best Practices

✅ Separate GitOps Repo

✅ Branch Protection

✅ Pull Requests

✅ Signed Commits

✅ RBAC

✅ Auto Sync

✅ Self Heal

✅ Image Scanning

✅ Monitoring

✅ Backup Strategy

✅ Disaster Recovery

---

# GitOps One-Line Interview Flow

```text
Developer → GitLab → Jenkins → Build → Test → SonarQube → Docker Build → Container Registry → GitOps Repository → ArgoCD → Kubernetes → Prometheus → Grafana
```

---

# Most Important Interview Question

## Explain End-to-End GitOps Flow

### Answer

A developer pushes code to GitLab. Jenkins is triggered via webhook and performs build, testing, SonarQube analysis, and Docker image creation. The image is pushed to a container registry such as AWS ECR. Jenkins then updates the image tag inside the GitOps repository and commits the change. ArgoCD continuously monitors the GitOps repository, detects the manifest change, compares it with the cluster state, and synchronizes Kubernetes to the desired state. Kubernetes performs a rolling deployment, and monitoring tools like Prometheus and Grafana track application health and performance. This entire model ensures automated, secure, auditable, and declarative deployments.

## What is GitOps?

## Answer

GitOps is a modern operational and deployment framework that uses **Git as the single source of truth** for both infrastructure and application configurations. All deployment manifests, Kubernetes configurations, and infrastructure definitions are stored and version-controlled in a Git repository.

Any change to the infrastructure or application is made through a Git commit, and a GitOps tool such as **ArgoCD** continuously monitors the repository and automatically synchronizes those changes to the target Kubernetes cluster.

---

## How GitOps Works

```text
Developer
    ↓
Git Commit
    ↓
Git Repository (Single Source of Truth)
    ↓
ArgoCD Detects Changes
    ↓
Synchronizes Desired State
    ↓
Kubernetes Cluster (EKS)
```

### Example Workflow

1. Developer updates Kubernetes deployment YAML.

```yaml
spec:
  replicas: 3
```

2. Changes are committed and pushed to Git.

```bash
git add .
git commit -m "Update replicas to 3"
git push origin main
```

3. ArgoCD detects the change.

4. ArgoCD automatically applies the new configuration to the Kubernetes cluster.

---

## Key Principles of GitOps

### 1. Git as Single Source of Truth

All configurations are stored in Git:

- Kubernetes manifests
- Infrastructure definitions
- Helm charts
- Application configurations

### 2. Declarative Configuration

Instead of manually making changes, you define the desired state.

Example:

```yaml
replicas: 3
```

Kubernetes and ArgoCD ensure the cluster matches this state.

### 3. Automated Reconciliation

ArgoCD continuously compares:

```text
Desired State (Git)
        =
Actual State (Cluster)
```

If differences exist, ArgoCD synchronizes the cluster automatically.

### 4. Version Control and Auditing

Every change is tracked:

- Who changed it
- When it was changed
- Why it was changed
- How to rollback

---

## What is Configuration Drift?

Configuration drift happens when someone manually modifies the Kubernetes cluster.

Example:

Git Repository:

```yaml
replicas: 3
```

Manual Change:

```bash
kubectl scale deployment app --replicas=5
```

Current State:

```text
Git Repository = 3
Cluster = 5
```

ArgoCD detects this drift and automatically restores the cluster to the desired state of 3 replicas.

---

## Benefits of GitOps

### Faster Deployments
Deployment changes happen automatically after Git commits.

### Improved Security
Developers do not require direct access to production clusters.

### Easy Rollback
Rollback can be performed using Git.

```bash
git revert <commit-id>
git push
```

### Auditability
Every change is recorded in Git history.

### Self-Healing
ArgoCD automatically corrects configuration drift.

### Consistency
Development, testing, and production environments remain aligned.

---

## Traditional Deployment vs GitOps

### Traditional Approach

```text
Developer
    ↓
Jenkins
    ↓
kubectl apply
    ↓
Kubernetes Cluster
```

Challenges:
- Manual intervention
- Difficult auditing
- Configuration drift

### GitOps Approach

```text
Developer
    ↓
Git Repository
    ↓
ArgoCD
    ↓
Kubernetes Cluster
```

Advantages:
- Automated deployments
- Version controlled
- Secure
- Self-healing

---

## Popular GitOps Tools

- ArgoCD
- FluxCD
- Jenkins X

---

# Interviewer's Follow-up Question

## Why is ArgoCD considered a GitOps tool?

### Answer

ArgoCD is considered a GitOps tool because it continuously monitors Git repositories that contain Kubernetes manifests and automatically synchronizes the desired state stored in Git with the actual state running in the Kubernetes cluster. It also provides drift detection, self-healing, rollback capabilities, and automated deployments.

---

# Short Interview Answer (2 Minutes)

GitOps is a deployment methodology where Git acts as the single source of truth for application and infrastructure configurations. All changes are made through Git commits, and tools like ArgoCD continuously monitor the repository and synchronize the desired state to Kubernetes clusters. GitOps provides version control, automated deployments, rollback capability, auditability, enhanced security, and self-healing through automatic correction of configuration drift. In enterprise environments, GitOps is commonly implemented using ArgoCD with Kubernetes platforms such as Amazon EKS.

---

# One-Line Interview Answer

**GitOps is a framework that uses Git as the single source of truth for infrastructure and application deployments, enabling automated, version-controlled, auditable, and self-healing deployments through tools like ArgoCD.**

# GitOps Interview Cheat Sheet (1 Page)

## Definition
**GitOps** is a deployment methodology where **Git acts as the Single Source of Truth** for infrastructure and application configurations. Tools like **ArgoCD** automatically synchronize Kubernetes clusters with the desired state stored in Git.

---

## Core Principle

```text
Git Repository = Desired State
Kubernetes Cluster = Actual State

ArgoCD continuously compares both states.
```

If differences are found, ArgoCD automatically fixes them.

---

## GitOps Workflow

```text
Developer
    ↓
Git Commit
    ↓
Git Repository
    ↓
ArgoCD
    ↓
Kubernetes (EKS)
```

### Example

```bash
git add .
git commit -m "Update image version"
git push
```

ArgoCD detects the change and deploys automatically.

---

## Key GitOps Principles

### 1. Git as Single Source of Truth
Stores:
- Kubernetes Manifests
- Helm Charts
- Infrastructure Configurations
- Application Configurations

### 2. Declarative Configuration

```yaml
replicas: 3
```

Define **what you want**, not how to do it.

### 3. Automated Reconciliation

```text
Desired State (Git)
        vs
Actual State (Cluster)
```

ArgoCD continuously synchronizes both.

### 4. Version Controlled

Benefits:
- Audit Trail
- Change History
- Easy Rollback
- Compliance

---

## What is Configuration Drift?

Git:

```yaml
replicas: 3
```

Someone manually runs:

```bash
kubectl scale deployment app --replicas=5
```

Result:

```text
Git = 3
Cluster = 5
```

ArgoCD detects the drift and restores replicas to 3.

---

## Push vs Pull Model

### Push Model (Traditional)

```text
Jenkins
   ↓
Kubernetes
```

### Pull Model (GitOps)

```text
Git Repository
   ↓
ArgoCD
   ↓
Kubernetes
```

✅ More Secure  
✅ Better Auditability  
✅ Self-Healing

---

## Benefits of GitOps

✅ Automated Deployments

✅ Version Control

✅ Easy Rollbacks

✅ Enhanced Security

✅ Auditability

✅ Self-Healing

✅ Environment Consistency

✅ Reduced Manual Errors

---

## Popular GitOps Tools

| Tool | Usage |
|--------|--------|
| ArgoCD | Most Popular GitOps Tool |
| FluxCD | Lightweight GitOps |
| Jenkins X | CI/CD + GitOps |

---

## ArgoCD Features

- Automated Sync
- Self-Healing
- Drift Detection
- Rollbacks
- RBAC
- Multi-Cluster Management

---

## Interview Question

### Q: Why is ArgoCD a GitOps Tool?

**Answer:**

ArgoCD continuously monitors Git repositories containing Kubernetes manifests and automatically synchronizes the desired state stored in Git with the actual state running in Kubernetes. It provides automated deployments, drift detection, self-healing, rollback capabilities, and auditability, making it a core GitOps tool.

---

## Real-World DevOps Flow

```text
Developer
    ↓
GitLab
    ↓
Jenkins Build
    ↓
SonarQube
    ↓
Docker Build
    ↓
ECR
    ↓
Git Manifest Update
    ↓
ArgoCD
    ↓
Amazon EKS
    ↓
Prometheus
    ↓
Grafana
```

---

## 30-Second Interview Answer

**GitOps is a deployment approach where Git serves as the single source of truth for application and infrastructure configurations. Changes are made through Git commits, and tools like ArgoCD automatically synchronize those changes to Kubernetes clusters. GitOps provides version control, automated deployments, rollback capability, auditability, security, and self-healing through drift detection and reconciliation.**

# GitOps with ArgoCD - Detailed Interview Guide

# Q1. What is GitOps?

GitOps is an operational framework that uses Git as the **single source of truth** for both infrastructure and application deployments.

In traditional deployment models, engineers directly execute commands such as:

```bash
kubectl apply -f deployment.yaml
```

or

```bash
helm upgrade app .
```

This creates risks because changes can happen outside version control, making it difficult to track who changed what and when.

GitOps solves this problem by ensuring that every desired change is first committed to Git.

A GitOps controller such as ArgoCD continuously monitors the Git repository and compares the desired state stored in Git with the actual state running inside Kubernetes.

If differences exist, ArgoCD automatically reconciles them.

---

## Core Principle

```text
Git Repository
      ↓
Desired State
      ↓
ArgoCD
      ↓
Kubernetes Cluster
```

Git contains:

- Kubernetes manifests
- Helm charts
- Kustomize configurations
- Application definitions

ArgoCD continuously ensures that the cluster matches Git.

---

## Benefits of GitOps

### Auditability

Every change is recorded as a Git commit.

You can always answer:

- Who changed it?
- When was it changed?
- Why was it changed?

### Version Control

Infrastructure changes are managed exactly like application code.

### Easy Rollback

Reverting a deployment is often as simple as reverting a Git commit.

### Security

Cluster credentials are not required inside the CI pipeline.

### Consistency

Prevents configuration drift between environments.

---

## Interview Answer

> GitOps is a deployment methodology where Git acts as the single source of truth for infrastructure and application configuration. Tools like ArgoCD continuously compare the desired state in Git with the live Kubernetes cluster and automatically reconcile differences, providing auditing, rollback capabilities, and improved security.

---

# Q2. Push vs Pull Deployment

Deployment models are generally categorized as either Push or Pull.

---

## Push-Based Deployment

In push-based deployments, the CI/CD system directly deploys to Kubernetes.

Example:

```text
GitLab CI
     ↓
kubectl apply
     ↓
Kubernetes
```

The CI pipeline requires:

- Kubernetes access
- Cluster credentials
- Deployment permissions

Typical tools:

- Jenkins
- GitLab CI
- GitHub Actions

---

### Advantages

- Simple architecture
- Fast deployment execution
- Easy to understand

### Disadvantages

- CI system becomes highly privileged
- Credential management is difficult
- Security risks increase

---

## Pull-Based Deployment

In pull-based deployments, the cluster pulls changes from Git.

Example:

```text
Git Repository
      ↓
ArgoCD
      ↓
Kubernetes Cluster
```

ArgoCD monitors the repository and deploys changes independently.

The CI pipeline simply updates Git.

It never talks directly to Kubernetes.

---

### Advantages

#### Improved Security

CI does not need cluster access.

#### Better Auditability

Every change originates from Git.

#### Easier Credential Management

Only ArgoCD requires Kubernetes permissions.

#### Natural Rollback

Git history becomes deployment history.

---

### Disadvantages

- Slightly more components
- Requires ArgoCD management

---

## Interview Answer

> In a push model, CI/CD tools directly deploy to Kubernetes and therefore require cluster credentials. In a pull model, tools such as ArgoCD watch Git repositories and pull changes into the cluster. Pull-based deployments are generally more secure because CI systems do not require direct access to production clusters.

---

# Q3. Sync Status vs Health Status

One of the most common ArgoCD interview questions.

Many engineers confuse these two concepts.

---

## Sync Status

Sync status compares:

```text
Git Desired State
        vs
Cluster Current State
```

It answers:

> Does the cluster match Git?

---

### Synced

Cluster configuration exactly matches Git.

Example:

```text
Git image = v1.2

Cluster image = v1.2
```

Status:

```text
Synced
```

---

### OutOfSync

Cluster differs from Git.

Example:

```text
Git image = v1.3

Cluster image = v1.2
```

Status:

```text
OutOfSync
```

---

## Health Status

Health evaluates whether resources are actually functioning.

It answers:

> Is the application healthy?

---

### Healthy

Pods are running correctly.

Deployments are available.

Services are working.

---

### Progressing

Deployment is still occurring.

Pods may still be starting.

---

### Degraded

Resources exist but are malfunctioning.

Examples:

- CrashLoopBackOff
- Failed readiness probes
- Image pull failures
- Missing configuration

---

## Example

```text
Sync Status   : Synced
Health Status : Degraded
```

Meaning:

ArgoCD successfully deployed the manifests, but the application itself is unhealthy.

---

## Interview Answer

> Sync status indicates whether the live cluster configuration matches Git. Health status indicates whether the deployed resources are operating correctly. An application can be Synced but still be Degraded if the manifests were successfully applied but the workload is failing.

---

# Q4. What Do Self-Heal and Prune Do?

These are two powerful ArgoCD automation features.

---

## Self-Heal

Self-heal continuously corrects unauthorized manual changes.

Example:

Original deployment:

```yaml
replicas: 3
```

Someone manually changes it:

```bash
kubectl scale deployment app --replicas=5
```

Cluster state becomes:

```yaml
replicas: 5
```

Git still contains:

```yaml
replicas: 3
```

ArgoCD detects the drift.

If Self-Heal is enabled, it automatically restores:

```yaml
replicas: 3
```

---

### Why It Matters

Prevents configuration drift.

Ensures Git remains the source of truth.

---

## Prune

Prune removes resources that no longer exist in Git.

Example:

Git previously contained:

```yaml
service.yaml
```

The file is deleted from Git.

Without Prune:

```text
Service remains in cluster
```

With Prune:

```text
Service removed automatically
```

---

### Why It Matters

Prevents orphaned resources.

Keeps environments clean.

Reduces operational confusion.

---

## Interview Answer

> Self-Heal automatically restores resources to the desired state when manual changes are detected in the cluster. Prune removes resources that have been deleted from Git, ensuring that the cluster exactly reflects the repository.

---

# Q5. App of Apps vs ApplicationSet

Both approaches help manage multiple applications in ArgoCD.

However, they solve different problems.

---

# App of Apps

App of Apps is a hierarchical management pattern.

A parent ArgoCD Application deploys other ArgoCD Applications.

---

## Architecture

```text
Parent Application
       │
 ┌─────┼─────┐
 App1 App2 App3
```

The parent application tracks a directory containing child application manifests.

---

## Use Cases

- Multi-service platforms
- Environment bootstrapping
- Cluster provisioning

---

## Benefits

### Central Management

Single parent controls many applications.

### Environment Provisioning

Entire environments can be created automatically.

### Easy Organization

Applications grouped logically.

---

# ApplicationSet

ApplicationSet automatically generates applications using templates.

Instead of manually creating applications, ApplicationSet dynamically creates them.

---

## Architecture

```text
Template
    ↓
ApplicationSet
    ↓
App-Dev
App-Test
App-Prod
```

---

## Generators

ApplicationSet can create applications from:

### Git Generator

Applications based on repository folders.

### Cluster Generator

Applications for multiple clusters.

### Matrix Generator

Combination of environments and clusters.

### List Generator

Static predefined values.

---

## Example

One template:

```text
app-template
```

Generates:

```text
app-dev
app-test
app-stage
app-prod
```

Automatically.

---

## Differences

### App of Apps

Focus:

```text
Parent manages child apps.
```

### ApplicationSet

Focus:

```text
Automatically generates apps.
```

---

## Interview Answer

> App of Apps uses a parent application to manage multiple child applications. ApplicationSet uses templates and generators to dynamically create applications across clusters, environments, or repositories. ApplicationSet is generally preferred when managing large-scale multi-environment deployments.

---

# Q6. How Do You Handle Secrets in GitOps?

Secrets are one of the biggest GitOps challenges.

Git repositories should never contain plain-text credentials.

Bad example:

```yaml
password: admin123
```

Anyone with repository access can read the secret.

---

## Common Secret Management Approaches

### External Secrets Operator (ESO)

Fetches secrets from:

- AWS Secrets Manager
- Azure Key Vault
- HashiCorp Vault
- Google Secret Manager

The secret never exists in Git.

---

### Vault Secrets Operator

Synchronizes secrets from Vault into Kubernetes.

Vault becomes the central secret authority.

---

### Vault Agent Injection

Injects secrets directly into containers at runtime.

Secrets are never stored in manifests.

---

### Sealed Secrets

Encrypts Kubernetes secrets.

Only the cluster can decrypt them.

Safe to store in Git.

---

## Best Practices

### Never Store Plain Secrets

Avoid:

```yaml
password: mysecret
```

### Use Secret Managers

Store secrets externally.

### Restrict Access

Apply least-privilege permissions.

### Audit Secret Usage

Monitor access patterns.

---

## Interview Answer

> Plain-text secrets should never be committed to Git. Common GitOps approaches include External Secrets Operator, Vault Secrets Operator, Vault Agent Injection, and Sealed Secrets. These solutions allow sensitive data to remain encrypted or externally managed while Git continues to serve as the source of truth.

---

# Scenario 1: Someone Edited a Deployment Using kubectl During an Incident

An engineer performs an emergency change:

```bash
kubectl edit deployment app
```

The change immediately fixes the issue.

However, Git still contains the old configuration.

---

## What Happens?

ArgoCD compares:

```text
Git
vs
Cluster
```

The states are now different.

Status becomes:

```text
OutOfSync
```

---

## If Self-Heal Is Enabled

ArgoCD restores the configuration from Git.

The manual fix disappears.

---

## Correct Process

After the emergency:

1. Identify required change.
2. Update Git.
3. Create commit.
4. Merge change.
5. Let ArgoCD synchronize.

This ensures the fix becomes permanent.

---

## Interview Answer

> ArgoCD will detect that the cluster no longer matches Git and mark the application OutOfSync. If Self-Heal is enabled, the manual change will be reverted. To preserve the fix, the change must be committed to Git and synchronized through ArgoCD.

---

# Scenario 2: Application Is Synced but Degraded

This situation confuses many teams.

---

## What It Means

```text
Sync Status  = Synced
Health       = Degraded
```

The deployment succeeded.

The application failed.

---

## Potential Causes

### Image Pull Errors

Container image unavailable.

### CrashLoopBackOff

Application crashes during startup.

### Failed Readiness Probe

Pod never becomes ready.

### Failed Liveness Probe

Kubernetes repeatedly restarts the pod.

### Missing ConfigMap

Required configuration unavailable.

### Missing Secret

Application cannot authenticate.

### Resource Shortage

CPU or memory limits too low.

---

## Investigation Steps

Check:

### ArgoCD Resource Tree

Identify failing objects.

### Kubernetes Events

Understand scheduling and startup failures.

### Pod Logs

Review application errors.

### Deployment Status

Verify rollout progress.

---

## Interview Answer

> Synced means ArgoCD applied the manifests successfully. Degraded means the workload is not functioning properly. I would inspect the resource tree, Kubernetes events, and pod logs to determine whether issues such as image pull failures, probe failures, or missing configuration are causing the application to fail.

---

# Scenario 3: A Bad Release Reached Production

A deployment introduces a critical issue.

Users begin reporting failures.

---

## GitOps Recovery Process

Identify the last known good commit.

Revert the problematic commit:

```bash
git revert <commit-id>
```

Push the change.

ArgoCD automatically detects the update.

The cluster returns to the previous version.

---

## Why GitOps Helps

Rollback becomes:

```text
Git Operation
```

instead of:

```text
Manual Kubernetes Changes
```

The process is safer, faster, and fully auditable.

---

## Safer Production Strategies

### Canary Deployment

Gradually increase traffic to the new version.

Example:

```text
10% → 25% → 50% → 100%
```

Failures impact fewer users.

---

### Blue-Green Deployment

Maintain two environments:

```text
Blue (Current)
Green (New)
```

Switch traffic when validation succeeds.

---

### Argo Rollouts

Enhances Kubernetes deployments with:

- Canary releases
- Blue-green deployments
- Automated rollback
- Metric analysis

---

## Interview Answer

> In GitOps, the preferred rollback strategy is to revert the problematic Git commit and allow ArgoCD to synchronize the cluster to the previous state. To reduce risk, organizations often use Argo Rollouts with canary or blue-green deployment strategies and automated rollback based on metrics.
