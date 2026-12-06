# Kubernetes on Amazon EKS - Detailed Interview Guide

# Q1. What Does EKS Manage and What Do You Manage?

Amazon Elastic Kubernetes Service (EKS) is a managed Kubernetes service provided by AWS.

One of the biggest benefits of EKS is that AWS manages the Kubernetes control plane, reducing operational complexity while allowing organizations to focus on running applications.

---

## What AWS Manages

AWS is responsible for the Kubernetes control plane components.

### API Server

The Kubernetes API Server is the entry point for all cluster operations.

Whenever you execute commands such as:

```bash
kubectl get pods
```

the request goes through the API server.

AWS automatically manages:

- Availability
- Scaling
- Security patches
- High availability

---

### etcd

etcd is Kubernetes' distributed key-value database.

It stores all cluster information including:

- Deployments
- Services
- Secrets
- ConfigMaps
- Cluster state

AWS manages:

- Backups
- High availability
- Maintenance
- Recovery

---

### Control Plane Availability

AWS automatically distributes control plane components across Availability Zones.

This provides fault tolerance and improves cluster reliability.

---

## What You Manage

Even though the control plane is managed by AWS, customers still manage several important components.

### Applications and Workloads

You deploy and maintain:

- Deployments
- StatefulSets
- DaemonSets
- Jobs
- CronJobs

---

### Access Control

You define:

- IAM permissions
- Kubernetes RBAC
- User authorization
- Service account permissions

---

### Networking Configuration

You manage:

- Ingress
- Services
- Network Policies
- Security Groups

---

### Cluster Add-ons

Examples include:

- AWS Load Balancer Controller
- CoreDNS
- Metrics Server
- Cluster Autoscaler
- Karpenter

---

### Worker Nodes

Depending on the compute option:

#### Managed Node Groups

AWS handles node lifecycle management.

You still manage workload scheduling and node configuration.

#### Self-Managed Nodes

You manage:

- Patching
- Upgrades
- Scaling
- Maintenance

#### AWS Fargate

AWS manages servers entirely.

You only manage containers.

---

## Interview Answer

> AWS manages the EKS control plane, including the API server, etcd, and control plane availability. We manage workloads, RBAC, networking, cluster add-ons, and depending on the deployment model, worker nodes or Fargate profiles.

---

# Q2. Deployment vs StatefulSet vs DaemonSet

These are Kubernetes controllers that manage pods differently.

Choosing the correct controller depends on the application requirements.

---

# Deployment

Deployments are designed for stateless applications.

Examples:

- Web applications
- APIs
- Frontend services
- Microservices

Pods are interchangeable.

If one pod fails, Kubernetes creates another.

The new pod may have:

- Different name
- Different IP address

The application should not depend on pod identity.

---

## Characteristics

### Stateless Workloads

No dependency on specific pod identity.

### Rolling Updates

Supports zero-downtime deployments.

### Replica Management

Ensures desired number of pods.

---

## Examples

- React frontend
- Spring Boot API
- Node.js application

---

# StatefulSet

StatefulSets are designed for stateful applications.

Stateful workloads require:

- Stable pod names
- Stable storage
- Ordered startup and shutdown

---

## Characteristics

### Stable Network Identity

Pods receive predictable names.

Example:

```text
mysql-0
mysql-1
mysql-2
```

These identities remain consistent.

---

### Persistent Storage

Each pod receives its own dedicated Persistent Volume.

Storage remains attached even if the pod restarts.

---

### Ordered Deployment

Pods start sequentially.

Example:

```text
mysql-0
↓
mysql-1
↓
mysql-2
```

This is important for clustered databases.

---

## Examples

- MySQL
- PostgreSQL
- MongoDB
- Cassandra
- Elasticsearch

---

# DaemonSet

A DaemonSet ensures that one pod runs on every eligible node.

Whenever a new node joins the cluster, Kubernetes automatically schedules the DaemonSet pod.

---

## Characteristics

### One Pod Per Node

Example:

```text
Node1 → FluentBit
Node2 → FluentBit
Node3 → FluentBit
```

---

### Automatic Node Coverage

New nodes automatically receive DaemonSet pods.

---

## Examples

### Log Collection

- Fluent Bit
- Fluentd

### Monitoring

- Node Exporter
- Datadog Agent

### Security

- Falco
- Security Agents

---

## Interview Answer

> Deployments are used for stateless workloads where pods are interchangeable. StatefulSets provide stable identities and persistent storage for databases and other stateful workloads. DaemonSets ensure one pod runs on every eligible node and are commonly used for logging, monitoring, and security agents.

---

# Q3. How Do Pods Get AWS Permissions?

