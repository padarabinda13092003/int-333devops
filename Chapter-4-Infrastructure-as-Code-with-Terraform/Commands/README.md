# Chapter 4: Infrastructure as Code with Terraform
## Practical Commands with Short Descriptions
### INT333 – Advanced Configuration Management

---

## 1. Terraform Installation Commands

### 1. Update Ubuntu Packages
```bash
sudo apt update
```
Description: Updates the package repository information.

### 2. Install Required Dependencies
```bash
sudo apt install -y gnupg software-properties-common curl
```
Description: Installs dependencies required for Terraform installation.

### 3. Install Terraform
```bash
sudo snap install terraform --classic
```
Description: Installs Terraform using Snap on Ubuntu.

### 4. Check Terraform Version
```bash
terraform --version
```
Description: Displays the installed Terraform version.

### 5. Display Terraform Help
```bash
terraform -help
```
Description: Displays available Terraform commands and options.

---

## 2. Terraform Project Setup Commands

### 6. Create Project Directory
```bash
mkdir terraform-project
```
Description: Creates a new directory for Terraform configuration files.

### 7. Enter Project Directory
```bash
cd terraform-project
```
Description: Moves into the Terraform project directory.

### 8. Create Main Configuration File
```bash
touch main.tf
```
Description: Creates the main Terraform configuration file.

### 9. Create Variables File
```bash
touch variables.tf
```
Description: Creates a file for defining Terraform variables.

### 10. Create Outputs File
```bash
touch outputs.tf
```
Description: Creates a file for defining Terraform outputs.

### 11. Create Provider File
```bash
touch providers.tf
```
Description: Creates a file for provider configuration.

### 12. List Project Files
```bash
ls -la
```
Description: Displays all files in the current directory.

---

## 3. Terraform Initialization Commands

### 13. Initialize Terraform
```bash
terraform init
```
Description: Initializes the working directory and downloads required providers and modules.

### 14. Reinitialize Terraform
```bash
terraform init -reconfigure
```
Description: Reinitializes Terraform with the current backend configuration.

### 15. Upgrade Providers
```bash
terraform init -upgrade
```
Description: Upgrades providers and modules within the version constraints.

### 16. Initialize Without Backend
```bash
terraform init -backend=false
```
Description: Initializes Terraform without configuring a backend.

---

## 4. Terraform Formatting and Validation Commands

### 17. Format Terraform Files
```bash
terraform fmt
```
Description: Formats Terraform configuration files according to standard formatting rules.

### 18. Format Files Recursively
```bash
terraform fmt -recursive
```
Description: Formats Terraform files in the current directory and subdirectories.

### 19. Validate Configuration
```bash
terraform validate
```
Description: Checks Terraform configuration syntax and internal consistency.

### 20. Check Formatting Without Changes
```bash
terraform fmt -check
```
Description: Checks whether Terraform files follow the required formatting.

---

## 5. Terraform Plan and Apply Commands

### 21. Generate Execution Plan
```bash
terraform plan
```
Description: Previews the infrastructure changes Terraform intends to make.

### 22. Apply Configuration
```bash
terraform apply
```
Description: Creates or modifies infrastructure according to the configuration.

### 23. Apply Without Confirmation
```bash
terraform apply -auto-approve
```
Description: Applies changes without interactive approval. Use carefully.

### 24. Save Execution Plan
```bash
terraform plan -out=tfplan
```
Description: Saves the execution plan into a file named tfplan.

### 25. Apply Saved Plan
```bash
terraform apply tfplan
```
Description: Applies the previously saved execution plan.

### 26. Destroy Infrastructure
```bash
terraform destroy
```
Description: Destroys infrastructure resources managed by the current configuration and state.

### 27. Destroy Without Confirmation
```bash
terraform destroy -auto-approve
```
Description: Destroys managed infrastructure without interactive confirmation. Use with extreme care.

---

## 6. Terraform Configuration File Commands

### 28. Open Main Configuration File
```bash
nano main.tf
```
Description: Opens the main Terraform configuration file.

### 29. Open Variables File
```bash
nano variables.tf
```
Description: Opens the variables configuration file.

### 30. Open Outputs File
```bash
nano outputs.tf
```
Description: Opens the outputs configuration file.

### 31. Open Provider File
```bash
nano providers.tf
```
Description: Opens the provider configuration file.

