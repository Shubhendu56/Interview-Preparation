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
