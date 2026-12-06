# CI/CD Interview Guide: Jenkins & GitLab (Detailed Explanations)

# Q1. Declarative vs Scripted Jenkins Pipeline

A Jenkins Pipeline represents the entire Continuous Integration and Continuous Deployment (CI/CD) workflow as code. Instead of manually building, testing, and deploying applications, teams define these activities inside a Jenkinsfile.

Jenkins provides two ways to write pipelines: Declarative and Scripted.

## Declarative Pipeline

Declarative Pipeline is the modern and recommended approach. It follows a predefined structure with sections such as `pipeline`, `agent`, `stages`, and `post`.

The biggest advantage of a Declarative Pipeline is readability. Since every pipeline follows a consistent structure, it becomes easy for team members to understand, maintain, and troubleshoot. Jenkins can also validate the syntax before execution, reducing the likelihood of runtime failures caused by incorrect pipeline definitions.

Declarative Pipelines work well for most enterprise use cases, including building applications, executing tests, running security scans, creating container images, and deploying applications.

Because the structure is predefined, it is easier to enforce standards and governance across teams.

### Advantages

- Easy to read and understand.
- Easier maintenance.
- Built-in syntax validation.
- Standardized pipeline structure.
- Ideal for collaboration across teams.

### Limitations

- Less flexible for highly complex logic.
- Dynamic stage creation can be more difficult.

---

## Scripted Pipeline

Scripted Pipeline is based entirely on Groovy scripting and provides complete programming flexibility.

Instead of following a fixed structure, developers can write pipeline logic using loops, conditions, functions, and advanced Groovy constructs. This approach is useful for complex workflows where stages must be generated dynamically or execution paths depend on runtime decisions.

Because Scripted Pipelines behave like software programs, they are highly customizable. However, this flexibility comes at the cost of readability and maintainability.

New team members may find Scripted Pipelines harder to understand because the flow is not always obvious.

### Advantages

- Extremely flexible.
- Supports advanced logic.
- Dynamic stage generation.
- Suitable for complex enterprise workflows.

### Limitations

- Difficult to maintain.
- Requires Groovy knowledge.
- Harder troubleshooting.
- Less standardized.

---

## Which One Should You Use?

For most projects, Declarative Pipelines are preferred because they provide structure and consistency. If advanced workflow requirements arise, organizations often keep the pipeline Declarative and move complex logic into Shared Libraries.

This approach combines maintainability with flexibility.

---

# Q2. What is a Jenkins Shared Library?

As organizations grow, many Jenkins pipelines begin performing similar tasks such as:

- Building applications
- Running tests
- Scanning code
- Deploying applications
- Sending notifications

Without Shared Libraries, the same code ends up being duplicated across dozens or even hundreds of Jenkinsfiles.

This creates a maintenance problem. If a process changes, every pipeline must be updated individually.

A Jenkins Shared Library solves this issue by storing reusable pipeline logic in a dedicated Git repository.

Instead of rewriting common functionality repeatedly, teams create reusable functions that can be called from any Jenkins pipeline.

---

## Why Shared Libraries Are Important

Imagine that every application must run:

- SonarQube scan
- Docker build
- Security scan
- Deployment

Without Shared Libraries, these steps would be duplicated in every pipeline.

If security policies change, every Jenkinsfile must be modified.

With a Shared Library, the logic exists in one place. Updating the library automatically updates every pipeline that uses it.

---

## Benefits

### Code Reusability

Common functions are written once and reused across projects.

### Standardization

All teams follow the same CI/CD process.

### Easier Maintenance

One update affects every pipeline.

### Improved Governance

Security, compliance, and quality checks become standardized.

### Faster Pipeline Development

New projects can consume existing library functions immediately.

---

## Real-World Usage

Organizations commonly create Shared Library functions for:

- Maven build
- Docker image creation
- Security scanning
- Kubernetes deployment
- Slack notifications
- AWS resource management

This allows hundreds of applications to use the same deployment process.

---

# Q3. Jenkins vs GitLab CI

Both Jenkins and GitLab CI are CI/CD platforms, but they approach automation differently.

---

## Jenkins

Jenkins is an open-source automation server.

It acts as a centralized platform where pipelines are created and executed.

Jenkins architecture typically consists of:

- Jenkins Controller
- Build Agents
- Plugin Ecosystem
- Jenkinsfile

The controller manages jobs while agents perform the actual execution.

One of Jenkins' greatest strengths is its vast plugin ecosystem. Thousands of plugins allow integration with virtually any technology stack.

Because Jenkins has existed for many years, it is commonly found in enterprise environments with complex legacy systems.

