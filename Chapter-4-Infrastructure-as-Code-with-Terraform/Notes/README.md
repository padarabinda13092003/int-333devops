# Chapter 4: Infrastructure as Code with Terraform
## INT333 – Advanced Configuration Management

---

# 1. Introduction to Terraform

## 1.1 What is Terraform?

Terraform is an open-source Infrastructure as Code (IaC) tool developed by HashiCorp.

It allows users to create, manage and modify infrastructure using configuration files instead of manually creating resources.

Terraform supports cloud platforms such as:
- Amazon Web Services (AWS).
- Microsoft Azure.
- Google Cloud Platform (GCP).

Example: Instead of manually creating an AWS EC2 instance, we can write Terraform code to create it automatically.

## 1.2 What is Infrastructure as Code?

Infrastructure as Code is the practice of managing and provisioning IT infrastructure through machine-readable configuration files.

It replaces manual infrastructure management with automation.

### Advantages of IaC

1. Automation of infrastructure.
2. Faster deployment.
3. Consistent configurations.
4. Reduced human errors.
5. Easy infrastructure management.
6. Version control integration.
7. Repeatable deployments.

## 1.3 Why Terraform?

Terraform is used because it:
- Automates infrastructure provisioning.
- Supports multiple cloud providers.
- Uses declarative configuration.
- Manages resource dependencies.
- Supports reusable modules.
- Maintains infrastructure state.
- Integrates with DevOps workflows.

---

# 2. Benefits and Use Cases of Terraform

## 2.1 Benefits

| Benefit | Description |
|---|---|
| Automation | Automates infrastructure creation. |
| Multi-cloud | Supports AWS, Azure and GCP. |
| Reusability | Allows reusable configuration through modules. |
| Version Control | Configuration files can be stored in Git. |
| Consistency | Creates infrastructure using defined configurations. |
| Scalability | Helps manage growing infrastructure. |
| Efficiency | Reduces manual administrative work. |

## 2.2 Use Cases

1. Creating virtual machines.
2. Creating cloud networks.
3. Managing storage resources.
4. Creating databases.
5. Configuring load balancers.
6. Managing Kubernetes infrastructure.
7. Automating cloud infrastructure.
8. Creating development and testing environments.

## 2.3 Real-World Example

Suppose an organization needs 10 virtual machines.

Without Terraform, administrators may create each machine manually.

With Terraform, they can define the required infrastructure in configuration files and provision the resources automatically.

---

# 3. Terraform Architecture and Workflow

## 3.1 Terraform Architecture

Terraform architecture consists of several important components.

### 1. Terraform Core

Terraform Core processes configuration files and manages infrastructure changes.

### 2. Providers

Providers are plugins that allow Terraform to communicate with infrastructure platforms.

Examples:
- AWS Provider.
- Azure Provider.
- Google Cloud Provider.

### 3. Resources

Resources represent infrastructure objects managed by Terraform.

Examples:
- Virtual machines.
- Networks.
- Storage.
- Databases.

### 4. Data Sources

Data sources allow Terraform to retrieve information about existing infrastructure.

### 5. State File

The Terraform state file stores information about infrastructure managed by Terraform.

The default state filename is `terraform.tfstate`.

### 6. Modules

Modules are reusable collections of Terraform configuration files.

## 3.2 Terraform Workflow

Terraform generally follows these steps:

**1. Write**

Create Terraform configuration files.

**2. Initialize**

Download required providers and initialize the working directory.

**3. Plan**

Preview the infrastructure changes Terraform intends to make.

**4. Apply**

Create or modify infrastructure.

**5. Manage**

Continue managing infrastructure through configuration and state.

**6. Destroy**

Remove resources managed by the configuration when required.

## 3.3 Terraform Workflow Diagram

```text
Write Configuration
        |
        v
Terraform Init
        |
        v
Terraform Plan
        |
        v
Terraform Apply
        |
        v
Infrastructure Created
        |
        v
Manage Resources
        |
        v
Terraform Destroy
```

---

# 4. Installing and Setting Up Terraform

## 4.1 System Requirements

Before installing Terraform, prepare:

- Windows, Linux or macOS.
- Internet connection.
- Command-line interface.
- Required cloud provider account.
- Cloud credentials when provisioning infrastructure.

