# Chapter 6: Advanced Ansible

## Practical Commands

## 1. Ansible Installation and Verification

### 1. Check Ansible Version

```bash
ansible --version
```

Description: Displays the installed Ansible version.

### 2. Update Package Repository

```bash
sudo apt update
```

Description: Updates Ubuntu package information.

### 3. Install Ansible

```bash
sudo apt install ansible -y
```

Description: Installs Ansible on Ubuntu.

### 4. Display Ansible Help

```bash
ansible --help
```

Description: Displays available Ansible commands and options.

### 5. Check Python Version

```bash
python3 --version
```

Description: Checks the installed Python version.

---

## 2. Ansible Project Setup

### 6. Create Project Directory

```bash
mkdir advanced-ansible
```

Description: Creates a directory for the advanced Ansible project.

### 7. Enter Project Directory

```bash
cd advanced-ansible
```

Description: Moves into the project directory.

### 8. Create Inventory File

```bash
touch inventory
```

Description: Creates an inventory file for managed nodes.

### 9. Create Playbook File

```bash
touch playbook.yml
```

Description: Creates an Ansible playbook.

### 10. Create Configuration File

```bash
touch ansible.cfg
```

Description: Creates an Ansible configuration file.

### 11. Create Variables File

```bash
touch vars.yml
```

Description: Creates a file for storing variables.

### 12. List Project Files

```bash
ls -la
```

Description: Displays project files and directories.

---

## 3. Ansible Roles Commands

### 13. Create Roles Directory

```bash
mkdir roles
```

Description: Creates a directory to store Ansible roles.

### 14. Create Web Server Role

```bash
ansible-galaxy role init webserver
```

Description: Generates a standard Ansible role structure.

### 15. Create Role Inside Roles Directory

```bash
ansible-galaxy role init roles/webserver
```

Description: Creates a webserver role inside the roles directory.

### 16. Display Role Structure

```bash
tree roles/webserver
```

Description: Displays the role directory structure. Install `tree` if it is not available.

### 17. Open Role Tasks File

```bash
nano roles/webserver/tasks/main.yml
```

Description: Opens the main task file of the webserver role.

### 18. Open Role Handlers File

```bash
nano roles/webserver/handlers/main.yml
```

Description: Opens the handler file.

### 19. Open Role Variables File

```bash
nano roles/webserver/vars/main.yml
```

Description: Opens the role variables file.

### 20. Open Role Defaults File

```bash
nano roles/webserver/defaults/main.yml
```

Description: Opens the default variables file.

### 21. Install a Role from Ansible Galaxy

```bash
ansible-galaxy role install geerlingguy.nginx
```

Description: Installs the specified role from Ansible Galaxy.

### 22. List Installed Roles

```bash
ansible-galaxy role list
```

Description: Displays installed Ansible roles.

---

## 4. Ansible Playbook Commands

### 23. Create Playbook

```bash
touch webserver.yml
```

Description: Creates a playbook for web server configuration.

### 24. Open Playbook

```bash
nano webserver.yml
```

Description: Opens the playbook for editing.

### 25. Execute Playbook

```bash
ansible-playbook -i inventory webserver.yml
```

Description: Executes the playbook against the specified inventory.

### 26. Check Playbook Syntax

```bash
ansible-playbook -i inventory webserver.yml --syntax-check
```

Description: Checks the playbook for syntax errors.

### 27. Perform Dry Run

```bash
ansible-playbook -i inventory webserver.yml --check
```

Description: Previews supported changes without applying them.

### 28. Display Playbook Tasks

```bash
ansible-playbook -i inventory webserver.yml --list-tasks
```

Description: Lists the tasks defined in the playbook.

### 29. Display Target Hosts

```bash
ansible-playbook -i inventory webserver.yml --list-hosts
```

Description: Displays the hosts targeted by the playbook.

### 30. Run Playbook with Privilege Escalation

```bash
ansible-playbook -i inventory webserver.yml --become
```

Description: Runs tasks with elevated privileges where required.

### 31. Run Playbook in Verbose Mode

```bash
ansible-playbook -i inventory webserver.yml -vvv
```

Description: Displays detailed execution information.

---

## 5. Handler Commands and Examples

### 32. Open Handler File

```bash
nano roles/webserver/handlers/main.yml
```

Description: Opens the handler configuration file.

### 33. Example Handler Configuration