Applications running inside Kubernetes often need access to AWS services such as:

- S3
- DynamoDB
- SQS
- SNS
- Secrets Manager

A common mistake is attaching large IAM permissions directly to worker nodes.

This violates the principle of least privilege.

---

# IRSA (IAM Roles for Service Accounts)

IRSA is the traditional EKS solution.

A Kubernetes Service Account is linked to an IAM Role.

Pods using that Service Account automatically assume the role.

---

## Benefits

### No Long-Term Credentials

No AWS keys stored inside containers.

### Least Privilege

Each application gets only the permissions it requires.

### Better Security

Compromised applications cannot access unrelated AWS resources.

---

# EKS Pod Identity

EKS Pod Identity is AWS's newer solution for pod-level IAM access.

It simplifies the association between:

```text
Pod
↓
Service Account
↓
IAM Role
```

without requiring additional OIDC setup complexity.

---

## Why This Matters

Instead of:

```text
Node Role
   ↓
All Pods
```

you get:

```text
Pod A → S3 Access

Pod B → DynamoDB Access

Pod C → No AWS Access
```

---

## Interview Answer

> In EKS, pod-level AWS permissions are typically provided using IRSA or EKS Pod Identity. A Kubernetes service account is associated with an IAM role, allowing workloads to securely access AWS services without storing long-lived access keys inside containers.

---

# Q4. Liveness vs Readiness Probes

Health checks are critical for Kubernetes reliability.

Many candidates know the definitions but struggle to explain the practical difference.

---

# Liveness Probe

The liveness probe answers:

> Is the container still alive?

If the probe fails repeatedly, Kubernetes assumes the application is stuck.

Kubernetes restarts the container.

---

## Examples

- Deadlocked application
- Hung process
- Infinite loops

---

## Result of Failure

```text
Container Restart
```

---

# Readiness Probe

The readiness probe answers:

> Can this application serve traffic?

A container may be running but not ready.

Examples:

- Still connecting to database
- Loading cache
- Initializing dependencies

---

## Result of Failure

The pod remains running but is removed from service traffic.

```text
Service
   ↓
Pod Excluded
```

No restart occurs.

---

## Easy Way to Remember

### Liveness

```text
Restart me.
```

### Readiness

```text
Don't send traffic to me.
```

---

## Interview Answer

> Liveness probes determine whether a container should be restarted. Readiness probes determine whether a pod can receive traffic. A failed liveness probe causes a container restart, while a failed readiness probe removes the pod from load balancing but keeps it running.

---

# Q5. HPA vs Cluster Autoscaler vs Karpenter

These components solve different scaling problems.

---

# HPA (Horizontal Pod Autoscaler)

HPA scales pods.

Example:

```text
CPU = 85%
```

Current:

```text
3 Pods
```

HPA increases to:

```text
6 Pods
```

---

## Scales

- Deployments
- StatefulSets

---

## Metrics

- CPU
- Memory
- Custom metrics

---

# Cluster Autoscaler

Cluster Autoscaler scales nodes.

If pods cannot be scheduled due to insufficient capacity:

```text
Node Full
```

Cluster Autoscaler creates additional nodes.

---

## Purpose

Provides infrastructure scaling.

---

# Karpenter

Karpenter is AWS's modern node autoscaling solution.

Unlike Cluster Autoscaler:

- Faster provisioning
- Smarter instance selection
- Better cost optimization

---

## Benefits

### Rapid Scaling

Nodes launch faster.

### Instance Flexibility

Can choose optimal EC2 instances automatically.

### Cost Optimization

Better utilization and reduced waste.

---

## Simple Example

### HPA

```text
Adds Pods
```

### Cluster Autoscaler

```text
Adds Nodes
```

### Karpenter

```text
Adds Smarter Nodes
```

---

## Interview Answer

> HPA scales application replicas based on metrics such as CPU or memory utilization. Cluster Autoscaler adds or removes worker nodes when scheduling capacity changes. Karpenter performs a similar function but offers faster, more efficient node provisioning and instance selection in AWS environments.

---

# Q6. How Do You Harden an EKS Cluster?

Cluster hardening focuses on reducing attack surfaces and enforcing least privilege.

---

## RBAC

Grant only necessary permissions.

Avoid:

```text
cluster-admin
```

for regular users.

---

## Pod Security Standards

Restrict:

- Privileged containers
- Host networking
- Host file system mounts

---

## Network Policies

Control pod-to-pod communication.

Only approved traffic should be allowed.

---

## Non-Root Containers

Run containers as non-root users whenever possible.

This reduces privilege escalation risks.

---

## Image Scanning

Scan container images before deployment.

Detect:

- Vulnerabilities
- Malware
- Outdated libraries

