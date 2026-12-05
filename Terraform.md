# Terraform Interview Questions & Answers (Explanation Only)

---

# 1. What is the Terraform state file? How do you manage it, and how do you isolate state across environments and teams?

Terraform State File (terraform.tfstate) is a file that stores the current state of infrastructure managed by Terraform. It acts as a mapping between the resources defined in Terraform code and the actual resources running in the cloud. Terraform uses this file to determine what changes are required during future deployments.

In enterprise environments, the state file is stored remotely in an S3 bucket instead of locally to enable team collaboration. A DynamoDB table is used for state locking, which prevents multiple users from modifying the same infrastructure simultaneously.

To isolate environments such as Development, QA, and Production, separate state files, separate AWS accounts, separate backends, or Terraform workspaces are typically used. This ensures that changes in one environment do not impact another environment.

---

# 2. How do you migrate the Terraform backend from local to remote? What if the state is lost, corrupted, or deleted?

To migrate from a local backend to a remote backend, the backend configuration is updated to use an S3 bucket and DynamoDB table. When terraform init is executed, Terraform automatically detects the backend change and prompts to migrate the existing local state to the remote location.

If the state file is lost or corrupted, recovery can be performed using S3 versioning if enabled. Previous versions of the state can be restored. If no backup is available, resources may need to be re-imported into Terraform state. This is why enabling S3 versioning, DynamoDB locking, and state backups is considered a best practice.

---

# 3. How do you import a resource created manually into Terraform? What is the difference between Import and Data Source?

When a resource is created manually through the cloud console and later needs to be managed by Terraform, the resource can be imported into Terraform state. Importing allows Terraform to take ownership of an existing resource without recreating it.

A Data Source is different because it only reads information about an existing resource. Terraform does not manage or modify resources referenced through data sources.

In simple terms, Import is used when Terraform should manage the resource, while Data Sources are used when Terraform only needs information about the resource.

---

# 4. What happens when you run terraform init? Explain plan vs apply and refresh vs destroy.

Terraform init initializes the Terraform working directory. It downloads required providers, configures the backend, and retrieves any modules used in the code.

Terraform plan generates an execution plan and shows what changes Terraform intends to make without actually applying them.

Terraform apply executes the changes and creates, updates, or deletes infrastructure resources.

Terraform refresh updates the state file with the current information from the cloud provider and helps identify infrastructure drift.

Terraform destroy removes all resources managed by Terraform and is generally restricted in production environments.

---

# 5. Explain Terraform code to create a VPC, subnet, EC2 instance, security group, EBS volume, and S3 bucket.

A typical Terraform configuration for AWS would include resources for networking, compute, storage, and security.

The VPC serves as the network boundary for resources. A subnet is created inside the VPC to host workloads. A security group is attached to the EC2 instance to control incoming and outgoing traffic, allowing only SSH access if required. An EBS volume provides additional storage and can be attached to the EC2 instance. An S3 bucket is created for object storage, backups, application artifacts, or logs.

Terraform automatically manages dependencies between these resources and provisions them in the correct order.

---

# 6. Two engineers work on the same Terraform code. How do you prevent conflicts and handle state locking and drift? How do you remove a stuck state lock?

When multiple engineers manage the same infrastructure, remote state storage is essential. State files are stored in S3 and locked using DynamoDB to ensure that only one user can modify infrastructure at a time.

Code changes are typically managed through Git branches, pull requests, and code reviews. This minimizes conflicts and ensures changes are reviewed before deployment.

Infrastructure drift is detected by regularly running terraform plan and comparing the desired infrastructure with the actual infrastructure.

If a Terraform operation terminates unexpectedly and leaves a stale lock, the lock can be removed using Terraform's force-unlock mechanism after verifying that no active operation is running.

---

# 7. What happens when an IaC-managed resource is modified manually through the cloud console? How do you detect and prevent it?

When a resource managed by Terraform is modified manually through the AWS Console, Azure Portal, or other management interfaces, it creates Infrastructure Drift.

Terraform's state and code no longer match the actual infrastructure. During the next terraform plan execution, Terraform identifies the differences and proposes corrective actions.

Drift can be reduced by limiting direct console access, enforcing Infrastructure as Code practices, implementing change management processes, and continuously monitoring infrastructure using Terraform plans or cloud governance tools.

---

# 8. What is a Terraform module? How do you create one and reference it?

A Terraform module is a reusable collection of Terraform resources that encapsulates a specific infrastructure component, such as a VPC, EKS cluster, RDS database, or security group.

Modules help eliminate duplicated code and promote standardization across projects and environments.

A module typically contains resource definitions, variables, and outputs. Once created, it can be referenced from multiple environments using the module block. This allows organizations to maintain a single source of truth for infrastructure patterns while enabling environment-specific customization through variables.

---

# 9. How do you manage multiple environments (dev, qa, prod) in Terraform? Why do we use workspaces?

Multiple environments are commonly managed using separate state files, separate AWS accounts, separate backend configurations, or Terraform workspaces.

Terraform workspaces enable the same codebase to be used across multiple environments while maintaining separate state files. Each workspace represents an independent environment.

However, in large enterprise environments, separate AWS accounts and separate state files are generally preferred over relying solely on workspaces because they provide stronger isolation and security boundaries.

---

# 10. Explain your Terraform repository and file structure for VPC and EKS. How do environments consume shared modules?

A common enterprise Terraform repository separates reusable infrastructure modules from environment-specific configuration.

Reusable modules such as VPC, EKS, IAM, Security Groups, and Monitoring are stored in a central modules directory.

Environment folders such as dev, qa, and prod contain only the configuration required to consume these modules and provide environment-specific variables.

This structure promotes modularity, reusability, consistency, and easier maintenance while reducing code duplication across environments.

---

# 11. Write Terraform to create an EC2 instance in multiple regions. In a multi-region configuration, which region does the EC2 get created in?

Terraform supports multi-region deployments through Provider Aliases.

Each provider configuration represents a specific AWS region. Resources are associated with a provider, and Terraform creates those resources in the corresponding region.

If no provider is explicitly specified, Terraform uses the default provider configuration. Therefore, an EC2 instance is always created in the region associated with the provider assigned to that resource.

This approach allows organizations to deploy infrastructure across multiple AWS regions using a single Terraform codebase.

---

# 12. How do you prevent someone from running terraform destroy on the infrastructure?

Preventing accidental destruction of critical infrastructure is essential in production environments.

The first layer of protection is Terraform's lifecycle protection, which can prevent specific resources from being destroyed.

The second layer is IAM permissions, where users are denied access to destructive cloud actions such as terminating EC2 instances or deleting S3 buckets.

Organizations also implement approval workflows in CI/CD pipelines, requiring manual authorization before any destruction action can proceed.

Additionally, production access is restricted to a limited set of administrators, and all infrastructure changes are performed through controlled automation pipelines rather than direct user access.

A combination of Terraform safeguards, IAM controls, approval processes, and organizational policies is considered the industry-standard approach for protecting production infrastructure from accidental deletion.