```yaml
---
- name: Restart Nginx
  service:
    name: nginx
    state: restarted
```

Description: Defines a handler that restarts Nginx when notified.

### 34. Example Task with Handler Notification

```yaml
---
- name: Configure Nginx
  hosts: webservers
  become: yes

  tasks:
    - name: Copy Nginx configuration
      copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf
      notify: Restart Nginx

  handlers:
    - name: Restart Nginx
      service:
        name: nginx
        state: restarted
```

Description: Restarts Nginx only when the configuration file changes and notifies the handler.

### 35. Execute Handler Playbook

```bash
ansible-playbook -i inventory handler.yml
```

Description: Executes the playbook containing handlers.

---

## 6. Environment Variable Commands

### 36. Create Environment Variable

```bash
export APP_ENV=production
```

Description: Creates an environment variable named APP_ENV.

### 37. Display Environment Variable

```bash
echo $APP_ENV
```

Description: Displays the environment variable value.

### 38. List Environment Variables

```bash
printenv
```

Description: Displays environment variables available to the current process.

### 39. Remove Environment Variable

```bash
unset APP_ENV
```

Description: Removes the APP_ENV variable from the current shell environment.

### 40. Set Ansible Configuration Path

```bash
export ANSIBLE_CONFIG=./ansible.cfg
```

Description: Specifies the Ansible configuration file.

### 41. Set Default Inventory Path

```bash
export ANSIBLE_INVENTORY=./inventory
```

Description: Specifies the default inventory source.

---

## 7. Ansible Variables Commands

### 42. Create Variables File

```bash
touch vars.yml
```

Description: Creates a YAML file for variables.

### 43. Open Variables File

```bash
nano vars.yml
```

Description: Opens the variables file.

### 44. Example Variables

```yaml
username: devops
application: nginx
environment: production
port: 80
```

Description: Defines reusable configuration values.

### 45. Execute Playbook with Variables File

```bash
ansible-playbook -i inventory playbook.yml -e @vars.yml
```

Description: Loads extra variables from the specified YAML file.

### 46. Pass Variable Through Command Line

```bash
ansible-playbook -i inventory playbook.yml -e "environment=production"
```

Description: Passes a variable directly to the playbook.

### 47. Display Variables Using Debug Module

```yaml
---
- name: Display Variables
  hosts: localhost
  connection: local

  vars:
    username: devops

  tasks:
    - name: Show username
      debug:
        var: username
```

Description: Displays the value of a variable.

---

## 8. Ansible Facts Commands

### 48. Gather All Facts

```bash
ansible all -i inventory -m setup
```

Description: Collects system information from managed nodes.

### 49. Display Hostname Fact

```bash
ansible all -i inventory -m setup -a "filter=ansible_hostname"
```

Description: Displays hostname information.

### 50. Display Operating System Fact

```bash
ansible all -i inventory -m setup -a "filter=ansible_distribution"
```

Description: Displays operating system distribution information.

### 51. Display Memory Fact

```bash
ansible all -i inventory -m setup -a "filter=ansible_memtotal_mb"
```

Description: Displays total system memory in MB.

### 52. Disable Fact Gathering in Playbook

```yaml
---
- name: Example Playbook
  hosts: webservers
  gather_facts: false

  tasks:
    - name: Display message
      debug:
        msg: "Facts gathering is disabled"
```

Description: Prevents automatic fact gathering at the beginning of the play.

---

## 9. User Prompt Commands

### 53. Create Prompt Playbook

```bash
nano prompt.yml
```

Description: Creates a playbook that asks the user for input.

### 54. Example Username Prompt

```yaml
---
- name: User Prompt Example
  hosts: localhost
  connection: local

  vars_prompt:
    - name: username
      prompt: "Enter your username"

  tasks:
    - name: Display Username
      debug:
        msg: "Welcome {{ username }}"
```

Description: Requests a username during execution.

### 55. Execute Prompt Playbook

```bash
ansible-playbook prompt.yml
```

Description: Runs the playbook and asks the user for input.

### 56. Example Password Prompt

```yaml
---
- name: Password Prompt Example
  hosts: localhost
  connection: local

  vars_prompt:
    - name: password
      prompt: "Enter your password"
      private: yes

  tasks:
    - name: Display Confirmation
      debug:
        msg: "Password received successfully"
```

Description: Collects a password without displaying the entered characters.