## 4.2 Installation on Ubuntu

Terraform can be installed using HashiCorp's official Linux installation instructions.

After installation, verify it using:

```bash
terraform --version
```

## 4.3 Installation on Windows

Steps:

1. Visit the official Terraform website.
2. Download the Windows version.
3. Extract the downloaded ZIP file.
4. Add the Terraform executable location to PATH.
5. Open PowerShell.
6. Execute the version command.

```powershell
terraform --version
```

## 4.4 Terraform Working Directory

Create a project directory to store Terraform files.

Example:

```bash
mkdir terraform-project
cd terraform-project
```

Terraform configuration files generally use the `.tf` extension.

---

# 5. Writing and Managing Terraform Configuration Files

## 5.1 What is a Terraform Configuration File?

A Terraform configuration file defines the infrastructure resources that Terraform should create or manage.

Terraform uses HashiCorp Configuration Language (HCL).

The common file extension is `.tf`.

## 5.2 Basic Terraform File Structure

```text
terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
└── terraform.tfvars
```

| File | Purpose |
|---|---|
| main.tf | Defines infrastructure resources. |
| variables.tf | Defines input variables. |
| outputs.tf | Defines output values. |
| providers.tf | Defines provider configuration. |
| terraform.tfvars | Supplies variable values. |

## 5.3 Basic Terraform Configuration

Example:

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

provider "local" {}

resource "local_file" "example" {
  filename = "hello.txt"
  content  = "Hello from Terraform"
}
```

Explanation:

- `terraform`: Defines Terraform requirements.
- `required_providers`: Specifies required providers.
- `provider`: Configures a provider.
- `resource`: Defines an infrastructure object.
- `filename`: Specifies the file location.
- `content`: Defines the file contents.

This example uses the local provider, so it does not require a cloud account.

## 5.4 Variables in Terraform

Variables allow users to pass dynamic values into Terraform configurations.

Example:

```hcl
variable "instance_name" {
  type    = string
  default = "my-server"
}
```

Using the variable:

```hcl
resource "local_file" "example" {
  filename = "${var.instance_name}.txt"
  content  = "Created using Terraform"
}
```

## 5.5 Outputs in Terraform

Outputs display useful information after Terraform applies a configuration.

Example:

```hcl
output "file_name" {
  value = local_file.example.filename
}
```

---

# 6. Provisioning Infrastructure on AWS, Azure and GCP

## 6.1 What is Infrastructure Provisioning?

Infrastructure Provisioning is the process of creating and configuring IT resources such as virtual machines, networks, databases and storage.

Terraform automates this process using configuration files.

## 6.2 AWS Provisioning

AWS stands for Amazon Web Services.

Terraform can manage AWS resources such as:

- EC2 instances.
- S3 buckets.
- VPC networks.
- Security groups.
- Load balancers.
- RDS databases.

### Example: AWS EC2 Configuration

```hcl
provider "aws" {
  region = "ap-south-1"
}

resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"

  tags = {
    Name = "Terraform-Server"
  }
}
```

Note: Replace the example AMI ID with a valid AMI for the selected AWS region.

## 6.3 Azure Provisioning

Azure is Microsoft's cloud computing platform.

Terraform can manage:
- Virtual machines.
- Resource groups.
- Virtual networks.
- Storage accounts.
- Databases.

## 6.4 GCP Provisioning

Google Cloud Platform provides cloud computing services.

Terraform can manage:
- Compute Engine instances.
- Cloud Storage buckets.
- Virtual networks.
- Firewall rules.
- Kubernetes clusters.

## 6.5 Advantages of Multi-Cloud Provisioning

1. Supports multiple cloud platforms.
2. Provides centralized infrastructure management.
3. Improves automation.
4. Supports flexible cloud architecture.
5. Reduces repetitive manual tasks.

---

# 7. Managing Resources and Dependencies

## 7.1 What are Terraform Resources?

Resources are the basic building blocks of Terraform configuration.

They represent infrastructure objects that Terraform creates, updates or deletes.

Examples:
- EC2 instances.
- S3 buckets.
- Virtual networks.
- Databases.

## 7.2 Resource Syntax

```hcl
resource "resource_type" "resource_name" {
  argument = "value"
}
```

## 7.3 Resource Dependencies

Dependencies define the order in which Terraform creates or manages resources.

### Implicit Dependency

Terraform automatically identifies dependencies when one resource references another.

### Explicit Dependency

The `depends_on` argument defines an explicit dependency.

Example:

```hcl
resource "local_file" "first" {
  filename = "first.txt"
  content  = "First resource"
}