### Strengths

- Highly customizable.
- Large plugin ecosystem.
- Broad industry adoption.
- Excellent support for legacy technologies.

### Weaknesses

- Requires infrastructure maintenance.
- Plugin upgrades can introduce issues.
- More operational overhead.

---

## GitLab CI

GitLab CI/CD is built directly into GitLab.

Instead of managing a separate CI/CD platform, developers define pipelines inside a `.gitlab-ci.yml` file stored with the application source code.

Execution is performed by GitLab Runners.

Because CI/CD is tightly integrated with source control, developers can manage code, pipelines, merge requests, security scans, and deployments from a single platform.

### Strengths

- Integrated with GitLab.
- Easier setup and maintenance.
- Strong DevSecOps features.
- Better developer experience.

### Weaknesses

- Less customizable than Jenkins.
- Smaller extension ecosystem.
- Some advanced workflows may require additional configuration.

---

## When Would You Choose Each?

Choose Jenkins when:

- Complex integrations are required.
- Legacy systems exist.
- Extensive customization is needed.

Choose GitLab CI when:

- GitLab is already being used.
- Simple management is preferred.
- DevSecOps integration is important.
- Cloud-native development is the primary focus.

---

# Q4. Cache vs Artifacts in GitLab

This is one of the most common GitLab interview questions.

Although Cache and Artifacts both store files, they serve completely different purposes.

---

## Cache

Cache exists primarily to improve pipeline performance.

During a build, dependencies are downloaded from external repositories.

Examples include:

- Maven packages
- NPM packages
- Python modules
- Gradle dependencies

Downloading these dependencies repeatedly wastes time.

Cache allows these dependencies to be reused across builds.

When the next pipeline starts, the runner attempts to restore the cached dependencies instead of downloading them again.

---

## Key Characteristics of Cache

- Used for performance optimization.
- Speeds up builds.
- Not guaranteed to exist.
- Can be deleted automatically.
- Should not be used for important build outputs.

---

## Artifacts

Artifacts are files generated by a job that must be preserved or consumed by other jobs.

Typical examples include:

- JAR files
- WAR files
- Test reports
- Security scan reports
- Deployment packages

Artifacts allow one stage to produce an output and another stage to consume it.

---

## Key Characteristics of Artifacts

- Used for data transfer between stages.
- Guaranteed to exist during retention period.
- Downloadable from GitLab UI.
- Supports traceability and auditing.

---

## Real Example

Build Stage:

- Produces app.jar

Artifact:

- Stores app.jar

Deploy Stage:

- Downloads app.jar
- Deploys application

Without artifacts, every stage would need to rebuild the application again.

---

## Easy Way to Remember

Think of:

**Cache = Speed**

**Artifacts = Output**

Cache makes pipelines faster.

Artifacts preserve important files.

---

# Q5. Describe Your CI/CD Pipeline End-to-End

A modern DevSecOps pipeline integrates quality, security, and deployment automation from the moment code is committed.

---

## Step 1: Developer Commit

The process starts when a developer commits code to the Git repository.

This commit automatically triggers the CI/CD pipeline.

The goal is to validate and deploy changes without manual intervention.

---

## Step 2: Gitleaks Secret Scan

Before anything else, the pipeline scans for exposed secrets.

The scan searches for:

- API keys
- Passwords
- AWS credentials
- Tokens
- Certificates

Detecting secrets early prevents security incidents.

---

## Step 3: Build Stage

The application source code is compiled.

Examples:

- Java → JAR/WAR
- Node.js → Build package
- Python → Distribution package

The build stage verifies that the application can be successfully created from source code.

---

## Step 4: Unit Testing

Unit tests validate individual components of the application.

The objective is to catch bugs as early as possible.

Tests should be:

- Fast
- Repeatable
- Automated

Fast feedback significantly reduces development costs.

---

## Step 5: SAST (Static Application Security Testing)

The code is analyzed without executing it.

Security tools search for vulnerabilities such as:

- SQL Injection
- Cross-Site Scripting
- Hardcoded Secrets
- Unsafe Code Patterns

Finding vulnerabilities before deployment reduces risk.

---

## Step 6: Container Image Build

The application is packaged into a Docker image.

Containers ensure that the application behaves consistently across:

- Development
- Testing
- Staging
- Production

This eliminates "works on my machine" problems.

---

## Step 7: SBOM Generation

SBOM stands for Software Bill of Materials.

An SBOM lists every dependency included in the application.

It provides visibility into:

- Libraries
- Versions
- Third-party packages

This has become increasingly important for supply chain security.

---

## Step 8: Vulnerability Scanning using Grype