---

## 10. Ansible Tags Commands

### 57. Create Tag Playbook

```bash
nano tags.yml
```

Description: Creates a playbook containing tagged tasks.

### 58. Example Playbook with Tags

```yaml
---
- name: Configure Web Server
  hosts: webservers
  become: yes

  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
      tags:
        - install

    - name: Start Nginx
      service:
        name: nginx
        state: started
      tags:
        - start

    - name: Check Nginx
      command: systemctl status nginx
      tags:
        - check
```

Description: Assigns tags to individual tasks.

### 59. Execute Install Tag

```bash
ansible-playbook -i inventory tags.yml --tags install
```

Description: Executes tasks tagged install.

### 60. Execute Start Tag

```bash
ansible-playbook -i inventory tags.yml --tags start
```

Description: Executes tasks tagged start.

### 61. Execute Multiple Tags

```bash
ansible-playbook -i inventory tags.yml --tags "install,start"
```

Description: Executes tasks with either tag.

### 62. Skip a Tag

```bash
ansible-playbook -i inventory tags.yml --skip-tags check
```

Description: Skips tasks tagged check.

### 63. List Available Tags

```bash
ansible-playbook -i inventory tags.yml --list-tags
```

Description: Displays available playbook tags.

---

## 11. Ansible Blocks Commands

### 64. Create Block Playbook

```bash
nano block.yml
```

Description: Creates a playbook demonstrating blocks.

### 65. Example Block Playbook

```yaml
---
- name: Block Example
  hosts: localhost
  connection: local

  tasks:
    - name: Execute Block
      block:
        - name: Display first message
          debug:
            msg: "First task"

        - name: Display second message
          debug:
            msg: "Second task"
```

Description: Groups multiple tasks inside one block.

### 66. Block with Rescue and Always

```yaml
---
- name: Error Handling Example
  hosts: localhost
  connection: local

  tasks:
    - name: Demonstrate Error Handling
      block:
        - name: Execute failing command
          command: /bin/false

      rescue:
        - name: Handle Failure
          debug:
            msg: "The task failed"

      always:
        - name: Final Task
          debug:
            msg: "Always section executed"
```

Description: Demonstrates task failure handling with rescue and always.

### 67. Execute Block Playbook

```bash
ansible-playbook block.yml
```

Description: Executes the block playbook.

---

## 12. Ansible Galaxy Commands

### 68. Initialize a Role

```bash
ansible-galaxy role init webserver
```

Description: Creates a standard role directory structure.

### 69. List Installed Roles

```bash
ansible-galaxy role list
```

Description: Displays installed roles.

### 70. Install a Role

```bash
ansible-galaxy role install geerlingguy.nginx
```

Description: Downloads the specified role.

### 71. Search for Roles

```bash
ansible-galaxy role search nginx
```

Description: Searches for roles related to Nginx.

### 72. Display Collection List

```bash
ansible-galaxy collection list
```

Description: Displays installed Ansible collections.

### 73. Install AWS Collection

```bash
ansible-galaxy collection install amazon.aws
```

Description: Installs the Amazon AWS collection.

---

## 13. Ansible Vault Commands

### 74. Create Encrypted File

```bash
ansible-vault create secrets.yml
```

Description: Creates a new encrypted file.

### 75. Encrypt Existing File

```bash
ansible-vault encrypt vars.yml
```

Description: Encrypts an existing variables file.

### 76. View Encrypted File

```bash
ansible-vault view secrets.yml
```

Description: Displays decrypted contents after authentication.

### 77. Edit Encrypted File

```bash
ansible-vault edit secrets.yml
```

Description: Opens an encrypted file for editing.

### 78. Decrypt File

```bash
ansible-vault decrypt secrets.yml
```

Description: Decrypts an encrypted file.

### 79. Change Vault Password

```bash
ansible-vault rekey secrets.yml
```

Description: Changes the password used to encrypt the file.

### 80. Execute Playbook with Vault Password Prompt

```bash
ansible-playbook playbook.yml --ask-vault-pass
```

Description: Prompts for the Vault password before running the playbook.

---

## 14. Ansible with AWS Commands

### 81. Install AWS CLI

```bash
sudo apt install awscli -y
```

Description: Installs AWS CLI on Ubuntu.

### 82. Check AWS CLI Version

```bash
aws --version
```

Description: Displays the AWS CLI version.

