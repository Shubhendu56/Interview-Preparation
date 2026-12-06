# AWS Services and Networking - Detailed Interview Guide

AWS networking and compute services form the foundation of most cloud-native applications. Understanding networking concepts, load balancing, container platforms, serverless computing, and troubleshooting scenarios is critical for AWS, DevOps, and Cloud Engineer interviews.

---

# Q1. Public vs Private Subnet

A subnet is a range of IP addresses inside a Virtual Private Cloud (VPC).

The key difference between public and private subnets is internet accessibility.

---

## Public Subnet

A public subnet has a route to an Internet Gateway (IGW).

Example Route Table:

```text
Destination     Target
0.0.0.0/0       Internet Gateway
```

Resources in a public subnet can directly communicate with the internet.

Typical resources:

- Public Load Balancers
- Bastion Hosts
- NAT Gateways
- Public Web Servers

---

### Characteristics

✅ Internet reachable

✅ Can receive inbound internet traffic

✅ Has a route to an Internet Gateway

---

## Private Subnet

A private subnet does not have a route directly to an Internet Gateway.

Resources can access the internet through a NAT Gateway located in a public subnet.

Example:

```text
Private EC2
      ↓
NAT Gateway
      ↓
Internet Gateway
      ↓
Internet
```

---

### Typical Resources

- Databases
- Kubernetes Worker Nodes
- Internal APIs
- Back-end Services

---

### Characteristics

✅ Not directly reachable from the internet

✅ More secure

✅ Outbound internet access via NAT Gateway

---

## Easy Interview Summary

### Public Subnet

```text
Direct Internet Access
```

### Private Subnet

```text
No Direct Internet Access
```

---

## Interview Answer

> A public subnet contains a route to an Internet Gateway, allowing resources to communicate directly with the internet. A private subnet has no direct route to the Internet Gateway and typically uses a NAT Gateway for outbound internet access while remaining inaccessible from the public internet.

---

# Q2. Security Group vs Network ACL

Both Security Groups and Network ACLs control network traffic, but they operate at different levels.

---

# Security Groups (SG)

Security Groups operate at the network interface level.

Every EC2 instance, ALB, or ENI can have one or more Security Groups attached.

---

## Stateful

Stateful means return traffic is automatically allowed.

Example:

```text
Inbound: Allow HTTPS 443
```

Response traffic is automatically permitted.

No separate outbound rule is needed.

---

## Allow Rules Only

Security Groups support:

✅ Allow

❌ Deny

---

## Examples

Allow:

```text
HTTPS 443
SSH 22
Application 8080
```

---

# Network ACLs (NACL)

Network ACLs operate at the subnet level.

Every subnet can have a Network ACL attached.

---

## Stateless

Return traffic must be explicitly permitted.

Example:

```text
Inbound Allowed
```

Does not imply:

```text
Outbound Allowed
```

Both directions require rules.

---

## Allow and Deny

NACLs support:

✅ Allow

✅ Deny

---

## Common Use Cases

- Subnet-level protection
- Blocking malicious IP ranges
- Compliance controls

---

## Comparison

| Feature | Security Group | Network ACL |
|----------|-----------|-----------|
| Scope | Network Interface | Subnet |
| Stateful | Yes | No |
| Allow Rules | Yes | Yes |
| Deny Rules | No | Yes |
| Evaluation | All Rules | Rule Order Matters |

---

## Interview Answer

> Security Groups are stateful firewalls attached to network interfaces and support only allow rules. Network ACLs are stateless filters applied at the subnet level and support both allow and deny rules.

---

# Q3. ALB vs NLB

AWS offers multiple types of load balancers.

The most common are Application Load Balancer (ALB) and Network Load Balancer (NLB).

---

# ALB (Application Load Balancer)

ALB operates at Layer 7 (Application Layer).

It understands HTTP and HTTPS traffic.

---

## Features

### Host-Based Routing

Example:

```text
api.company.com → API Service

app.company.com → Frontend Service
```

---

### Path-Based Routing

Example:

```text
/api/* → Backend

/images/* → Storage Service
```

---

### SSL Termination

TLS certificates can be managed directly at the ALB.

---

### Kubernetes Integration

Widely used with:

```text
AWS Load Balancer Controller
```

for EKS ingress.

---

## Best For

- Web Applications
- APIs
- Microservices

---

# NLB (Network Load Balancer)

NLB operates at Layer 4 (Transport Layer).

It handles:

- TCP
- UDP
- TLS

traffic.

---

## Features

### High Throughput

Designed for extremely high traffic loads.

---

### Low Latency

Minimal processing overhead.

---

### Static IP Addresses

Provides fixed IPs.

Useful when clients must whitelist IP addresses.

---

## Best For

- Gaming Services
- TCP Applications
- High-Performance Networking
- MQTT
- Custom Protocols

---

## Comparison

| Feature | ALB | NLB |
|-----------|-----------|-----------|
| OSI Layer | 7 | 4 |
| HTTP Routing | Yes | No |
| Host Routing | Yes | No |
| Path Routing | Yes | No |
| Static IP | No | Yes |
| TCP/UDP Support | Limited | Excellent |

---

## Interview Answer

> ALB operates at Layer 7 and supports HTTP-aware routing such as host-based and path-based routing. NLB operates at Layer 4 and is optimized for TCP or UDP traffic, high throughput, and static IP requirements.

---

# Q4. ECS vs EKS

Both ECS and EKS run containers, but they differ significantly.

---

# ECS (Elastic Container Service)

ECS is AWS's native container orchestration service.

AWS manages much of the complexity.

---

## Advantages

### Simplicity

Less operational overhead.

### AWS Integration

Deep integration with:

- IAM
- CloudWatch
- ALB
- Auto Scaling

### Easier Learning Curve

No Kubernetes expertise required.

---

## Best For

- AWS-centric organizations
- Smaller teams
- Simple microservices

---

# EKS (Elastic Kubernetes Service)

EKS is a managed Kubernetes service.

AWS manages the Kubernetes control plane.

---

## Advantages

### Kubernetes Ecosystem

Access to:

- Helm
- ArgoCD
- Istio
- Prometheus
- Grafana

### Portability

Applications can easily move between cloud providers.

### Community Support

Industry-standard container orchestration.

---

## Challenges

- More operational complexity
- Greater learning curve

---

## Fargate Support

Both ECS and EKS support AWS Fargate.

With Fargate:

```text
No Server Management
```

AWS manages the compute infrastructure.

---

## Interview Answer

> ECS is AWS's native container platform and offers a simpler operational experience. EKS provides managed Kubernetes with broader ecosystem support and greater portability. Both services support Fargate for serverless container execution.

---

# Q5. How Do You Serve a Static Site Securely?

Static websites commonly use:

```text
CloudFront
      ↓
Private S3 Bucket
```

---

## Private S3 Bucket

The bucket should not allow public access.

Public S3 buckets increase security risks.

---

## CloudFront

CloudFront acts as:

- CDN
- TLS Endpoint
- Performance Accelerator

Users access CloudFront instead of S3 directly.

---

## Origin Access Control (OAC)

OAC allows CloudFront to access S3 securely.

Only CloudFront can read the bucket.

Direct public access is blocked.

---

## ACM Certificate

AWS Certificate Manager provides SSL/TLS certificates.

Example:

```text
https://www.company.com
```

---

## AWS WAF

Optional but recommended.

Provides protection against:

- SQL Injection
- XSS
- Malicious Bots
- Layer 7 Attacks

---

## Architecture

```text
Users
   ↓
CloudFront
   ↓
OAC
   ↓
Private S3 Bucket
```

---

## Interview Answer

> I would place a private S3 bucket behind CloudFront, use Origin Access Control to restrict bucket access, configure an ACM certificate for HTTPS, and optionally use AWS WAF for additional application-layer protection.

---

# Q6. When Would You Use Lambda?

AWS Lambda is a serverless compute service.

You provide code and AWS manages infrastructure.

---

## Characteristics

### Event Driven

Triggered by:

- S3 Uploads
- API Gateway
- EventBridge
- SNS
- SQS

---

### No Server Management

AWS manages:

- Scaling
- Patching
- Availability

---

### Short-Lived Workloads

Maximum execution duration:

```text
15 Minutes
```

---

## Common Use Cases

### File Processing

```text
S3 Upload
      ↓
Lambda
      ↓
Image Resize
```

---

### Automated Remediation

Example:

```text
Security Violation
      ↓
Lambda
      ↓
Resource Correction
```

---

### Notifications

Process events and send alerts.

---

### API Backends

Serverless APIs using API Gateway.

---

## Interview Answer

> Lambda is ideal for short-running, event-driven workloads such as S3 processing, automation tasks, notifications, infrastructure remediation, and lightweight APIs. It eliminates server management and scales automatically.

