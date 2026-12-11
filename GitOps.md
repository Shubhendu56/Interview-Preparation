# GitOps Concepts Explained
## Classroom Guide for DevOps & Kubernetes Engineers

---

# Table of Contents

1. What is GitOps?
2. Git as Single Source of Truth (SSOT)
3. Declarative Configuration
4. Desired State vs Actual State
5. Automated Reconciliation
6. Pull-Based Deployment
7. ArgoCD
8. Sync Status
9. Health Status
10. Configuration Drift
11. Self-Healing
12. Pruning
13. App of Apps Pattern
14. ApplicationSet
15. Multi-Environment GitOps
16. Secrets Management
17. Rollback
18. Monitoring and Observability
19. GitOps Security
20. Complete End-to-End GitOps Flow
21. Interview One-Liner

---

# 1. What is GitOps?

GitOps is an operational framework that uses **Git as the Single Source of Truth (SSOT)** for application and infrastructure deployment.

In GitOps:

- Git stores the desired state.
- Kubernetes contains the actual running state.
- ArgoCD continuously compares both states.
- Any difference is automatically reconciled.

## Core Idea

```text
Desired State (Git)
        =
Actual State (Kubernetes)