### 32. Display Main Configuration
```bash
cat main.tf
```
Description: Displays the contents of main.tf.

---

## 7. Terraform Resource Management Commands

### 33. List Managed Resources
```bash
terraform state list
```
Description: Displays resources tracked in the Terraform state.

### 34. Show Resource Details
```bash
terraform state show local_file.example
```
Description: Displays the state information of a specific resource.

### 35. Show Terraform Outputs
```bash
terraform output
```
Description: Displays all defined output values.

### 36. Display Specific Output
```bash
terraform output file_name
```
Description: Displays a specific output value.

### 37. Display Resource Graph
```bash
terraform graph
```
Description: Generates a dependency graph of Terraform resources in DOT format.

### 38. Refresh State Information
```bash
terraform plan -refresh-only
```
Description: Creates a plan to update Terraform state based on observed infrastructure changes.

### 39. Remove Resource from State
```bash
terraform state rm local_file.example
```
Description: Removes a resource from Terraform state without destroying the actual resource.

### 40. Move Resource Address
```bash
terraform state mv local_file.example local_file.new_example
```
Description: Changes a resource address in Terraform state.

---

## 8. Terraform Variables Commands

### 41. Create Variables File
```bash
touch variables.tf
```
Description: Creates a file to define input variables.

### 42. Create Variable Values File
```bash
touch terraform.tfvars
```
Description: Creates a file for supplying variable values.

### 43. Apply Using Variable File
```bash
terraform apply -var-file="terraform.tfvars"
```
Description: Applies configuration using values from the specified variable file.

### 44. Pass Variable Through Command Line
```bash
terraform plan -var="instance_name=web-server"
```
Description: Supplies a variable value directly through the command line.

### 45. Use Environment Variable
```bash
export TF_VAR_instance_name="web-server"
```
Description: Supplies a Terraform variable using an environment variable.

---

## 9. Terraform AWS Commands

### 46. Configure AWS Credentials
```bash
aws configure
```
Description: Configures AWS CLI credentials and default region.

### 47. Verify AWS Identity
```bash
aws sts get-caller-identity
```
Description: Displays the identity associated with the configured AWS credentials.

### 48. List EC2 Instances
```bash
aws ec2 describe-instances
```
Description: Displays information about EC2 instances in the selected AWS region.

### 49. List S3 Buckets
```bash
aws s3 ls
```
Description: Lists S3 buckets accessible through the configured AWS credentials.

### 50. Check AWS CLI Version
```bash
aws --version
```
Description: Displays the installed AWS CLI version.

### 51. Initialize AWS Terraform Project
```bash
terraform init
```
Description: Downloads the AWS provider when it is declared in the Terraform configuration.

### 52. Preview AWS Infrastructure
```bash
terraform plan
```
Description: Previews AWS infrastructure changes.

### 53. Create AWS Infrastructure
```bash
terraform apply
```
Description: Provisions the AWS resources defined in Terraform configuration.

### 54. Delete AWS Infrastructure
```bash
terraform destroy
```
Description: Deletes the AWS resources managed by the Terraform configuration and state.

---

## 10. Terraform Modules Commands

### 55. Create Modules Directory
```bash
mkdir modules
```
Description: Creates a directory for Terraform modules.

### 56. Create Server Module
```bash
mkdir -p modules/server
```
Description: Creates a directory for a reusable server module.

### 57. Create Module Configuration
```bash
touch modules/server/main.tf
```
Description: Creates the main configuration file for the server module.

### 58. Create Module Variables
```bash
touch modules/server/variables.tf
```
Description: Creates a variables file for the server module.

### 59. Create Module Outputs
```bash
touch modules/server/outputs.tf
```
Description: Creates an outputs file for the server module.

### 60. Initialize Modules
```bash
terraform init
```
Description: Downloads required modules and providers.

---

## 11. Terraform Workspace Commands

### 61. List Workspaces
```bash
terraform workspace list
```
Description: Displays all Terraform workspaces.

### 62. Create Development Workspace
```bash
terraform workspace new dev
```
Description: Creates a workspace named dev.

### 63. Create Testing Workspace
```bash
terraform workspace new test
```
Description: Creates a workspace named test.

### 64. Create Production Workspace
```bash
terraform workspace new prod
```
Description: Creates a workspace named prod.