---

# Scenario 1: EC2 in Private Subnet Cannot Reach Internet

An instance inside a private subnet needs outbound internet access but cannot connect.

---

## Troubleshooting Steps

### Route Table

Verify:

```text
0.0.0.0/0
```

points to the NAT Gateway.

---

### NAT Gateway

Confirm NAT Gateway exists and is healthy.

---

### Public Subnet

The NAT Gateway must itself reside in a public subnet.

---

### Internet Gateway

Verify the VPC has an attached Internet Gateway.

---

### Security Group Egress

Outbound traffic must be permitted.

---

### Network ACL

Ensure outbound and return traffic are allowed.

---

### DNS

Verify DNS resolution works.

Test:

```bash
nslookup google.com
```

---

## Interview Answer

> I would validate the route table, NAT Gateway placement, Internet Gateway connectivity, security group egress rules, network ACLs, and DNS resolution. The most common cause is a missing route to a NAT Gateway or a NAT Gateway deployed incorrectly.

---

# Scenario 2: Users See Old Content After Deployment

A deployment completes successfully but users continue seeing old content.

---

## Common Cause

CloudFront caching.

CloudFront continues serving cached objects.

---

## Fixes

### Invalidate Cache

Example:

```text
/*
```

invalidation.

---

### File Versioning

Prefer:

```text
app-v1.js
```

becomes:

```text
app-v2.js
```

rather than reusing names.

---

### Cache Headers

Configure proper:

```text
Cache-Control
```

settings.

---

## Interview Answer

> The most likely cause is CloudFront caching. I would invalidate the affected paths and use versioned asset names with appropriate cache-control headers to prevent stale content after future deployments.

---

# Scenario 3: ALB Returns 502 or 503

Understanding the distinction helps identify the root cause quickly.

---

# HTTP 503

Usually indicates:

```text
No Healthy Targets
```

---

## Checks

- Target Group Health
- Registered Targets
- ECS Tasks
- Kubernetes Pods

---

# HTTP 502

Usually indicates:

```text
Bad Response From Backend
```

---

## Checks

- Application crashes
- Wrong target port
- Incorrect protocol
- Keep-alive timeout mismatch
- Application errors

---

## Investigation Flow

```text
ALB
 ↓
Target Group
 ↓
Service
 ↓
Application Logs
```

---

## Interview Answer

> For a 503 error, I would verify that healthy targets are registered with the load balancer. For a 502 error, I would investigate the application's response, target ports, protocol configuration, crashes, timeout mismatches, and target health status.

---

# Scenario 4: AWS Bill Suddenly Increases

Unexpected cloud costs require structured investigation.

---

## Step 1: Cost Explorer

Identify:

- Service
- Account
- Region
- Resource Tags

responsible for increased spending.

---

## Step 2: Common Cost Drivers

### Idle Resources

Unused:

- EC2 Instances
- EBS Volumes
- Load Balancers

---

### NAT Gateway Traffic

High data transfer costs.

---

### Excessive Logs

CloudWatch ingestion can become expensive.

---

### Oversized Nodes

Large instances with low utilization.

---

### Data Transfer

Cross-region and internet traffic charges.

---

## Step 3: Prevention

### Budgets

Create spending thresholds.

### Cost Anomaly Detection

Automatic anomaly alerts.

### Resource Tagging

Track ownership and cost allocation.

---

## Interview Answer

> I would first use Cost Explorer to identify the service and resources responsible for the increase. Then I would investigate common causes such as idle infrastructure, excessive NAT Gateway traffic, CloudWatch log growth, oversized instances, and high data transfer. Finally, I would implement budgets, tagging standards, and cost alerts to prevent future surprises.

---

# Quick Interview Summary

1. Public subnets route directly to an Internet Gateway.
2. Private subnets use NAT Gateways for outbound internet access.
3. Security Groups are stateful and allow-only.
4. NACLs are stateless and support allow and deny rules.
5. ALBs handle Layer 7 routing.
6. NLBs handle Layer 4 traffic and provide static IPs.
7. ECS is simpler and AWS-native.
8. EKS provides Kubernetes portability and ecosystem support.
9. Secure static sites use CloudFront + Private S3 + OAC + ACM.
10. Lambda is best for event-driven workloads up to 15 minutes.
11. ALB 503 generally means no healthy targets.
12. High cardinality CloudWatch logs, NAT traffic, and oversized EC2s often drive unexpected AWS costs.