resource "local_file" "second" {
  filename = "second.txt"
  content  = "Second resource"

  depends_on = [local_file.first]
}
```

## 7.4 Benefits of Dependency Management

- Ensures correct resource creation order.
- Reduces configuration errors.
- Manages relationships between resources.
- Improves infrastructure reliability.

---

# 8. Terraform State and State Management

## 8.1 What is Terraform State?

Terraform State is a data file that stores information about the infrastructure managed by Terraform.

The default state file is:

`terraform.tfstate`

## 8.2 Importance of State

Terraform uses state to:
- Track managed resources.
- Compare actual infrastructure with configuration.
- Identify required changes.
- Maintain resource relationships.
- Improve infrastructure management.

## 8.3 Local State

Local state is stored on the local machine in the Terraform working directory.

## 8.4 Remote State

Remote state stores Terraform state in a shared remote storage system.

Examples:
- AWS S3.
- Azure Storage.
- Terraform Cloud.

## 8.5 State Management Commands

| Command | Purpose |
|---|---|
| terraform state list | Lists managed resources. |
| terraform state show | Displays resource state. |
| terraform state mv | Moves a resource address. |
| terraform state rm | Removes a resource from state tracking. |
| terraform state pull | Retrieves remote state. |
| terraform state push | Uploads state. |

## 8.6 State Security

Terraform state files may contain sensitive information.

Best practices:
- Restrict access.
- Use encrypted remote storage.
- Enable state locking where supported.
- Avoid committing state files to public repositories.
- Use secure credentials.

---

# 9. Terraform Modules and Workspaces

## 9.1 What is a Terraform Module?

A Terraform Module is a collection of Terraform configuration files grouped together to manage infrastructure.

Modules make configurations reusable and organized.

## 9.2 Types of Modules

**1. Root Module**

The main working directory containing Terraform configuration files.

**2. Child Module**

A module called by another module.

## 9.3 Module Structure

```text
terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
│
└── modules/
    └── server/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

## 9.4 Module Advantages

- Code reusability.
- Better organization.
- Simplified maintenance.
- Consistent infrastructure.
- Reduced code duplication.

## 9.5 What are Terraform Workspaces?

Terraform Workspaces allow users to manage multiple state instances using the same configuration.

They are useful for separating environments such as development, testing and production.

## 9.6 Workspace Examples

```bash
terraform workspace new dev
terraform workspace new test
terraform workspace new prod
```

These commands create separate workspaces.

---

# 10. Terraform with Ansible for Advanced Automation

## 10.1 What is Ansible?

Ansible is an open-source automation tool used for configuration management, application deployment and infrastructure automation.

It uses YAML-based playbooks.

## 10.2 Why Combine Terraform and Ansible?

Terraform and Ansible perform different but complementary tasks.

| Terraform | Ansible |
|---|---|
| Provisions infrastructure. | Configures infrastructure. |
| Creates virtual machines. | Installs software on machines. |
| Creates networks. | Configures applications and services. |
| Manages infrastructure lifecycle. | Automates system configuration. |
| Uses HCL. | Uses YAML playbooks. |

## 10.3 Working Process

1. Terraform provisions virtual machines.
2. Terraform creates the required infrastructure.
3. Ansible connects to the provisioned machines.
4. Ansible installs required software.
5. Ansible configures applications.
6. Applications become ready for use.

## 10.4 Example

An organization needs a web server.

Terraform:
- Creates an AWS EC2 instance.
- Configures network access.
- Creates required infrastructure.

Ansible:
- Installs Apache.
- Configures web server files.
- Starts the Apache service.

## 10.5 Benefits

- Complete infrastructure automation.
- Reduced manual configuration.
- Faster deployment.
- Improved consistency.
- Better DevOps integration.

---

# 11. Best Practices and Security Considerations

