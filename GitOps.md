# GitOps for Beginners
## A Simple Guide to Understand GitOps, ArgoCD, and Kubernetes Deployments

---

# Table of Contents

1. What is GitOps?
2. Why Was GitOps Created?
3. Understanding the Problem GitOps Solves
4. Git as the Single Source of Truth
5. Declarative Configuration
6. Desired State vs Actual State
7. Automated Reconciliation
8. Push Model vs Pull Model
9. What is ArgoCD?
10. Understanding Sync Status
11. Understanding Health Status
12. What is Configuration Drift?
13. What is Self-Healing?
14. What is Pruning?
15. App of Apps Pattern
16. ApplicationSet
17. Multi-Environment GitOps
18. Managing Secrets in GitOps
19. Rollback in GitOps
20. Monitoring and Observability
21. Security Best Practices
22. Complete GitOps Flow
23. Summary

---

# 1. What is GitOps?

Imagine you have a notebook containing instructions on how your application should run.

GitOps works in exactly the same way.

Instead of a notebook, we use a Git repository.

The Git repository contains everything needed to run the application:

- Deployment configurations
- Services
- Ingress rules
- ConfigMaps
- Helm charts

A tool like ArgoCD continuously checks Git and ensures the Kubernetes cluster follows those instructions.

## Simple Definition

GitOps is a deployment approach where Git becomes the single source of truth, and tools like ArgoCD automatically synchronize Kubernetes with what is defined in Git.

---

# 2. Why Was GitOps Created?

Before GitOps, deployments were often manual.

Example:

```bash
kubectl apply -f deployment.yaml
```

Problems:

- Easy to make mistakes
- Difficult to track changes
- Hard to know who changed what
- Difficult to rollback
- Production environment may differ from development

GitOps was introduced to solve these problems through automation and version control.

---

# 3. Understanding the Problem GitOps Solves

Imagine the application should run with:

```yaml
replicas: 3
```

But someone manually changes it to:

```yaml
replicas: 10
```

Now Git says:

```text
3 Replicas
```

But Kubernetes is running:

```text
10 Replicas
```

This difference is called **Configuration Drift**.

GitOps automatically detects and fixes such problems.

---

# 4. Git as the Single Source of Truth

One of the most important GitOps concepts.

Everything required to run the application is stored in Git.

Examples:

```text
deployment.yaml
service.yaml
ingress.yaml
configmap.yaml
```

## Think Like This

```text
Git Repository
      =
Master Copy
```

If anyone wants to know how production should look, they simply check Git.

---

# 5. Declarative Configuration

In Kubernetes we usually define the desired outcome rather than the steps.

## Traditional Thinking

```text
Scale deployment to 5 replicas
```

## GitOps Thinking

```yaml
replicas: 5
```

You simply declare the desired state.

Kubernetes determines how to achieve it.

## Easy Way to Remember

### Imperative

```text
Tell Kubernetes HOW to do it
```

### Declarative

```text
Tell Kubernetes WHAT you want
```

---

# 6. Desired State vs Actual State

This is the foundation of GitOps.

## Desired State

What Git says should exist.

Example:

```yaml
replicas: 3
```

## Actual State

What Kubernetes is currently running.

Example:

```text
3 Pods Running
```

GitOps constantly checks:

```text
Desired State
      =
Actual State
```

---

# 7. Automated Reconciliation

Reconciliation means comparing and correcting differences.

ArgoCD performs reconciliation continuously.

## Example

Git:

```yaml
replicas: 3
```

Cluster:

```yaml
replicas: 10
```

ArgoCD detects the difference and restores:

```yaml
replicas: 3
```

This process is called:

```text
Reconciliation
```

---

# 8. Push Model vs Pull Model

## Traditional Push Model

```text
Jenkins
   │
   ▼
Kubernetes
```

Jenkins directly deploys to the cluster.

### Issues

- Jenkins needs cluster credentials
- Higher security risk
- Harder to audit

---

## GitOps Pull Model

```text
Git
 │
 ▼
ArgoCD
 │
 ▼
Kubernetes
```

ArgoCD pulls changes from Git and deploys them.

### Benefits

✅ Better Security

✅ Easier Auditing

✅ Easier Rollback

✅ Less Credential Management

---

# 9. What is ArgoCD?

ArgoCD is a GitOps tool designed specifically for Kubernetes.

Think of ArgoCD as a bridge between Git and Kubernetes.

## Responsibilities

- Monitor Git repositories
- Detect changes
- Deploy applications
- Detect drift
- Self-heal resources
- Rollback support

## Simple Explanation

```text
Git Watcher
+
Deployment Tool
+
Drift Detector
```

---

# 10. Understanding Sync Status

Sync Status answers one question:

```text
Does Kubernetes match Git?
```

## Synced

Everything matches.

```text
Git = Cluster
```

## OutOfSync

Something differs.

```text
Git ≠ Cluster
```

### Example

```text
Git Image = v2

Cluster Image = v1
```

Status:

```text
OutOfSync
```

