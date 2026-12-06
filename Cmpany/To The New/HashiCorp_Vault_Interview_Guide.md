# HashiCorp Vault - Detailed Interview Guide

## Q1. What is Sealing and Unsealing?

HashiCorp Vault encrypts all stored data before writing it to storage. When Vault starts, it remains in a sealed state, meaning it cannot decrypt or access the encrypted data.

### Sealed State

When Vault is sealed:

- Secrets cannot be accessed.
- Authentication requests fail.
- Vault cannot decrypt stored data.
- API operations are restricted.

### Unsealing

Unsealing provides Vault with the decryption key required to access encrypted data.

Traditionally, Vault uses Shamir's Secret Sharing algorithm.

A master key is split into multiple key shares.

Example:

- Total Shares: 5
- Threshold Required: 3

Any three valid shares can unseal Vault.

### Auto-Unseal

Instead of manually providing key shares, Vault can automatically unseal using cloud key management services such as:

- AWS KMS
- Azure Key Vault
- Google Cloud KMS
- HSM Devices

Auto-unseal simplifies operations and improves availability.

### Interview Answer

> A sealed Vault cannot decrypt or access its encrypted data. Unsealing provides the required decryption key, either through a threshold of Shamir key shares or automatically through services such as AWS KMS.

---

## Q2. Which Authentication Methods Have You Used?

Vault supports multiple authentication methods depending on the workload.

### Kubernetes Authentication

Used by applications running inside Kubernetes.

Pods authenticate using their Kubernetes Service Account.

Commonly used with:

- EKS
- AKS
- GKE

### AppRole Authentication

Designed for automated systems.

Frequently used by:

- Jenkins
- GitLab CI/CD
- Automation scripts

Applications authenticate using:

- Role ID
- Secret ID

### JWT/OIDC Authentication

Common for CI/CD platforms and modern identity providers.

Supports:

- GitHub Actions
- GitLab CI
- Azure AD
- Okta

### AWS IAM Authentication

Used by workloads running within AWS.

Vault validates AWS identity and grants access based on IAM permissions.

### LDAP/OIDC Authentication

Used for human users.

Provides centralized identity management.

### Interview Answer

> Common Vault authentication methods include Kubernetes authentication for pods, AppRole or JWT/OIDC for CI/CD systems, AWS IAM for cloud workloads, and LDAP or OIDC for human users.

---

## Q3. Static vs Dynamic Secrets

Vault manages both static and dynamic secrets.

### Static Secrets

Static secrets are stored values.

Examples:

- API Keys
- Database Passwords
- Access Tokens

The secret remains unchanged until manually rotated.

### Advantages

- Easy to use
- Simple integration

### Limitations

- Manual rotation required
- Higher exposure risk

---

### Dynamic Secrets

Dynamic secrets are generated automatically when requested.

Examples:

- Database credentials
- Cloud credentials
- Temporary certificates

Vault creates the secret on demand.

Every secret receives:

- Lease Duration
- TTL (Time To Live)
- Automatic Expiration

After expiration, Vault revokes the secret automatically.

### Advantages

- Reduced credential exposure
- Automatic rotation
- Short-lived access
- Stronger security

### Interview Answer

> Static secrets are fixed values stored in Vault until manually updated. Dynamic secrets are generated on demand, usually with a lease and expiration period, reducing long-term credential exposure.

---

## Q4. How is Access Controlled?

Vault follows a deny-by-default security model.

Users and applications receive access only through explicitly defined policies.

### Path-Based Policies

Access is granted to specific secret paths.

Example:

- Application A can access its own secrets.
- Application B cannot access Application A secrets.

### Least Privilege Principle

Applications should receive only the minimum permissions required.

Examples:

- Read Only
- Write Only
- Specific Secret Paths

### Policies and Roles

Policies are attached to:

- Users
- Groups
- Roles
- Service Accounts

These policies define allowed operations.

### Interview Answer

> Vault uses path-based policies and a least-privilege model. Permissions are attached to identities or roles, and access is denied by default unless explicitly granted.

---

# Scenario 1: Application Cannot Read a Secret

When an application cannot retrieve a secret from Vault, troubleshoot systematically.

## Check Vault Seal Status

Verify that Vault is unsealed and operational.

If Vault is sealed, secret access will fail.

---

## Check Authentication

Verify:

- Service Account
- Namespace
- Auth Role Binding

Kubernetes authentication often fails due to incorrect role mappings.

---

## Check Policies

Ensure the policy grants access to the correct path.

One of the most common mistakes is an incorrect path definition.

---

## KV Version 2 Path Issue

When using KV v2:

The data path contains:

```text
/data/
```

Example:

```text
secret/data/app
```

A missing data/ component often causes permission errors.

---

## Check Token Status

Verify:

- Token validity
- Lease duration
- Expiration

Expired tokens lose access.

---

## Check Network Connectivity

Confirm:

- Vault endpoint reachable
- DNS resolution works
- Firewalls permit traffic

---

## Interview Answer

> I would verify that Vault is unsealed, confirm the authentication role binding, check token validity, review policy paths, and test connectivity. For KV v2, I would specifically verify that policy definitions include the required data/ path.

---

# Scenario 2: Database Password Rotates and Application Breaks

Vault successfully rotates credentials.

However, the application continues using the old password.

The application then loses database access.

## Root Cause

The application is typically caching credentials.

It does not refresh secrets after rotation.

---

## Solutions

### Vault Agent

Vault Agent can automatically refresh secrets.

Applications read updated credentials from local files.

---

### External Secrets Operator

Can synchronize updated secrets into Kubernetes.

---

### Application Reload

The application should:

- Reload configuration
- Refresh secret cache
- Restart when required

---

## Interview Answer

> The most common cause is secret caching inside the application. I would use Vault Agent or a secret synchronization operator to refresh credentials and ensure the application reloads configuration or restarts when secrets change.

---

# Scenario 3: How Do You Make Vault Highly Available?

Production Vault deployments must remain available during failures.

## Multi-Node Cluster

Deploy multiple Vault nodes.

This prevents a single server from becoming a single point of failure.

---

## Raft Integrated Storage

Modern Vault deployments commonly use Raft storage.

Benefits include:

- Simpler architecture
- High availability
- Built-in replication
- No external database dependency

---

## Multi-AZ Deployment

Distribute Vault nodes across multiple Availability Zones.

This improves resiliency against infrastructure failures.

---

## Auto-Unseal

Configure automatic unsealing through:

- AWS KMS
- Azure Key Vault
- Google Cloud KMS

This reduces operational overhead during node restarts.

---

## Audit Logging

Enable audit devices to record:

- Authentication events
- Secret access
- Administrative actions

Audit logs are critical for compliance and incident investigation.

---

## Backup and Recovery

Regularly test:

- Raft snapshots
- Restore procedures
- Disaster recovery plans

Backups are useful only if restoration is validated.

---

## Interview Answer

> For high availability, I would deploy a multi-node Vault cluster using Raft storage across multiple availability zones, enable auto-unseal, configure audit logging, and regularly test snapshot backups and recovery procedures.

---

# Quick Interview Summary

1. Vault must be unsealed before secrets can be accessed.
2. Auto-unseal commonly uses AWS KMS.
3. Kubernetes, AppRole, AWS IAM, OIDC, and LDAP are common authentication methods.
4. Dynamic secrets are generated on demand and expire automatically.
5. Vault uses path-based policies and least-privilege access.
6. KV v2 policies require the data/ path.
7. Vault Agent helps applications automatically refresh rotated secrets.
8. High availability commonly uses Raft storage, multi-AZ deployment, auto-unseal, audit logs, and tested backups.