## 11.1 Terraform Best Practices

1. Use meaningful resource names.
2. Organize configuration into separate files.
3. Use variables for reusable values.
4. Use modules for repeated configurations.
5. Validate configurations before applying.
6. Review execution plans.
7. Maintain version control.
8. Use remote state for team collaboration.

## 11.2 Security Considerations

1. Never hardcode cloud passwords.
2. Use environment variables or secure credential stores.
3. Restrict access to state files.
4. Encrypt remote state.
5. Avoid committing secrets to GitHub.
6. Apply the principle of least privilege.
7. Review infrastructure changes before applying.
8. Use approved provider versions.

## 11.3 Terraform Sensitive Variables

Example:

```hcl
variable "db_password" {
  type      = string
  sensitive = true
}
```

The sensitive attribute helps prevent Terraform from displaying the value in normal CLI output. It does not automatically encrypt the value in state.

---

# 12. Advantages and Disadvantages of Terraform

## Advantages

1. Automates infrastructure provisioning.
2. Supports multiple cloud providers.
3. Uses reusable configuration files.
4. Supports infrastructure version control.
5. Tracks resources through state.
6. Supports modules and workspaces.
7. Reduces manual work.
8. Integrates with DevOps tools.

## Disadvantages

1. Requires knowledge of HCL.
2. State management can be complex.
3. Incorrect configurations can affect infrastructure.
4. Cloud resources may incur charges.
5. Sensitive information requires careful protection.
6. Large configurations need proper organization.

---

# 13. Important Viva and Interview Questions

**Q1. What is Terraform?**

Terraform is an Infrastructure as Code tool used to automate the provisioning and management of infrastructure.

**Q2. What is Infrastructure as Code?**

IaC is the practice of managing infrastructure through machine-readable configuration files.

**Q3. Who developed Terraform?**

Terraform was developed by HashiCorp.

**Q4. What language does Terraform use?**

Terraform primarily uses HashiCorp Configuration Language (HCL).

**Q5. What is a Terraform Provider?**

A provider is a plugin that allows Terraform to communicate with a platform such as AWS, Azure or GCP.

**Q6. What is a Terraform Resource?**

A resource represents an infrastructure object managed by Terraform.

**Q7. What is Terraform State?**

Terraform State stores information about infrastructure managed by Terraform.

**Q8. What is terraform init?**

It initializes the working directory and downloads required providers and modules.

**Q9. What is terraform plan?**

It previews the changes Terraform intends to make.

**Q10. What is terraform apply?**

It applies the planned changes to create or modify infrastructure.

**Q11. What is terraform destroy?**

It destroys resources managed by the current Terraform configuration and state.

**Q12. What is a Terraform Module?**

A module is a collection of Terraform configuration files used to organize and reuse infrastructure code.

**Q13. What is a Terraform Workspace?**

A workspace provides a separate state instance for the same configuration.

**Q14. What is the difference between Terraform and Ansible?**

Terraform primarily provisions infrastructure, whereas Ansible primarily configures systems and deploys applications.

**Q15. What is the purpose of terraform.tfstate?**

It stores information about resources managed by Terraform.

**Q16. What is the difference between implicit and explicit dependencies?**

Implicit dependencies are identified through resource references, whereas explicit dependencies are defined using `depends_on`.

**Q17. What is Multi-Cloud?**

Multi-Cloud means using services from multiple cloud providers such as AWS, Azure and GCP.

**Q18. What is the purpose of terraform validate?**

It checks the syntax and internal consistency of Terraform configuration files.

**Q19. What is Remote State?**

Remote State stores Terraform state in an external storage system for shared access and management.

**Q20. Why should Terraform state be protected?**

Because it may contain sensitive information and details about managed infrastructure.

---

# 14. Chapter Summary

In this chapter, we studied Infrastructure as Code, Terraform introduction, benefits, use cases, architecture, workflow, installation, configuration files, AWS/Azure/GCP provisioning, resource dependencies, state management, modules, workspaces, Terraform with Ansible and security best practices.

Terraform helps organizations automate infrastructure provisioning, maintain consistent environments and manage cloud resources efficiently.

**End of Chapter 4 – Infrastructure as Code with Terraform**