The Docker image and dependencies are scanned for known vulnerabilities.

The scan compares packages against vulnerability databases.

This helps identify:

- Critical CVEs
- High-risk libraries
- Outdated components

Deployment can be blocked if severe vulnerabilities are found.

---

## Step 9: Push Image to Amazon ECR

After validation, the image is stored in Amazon Elastic Container Registry (ECR).

ECR serves as the trusted repository for container images.

Kubernetes will later pull images from this registry.

---

## Step 10: Update GitOps Repository

Instead of deploying directly to Kubernetes, the pipeline updates deployment manifests stored in a GitOps repository.

The Git repository becomes the single source of truth.

All deployment decisions are tracked through version control.

---

## Step 11: ArgoCD Synchronization

ArgoCD continuously monitors the GitOps repository.

When it detects changes, it synchronizes Kubernetes with the desired state stored in Git.

Benefits include:

- Automated deployment
- Auditability
- Rollback capability
- Drift detection

---

## Step 12: DAST (Dynamic Application Security Testing)

Unlike SAST, DAST tests the running application.

The application is treated as a black box and attacked in a safe way to identify vulnerabilities.

Examples include:

- Authentication flaws
- Input validation issues
- Runtime security weaknesses

This helps identify vulnerabilities missed during static analysis.

---

## Step 13: Approval Gate

Before production deployment, an approval step may be required.

Approvers verify:

- Test results
- Security reports
- Business readiness

Approval gates are common in regulated industries.

---

## Step 14: Production Deployment

The validated application is deployed to production.

Kubernetes replaces old containers with new ones using deployment strategies such as:

- Rolling Update
- Blue-Green Deployment
- Canary Deployment

Users then receive the new version of the application.

---

# Scenario 1: Pipeline Increased from 10 Minutes to 40 Minutes

When a pipeline suddenly becomes slow, the goal is to identify the bottleneck rather than making assumptions.

The first step is to review stage execution times.

A comparison of historical and current execution times quickly reveals which stage has degraded.

Common root causes include:

### Cache Misses

Dependencies are downloaded on every build.

### Runner Resource Exhaustion

Agents may lack CPU, memory, or storage.

### Increased Test Execution

New tests may take significantly longer.

### Larger Docker Images

Image builds and scans become slower.

### External Dependency Delays

External APIs, repositories, or security scanners may be responding slowly.

### Queue Delays

Pipelines may spend most of their time waiting for available runners.

---

## Typical Fixes

- Enable dependency caching.
- Use parallel execution.
- Optimize test suites.
- Use multi-stage Docker builds.
- Increase runner capacity.
- Implement autoscaling.

The key principle is to measure first and optimize second.

---

# Scenario 2: Build Works Locally but Fails in CI

This issue usually occurs because the local environment is different from the CI environment.

---

## Common Causes

### Different Software Versions

The local machine may use Java 17 while CI uses Java 11.

Different versions can produce different behavior.

### Missing Environment Variables

Sensitive configuration often exists locally but not in CI.

### Permission Issues

Files may be executable locally but not within CI.

### Network Differences

Local systems may access resources blocked within CI.

### Uncommitted Files

Developers sometimes rely on files that were never committed to Git.

### Operating System Differences

Local Windows development may behave differently than Linux-based CI runners.

---

## Recommended Troubleshooting Approach

Reproduce the issue using the same Docker image or environment used by the CI runner.

This ensures both environments are identical and simplifies debugging.

---

# Scenario 3: A Secret Was Printed in Job Logs

This is a serious security incident because the secret should be considered exposed.

---

## Immediate Actions

The first action is secret rotation.

Assume the credential has been compromised and replace it immediately.

Examples include:

- AWS Keys
- Database Passwords
- API Tokens
- Service Account Credentials

---

## Investigation

After rotation:

- Review who had access to logs.
- Examine audit records.
- Determine how long the secret was visible.
- Verify whether the credential was abused.

---

## Root Cause Analysis

Common causes include:

- Debugging commands
- Echo statements
- Verbose logging
- Shell tracing
- Misconfigured scripts

---

## Long-Term Prevention

Organizations should:

- Use masked variables.
- Store secrets in Vault.
- Use AWS Secrets Manager.
- Use Azure Key Vault.
- Restrict log access.
- Enable secret scanning.

The objective is to ensure secrets are never exposed during pipeline execution.

---
## Interview Summary

A strong DevOps engineer understands not only how pipelines work, but also how security, performance, reliability, and deployment automation fit together. Modern CI/CD pipelines combine automated testing, security controls, containerization, GitOps practices, and deployment automation to deliver software quickly and safely.