---

# 11. Understanding Health Status

Health Status answers:

```text
Is the application actually working?
```

## Healthy

Everything is running correctly.

## Progressing

Deployment is still running.

## Degraded

Application is unhealthy.

### Examples

```text
CrashLoopBackOff
ImagePullBackOff
Missing ConfigMap
Missing Secret
```

## Important Point

An application can be:

```text
Synced
```

AND

```text
Degraded
```

This means deployment succeeded but application failed.

---

# 12. What is Configuration Drift?

Configuration Drift occurs when someone manually changes the cluster.

### Example

Git:

```yaml
replicas: 3
```

Manual Change:

```bash
kubectl scale deployment app --replicas=10
```

Current Situation:

```text
Git = 3

Cluster = 10
```

This difference is called drift.

---

# 13. What is Self-Healing?

Self-Healing automatically fixes drift.

### Example

```text
Git = 3 Replicas

Cluster = 10 Replicas
```

ArgoCD resets it back to:

```text
3 Replicas
```

## Why is it useful?

- Prevents unauthorized changes
- Keeps environments consistent
- Maintains Git as the source of truth

---

# 14. What is Pruning?

Pruning removes resources that no longer exist in Git.

## Example

Initially:

```text
deployment.yaml
service.yaml
```

Later:

```text
service.yaml removed
```

Without pruning:

```text
Service still runs
```

With pruning:

```text
Service automatically deleted
```

Pruning keeps the cluster clean.

---

# 15. App of Apps Pattern

Used when managing many applications.

## Structure

```text
Parent Application
       │
 ┌─────┼─────┐
 App1 App2 App3
```

A parent application controls multiple child applications.

## Use Cases

- Deploying multiple microservices
- Environment setup
- Platform provisioning

---

# 16. ApplicationSet

ApplicationSet helps create many ArgoCD applications automatically.

Without ApplicationSet:

```text
Create Dev App
Create QA App
Create Prod App
```

One by one.

With ApplicationSet:

```text
Template
    │
    ▼
Automatically Creates

Dev
QA
UAT
Prod
```

## Benefit

Less manual work.

---

# 17. Multi-Environment GitOps

Organizations typically maintain:

```text
Development
QA
UAT
Production
```

Example:

```text
Dev = 1 Replica

Production = 10 Replicas
```

GitOps helps manage all environments consistently.

---

# 18. Managing Secrets in GitOps

Never store passwords directly in Git.

## Bad Practice

```yaml
password: admin123
```

## Better Alternatives

- HashiCorp Vault
- AWS Secrets Manager
- Azure Key Vault
- Sealed Secrets
- External Secrets Operator

## Goal

Keep sensitive information secure.

---

# 19. Rollback in GitOps

Rollback means going back to a previous working version.

Suppose version v3 fails.

We want to return to v2.

GitOps makes rollback simple:

```bash
git revert <commit-id>
git push
```

ArgoCD automatically deploys the previous version.

## Benefit

Rollback becomes a Git operation instead of a manual Kubernetes operation.

---

# 20. Monitoring and Observability

Deployment is not the end.

We need monitoring.

## Prometheus

Collects metrics:

- CPU Usage
- Memory Usage
- Request Count
- Error Rate

## Grafana

Creates dashboards using Prometheus data.

## Monitoring Flow

```text
Application
     │
     ▼
Prometheus
     │
     ▼
Grafana
```

---

# 21. Security Best Practices

Follow these rules:

✅ Use RBAC

✅ Use Pull Requests

✅ Protect Branches

✅ Use Signed Commits

✅ Store Secrets Externally

✅ Follow Least Privilege Principle

✅ Enable Audit Logging

---

# 22. Complete GitOps Flow

```text
Developer
     │
     ▼
GitLab
     │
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
ECR
     │
Update Manifest
     ▼
GitOps Repository
     │
     ▼
ArgoCD
     │
Sync
     ▼
Amazon EKS
     │
     ▼
Prometheus
     │
     ▼
Grafana
```

---

# 23. Summary

## Key Concepts to Remember

| Concept | Simple Meaning |
|----------|---------------|
| GitOps | Deployments managed through Git |
| Git | Single Source of Truth |
| ArgoCD | Synchronizes Git with Kubernetes |
| Desired State | What Git says should exist |
| Actual State | What Kubernetes is running |
| Reconciliation | Matching Actual State to Desired State |
| Drift | Difference between Git and Cluster |
| Self-Heal | Automatically fix drift |
| Prune | Remove unused resources |
| Sync Status | Does Cluster match Git? |
| Health Status | Is Application Working? |
| Rollback | Return to previous version |
| Vault/Secrets Manager | Securely store secrets |

---

# Beginner Interview Answer

GitOps is a deployment methodology where Git acts as the single source of truth for application and infrastructure configurations. A GitOps tool such as ArgoCD continuously compares the desired state stored in Git with the actual state running in Kubernetes and automatically synchronizes differences. This provides automated deployments, version control, auditing, rollback capability, security, and self-healing.