---

## Private API Endpoint

Restrict API server exposure.

Prevent unnecessary internet access.

---

## Secrets Encryption

Encrypt Kubernetes Secrets at rest.

Use:

- AWS KMS
- Secrets Manager
- External Secrets

---

## Audit Logging

Enable Kubernetes audit logs.

Helps identify:

- Unauthorized access
- Security incidents
- Compliance violations

---

## Interview Answer

> EKS hardening includes least-privilege RBAC, Pod Security Standards, network policies, secure container images, non-root execution, private API endpoints, secrets encryption, and audit logging. The goal is to minimize attack surface while maintaining operational visibility.

---

# Scenario 1: Pod in CrashLoopBackOff

CrashLoopBackOff means Kubernetes repeatedly starts and restarts a container because it continues to fail.

---

## First Investigation Steps

Check pod details:

```bash
kubectl describe pod <pod-name>
```

Inspect logs:

```bash
kubectl logs <pod-name> --previous
```

---

## What to Look For

### Application Errors

Configuration mistakes.

### Missing Secrets

Credential issues.

### Database Connectivity

Dependency failures.

### Probe Failures

Liveness or readiness check errors.

### Resource Issues

Memory exhaustion.

---

## Exit Code 137

One of the most important interview topics.

```text
Exit Code 137
```

usually indicates:

```text
OOMKilled
```

Meaning Kubernetes terminated the container because it exceeded memory limits.

---

## Interview Answer

> I would start with `kubectl describe pod` and `kubectl logs --previous` to determine why the container is restarting. Common causes include configuration errors, missing secrets, probe failures, and resource exhaustion. Exit code 137 generally indicates the container was OOMKilled due to insufficient memory.

---

# Scenario 2: Pod Stuck in Pending

Pending means the pod has not been scheduled to a node.

---

## Common Causes

### Insufficient CPU

No node has enough available CPU.

### Insufficient Memory

No node has enough memory.

### Taints and Tolerations

Pod cannot run on available nodes.

### Node Affinity Rules

Scheduling requirements cannot be satisfied.

### Unbound PVC

Storage volume unavailable.

### Subnet IP Exhaustion

No IP addresses available for pod assignment.

---

## Investigation

Check events:

```bash
kubectl describe pod
```

The Events section usually identifies the root cause.

---

## Interview Answer

> For a Pending pod, I would inspect Kubernetes events because they usually reveal the scheduling issue. Common causes include insufficient resources, taints and tolerations, affinity constraints, unbound persistent volumes, or subnet IP exhaustion in AWS environments.

---

# Scenario 3: Service Unreachable Through Load Balancer

Troubleshooting should follow the complete request path.

---

## Step 1: DNS

Verify the hostname resolves correctly.

---

## Step 2: Load Balancer

Check target group health.

Healthy targets are required.

---

## Step 3: Ingress

Confirm ingress routing rules.

---

## Step 4: Service

Verify:

- Selector labels
- Port mappings

---

## Step 5: Endpoints

Ensure pods are registered as endpoints.

---

## Step 6: Pod

Confirm the application listens on the expected port.

---

## Step 7: Security

Review:

- Security Groups
- Network Policies
- NACLs

---

## Interview Answer

> I would trace the request path from DNS to the application. This includes verifying DNS resolution, load balancer target health, ingress configuration, service selectors, endpoints, pod ports, security groups, and network policies. The goal is to identify exactly where the traffic path breaks.

---

# Scenario 4: How Do You Upgrade EKS Without Downtime?

EKS upgrades should be performed carefully because production workloads must remain available.

---

## Step 1: Review Compatibility

Check:

- Deprecated APIs
- Helm charts
- Add-ons
- Controllers

---

## Step 2: Test in Non-Production

Validate upgrades in a lower environment before production.

---

## Step 3: Upgrade Control Plane

Upgrade one Kubernetes minor version at a time.

Example:

```text
1.29 → 1.30
```

not

```text
1.29 → 1.31
```

---

## Step 4: Upgrade Add-ons

Examples:

- CoreDNS
- kube-proxy
- VPC CNI

---

## Step 5: Upgrade Nodes

Perform rolling node upgrades.

Workloads gradually move to upgraded nodes.

---

## Step 6: Protect Availability

Use:

### Multiple Replicas

Avoid single-instance applications.

### PodDisruptionBudgets

Prevent excessive pod disruption during upgrades.

---

## Interview Answer

> To upgrade EKS without downtime, I first verify API and add-on compatibility, then test in a non-production environment. I upgrade the control plane one minor version at a time, followed by add-ons and worker nodes. Multiple replicas and PodDisruptionBudgets help ensure applications remain available throughout the process.