### 83. Configure AWS Credentials

```bash
aws configure
```

Description: Configures AWS credentials and default region.

### 84. Verify AWS Identity

```bash
aws sts get-caller-identity
```

Description: Displays the active AWS identity.

### 85. Install AWS Ansible Collection

```bash
ansible-galaxy collection install amazon.aws
```

Description: Installs AWS modules for Ansible.

### 86. List EC2 Instances

```bash
aws ec2 describe-instances --region ap-south-1
```

Description: Displays EC2 instance information in the Mumbai region.

### 87. List S3 Buckets

```bash
aws s3 ls
```

Description: Displays accessible S3 buckets.

### 88. Check AWS Region

```bash
aws configure get region
```

Description: Displays the configured default AWS region.

---

## 15. Ansible Application Deployment Commands

### 89. Create Deployment Playbook

```bash
nano deploy.yml
```

Description: Creates a playbook for application deployment.

### 90. Example Nginx Deployment Playbook

```yaml
---
- name: Deploy Web Application
  hosts: webservers
  become: yes

  tasks:
    - name: Update package cache
      apt:
        update_cache: yes

    - name: Install Nginx
      apt:
        name: nginx
        state: present

    - name: Start Nginx
      service:
        name: nginx
        state: started
        enabled: yes

    - name: Copy Website
      copy:
        src: index.html
        dest: /var/www/html/index.html
```

Description: Installs Nginx, starts the service and copies a website file to the managed servers.

### 91. Execute Deployment Playbook

```bash
ansible-playbook -i inventory deploy.yml --become
```

Description: Deploys the web application to the managed servers.

### 92. Verify Nginx Service

```bash
ansible webservers -i inventory -m command -a "systemctl status nginx"
```

Description: Checks the Nginx service status.

---

## 16. Ansible Troubleshooting Commands

### 93. Run Ansible in Verbose Mode

```bash
ansible all -i inventory -m ping -vvv
```

Description: Displays detailed connection and execution information.

### 94. Check Inventory

```bash
ansible-inventory -i inventory --list
```

Description: Displays inventory information.

### 95. Check Playbook Syntax

```bash
ansible-playbook -i inventory playbook.yml --syntax-check
```

Description: Checks playbook syntax.

### 96. Check Ansible Configuration

```bash
ansible-config dump
```

Description: Displays active configuration settings.

### 97. Check Module Documentation

```bash
ansible-doc apt
```

Description: Displays documentation for the apt module.

### 98. Test Managed Node Connectivity

```bash
ansible all -i inventory -m ping
```

Description: Tests connectivity to all managed nodes.

---

## 17. Important Command Summary

| Command | Purpose |
|---|---|
| `ansible --version` | Checks Ansible version. |
| `ansible-galaxy role init webserver` | Creates an Ansible role. |
| `ansible-galaxy role list` | Lists installed roles. |
| `ansible-playbook playbook.yml` | Executes a playbook. |
| `ansible-doc apt` | Displays module documentation. |
| `ansible all -i inventory -m setup` | Gathers system facts. |
| `ansible-playbook playbook.yml --check` | Performs a dry run. |
| `ansible-playbook playbook.yml --tags install` | Executes selected tasks. |
| `ansible-vault create secrets.yml` | Creates encrypted files. |
| `ansible-vault encrypt vars.yml` | Encrypts an existing file. |
| `ansible-galaxy collection install amazon.aws` | Installs AWS collection. |
| `aws sts get-caller-identity` | Verifies AWS identity. |

---

## 18. Important Practical Notes

1. Install Ansible before executing automation commands.
2. Configure inventory correctly before connecting to managed nodes.
3. Use roles to organize reusable automation tasks.
4. Use handlers to restart services only when notified.
5. Use variables to avoid hardcoding configuration values.
6. Use facts to collect system information.
7. Use tags to execute selected tasks.
8. Use blocks, rescue and always for task organization and error handling.
9. Use Ansible Vault to encrypt sensitive information.
10. Install the required AWS collection before using AWS Ansible modules.
11. Configure appropriate AWS IAM permissions.
12. Never upload AWS credentials, private keys or unencrypted secrets to GitHub.
13. Replace example IP addresses, usernames, AMI IDs and AWS key names with valid values.
14. Review destructive cloud operations before executing them.

**End of Chapter 6 – Advanced Ansible Commands**