### 65. Select Workspace
```bash
terraform workspace select dev
```
Description: Switches to the dev workspace.

### 66. Display Current Workspace
```bash
terraform workspace show
```
Description: Displays the currently selected workspace.

### 67. Delete Workspace
```bash
terraform workspace delete test
```
Description: Deletes the test workspace if it is safe to remove and is not the currently selected workspace.

---

## 12. Terraform State Management Commands

### 68. Pull Remote State
```bash
terraform state pull
```
Description: Retrieves the current state from the configured backend.

### 69. Push State
```bash
terraform state push terraform.tfstate
```
Description: Uploads a local state file to the configured backend. Use carefully.

### 70. List State Resources
```bash
terraform state list
```
Description: Lists all resources tracked in the current state.

### 71. Show State File
```bash
cat terraform.tfstate
```
Description: Displays the local state file. Be careful because it may contain sensitive information.

### 72. Remove Local State Backup
```bash
ls terraform.tfstate*
```
Description: Lists local Terraform state and backup files.

---

## 13. Terraform with Ansible Commands

### 73. Install Ansible
```bash
sudo apt install ansible -y
```
Description: Installs Ansible on Ubuntu.

### 74. Check Ansible Version
```bash
ansible --version
```
Description: Displays the installed Ansible version.

### 75. Create Ansible Inventory
```bash
nano inventory
```
Description: Creates or edits the Ansible inventory file.

### 76. Test Server Connectivity
```bash
ansible all -i inventory -m ping
```
Description: Tests connectivity to all inventory hosts using Ansible.

### 77. Create Ansible Playbook
```bash
nano playbook.yml
```
Description: Creates an Ansible playbook.

### 78. Execute Ansible Playbook
```bash
ansible-playbook -i inventory playbook.yml
```
Description: Executes the playbook against the inventory hosts.

---

## 14. Terraform Troubleshooting Commands

### 79. Display Terraform Version
```bash
terraform version
```
Description: Checks the Terraform installation.

### 80. Validate Terraform Files
```bash
terraform validate
```
Description: Identifies configuration errors.

### 81. Enable Detailed Logging
```bash
export TF_LOG=DEBUG
```
Description: Enables detailed Terraform debugging logs.

### 82. Save Debug Logs
```bash
export TF_LOG_PATH=terraform-debug.log
```
Description: Specifies a file for Terraform debug logs when logging is enabled.

### 83. Disable Debug Logging
```bash
unset TF_LOG
```
Description: Disables Terraform debug logging.

### 84. Check Terraform Providers
```bash
terraform providers
```
Description: Displays provider requirements in the configuration.

### 85. Check Terraform Dependencies
```bash
ls -la .terraform/
```
Description: Displays Terraform's local working directory and downloaded dependencies.

---

## 15. Important Terraform Command Summary

| Command | Description |
|---|---|
| `terraform --version` | Checks Terraform version. |
| `terraform init` | Initializes Terraform. |
| `terraform fmt` | Formats configuration files. |
| `terraform validate` | Validates configuration. |
| `terraform plan` | Previews infrastructure changes. |
| `terraform apply` | Applies infrastructure changes. |
| `terraform destroy` | Destroys managed resources. |
| `terraform output` | Displays output values. |
| `terraform state list` | Lists managed resources. |
| `terraform workspace list` | Lists workspaces. |
| `terraform workspace new dev` | Creates a workspace. |
| `terraform providers` | Displays provider requirements. |
| `terraform graph` | Generates dependency graph. |
| `terraform show` | Displays current state or plan details. |
| `terraform refresh` | Legacy command; prefer refresh-only planning. |

---

## 16. Important Practical Notes

1. Install Terraform before executing Terraform commands.
2. Run `terraform init` before planning or applying a new project.
3. Always execute `terraform validate` before applying configurations.
4. Use `terraform plan` to review proposed infrastructure changes.
5. Configure cloud credentials before provisioning cloud infrastructure.
6. Never upload cloud credentials or sensitive state files to public GitHub repositories.
7. Terraform state can contain passwords, tokens and other sensitive values.
8. Use remote state and appropriate access controls for team environments.
9. Review resource deletion carefully before running `terraform destroy`.
10. Terraform and Ansible perform different tasks and can work together for infrastructure automation.

**End of Chapter 4 – Terraform Commands**
