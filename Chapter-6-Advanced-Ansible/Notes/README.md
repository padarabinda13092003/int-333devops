# Chapter 6: Advanced Ansible

## 1. Introduction to Advanced Ansible

Advanced Ansible focuses on automating complex IT operations using reusable roles, advanced playbooks, variables, facts, handlers, tags, blocks and cloud integration.

It helps DevOps engineers manage large infrastructure environments, deploy applications and automate repetitive administrative tasks.

### Main Topics

1. Ansible Roles.
2. Ansible Command Line Interface (CLI).
3. Advanced Playbooks.
4. Handlers.
5. Environment Variables.
6. Variables and Facts.
7. User Prompts.
8. Tags and Blocks.
9. Ansible with AWS for Application Deployment.

---

## 2. Ansible Roles

Ansible roles are a way of organizing playbooks and related files into reusable structures.

Roles help divide complex automation tasks into smaller, manageable components.

For example, a web server role can contain tasks for installing Nginx, configuring the web server and starting its service.

### Benefits of Ansible Roles

1. Reusability: The same role can be used in multiple projects.
2. Organization: Keeps automation files organized.
3. Maintainability: Makes playbooks easier to maintain.
4. Scalability: Supports large automation projects.
5. Collaboration: Allows teams to share reusable automation components.

### Ansible Role Directory Structure

```text
roles/
  webserver/
    tasks/
      main.yml
    handlers/
      main.yml
    templates/
    files/
    vars/
      main.yml
    defaults/
      main.yml
    meta/
      main.yml
```

### Important Role Directories

| Directory | Purpose |
|---|---|
| `tasks/` | Contains tasks executed by the role. |
| `handlers/` | Contains handlers triggered by notifications. |
| `templates/` | Contains Jinja2 template files. |
| `files/` | Contains static files copied to managed nodes. |
| `vars/` | Contains role variables with higher precedence. |
| `defaults/` | Contains default variables with lower precedence. |
| `meta/` | Contains role metadata and dependencies. |

### Creating an Ansible Role

```bash
ansible-galaxy role init webserver
```

This command creates a standard role directory structure.

### Example Role Task

File: `roles/webserver/tasks/main.yml`

```yaml
---
- name: Install Nginx
  apt:
    name: nginx
    state: present
    update_cache: yes

- name: Start Nginx
  service:
    name: nginx
    state: started
    enabled: yes
```

### Using a Role in a Playbook

```yaml
---
- name: Configure Web Server
  hosts: webservers
  become: yes

  roles:
    - webserver
```

The playbook executes the tasks defined inside the webserver role.

---

## 3. Ansible Command Line Interface (CLI)

Ansible CLI provides commands to execute automation tasks, manage inventory, test connectivity and run playbooks.

### Important Ansible CLI Commands

| Command | Purpose |
|---|---|
| `ansible` | Executes ad-hoc commands. |
| `ansible-playbook` | Executes playbooks. |
| `ansible-inventory` | Displays and manages inventory information. |
| `ansible-galaxy` | Manages roles and collections. |
| `ansible-vault` | Encrypts and decrypts sensitive data. |
| `ansible-config` | Displays and manages configuration. |
| `ansible-doc` | Displays documentation for modules and plugins. |
| `ansible-console` | Provides an interactive Ansible console. |

### Example: Check Connectivity

```bash
ansible all -i inventory -m ping
```

Tests connectivity to all managed hosts.

### Example: Execute a Playbook

```bash
ansible-playbook -i inventory playbook.yml
```

Executes the specified playbook.

### Example: Display Module Documentation

```bash
ansible-doc apt
```

Displays documentation for the apt module.

---

## 4. Ansible Playbooks

An Ansible playbook is a YAML file containing one or more plays and tasks.

Playbooks describe the desired operations that Ansible should perform on managed systems.

### Features of Playbooks

1. Written in YAML.
2. Can contain multiple plays.
3. Support variables and facts.
4. Support handlers and notifications.
5. Allow conditional execution.
6. Support tags for selective execution.
7. Can use reusable roles.

### Example: Web Server Playbook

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

    - name: Start Nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

### Executing a Playbook

```bash
ansible-playbook -i inventory webserver.yml
```

### Checking Playbook Syntax

```bash
ansible-playbook -i inventory webserver.yml --syntax-check
```

### Performing a Dry Run

```bash
ansible-playbook -i inventory webserver.yml --check
```

A dry run previews supported changes without applying them.

---

## 5. Handlers in Ansible

Handlers are special tasks that execute only when notified by another task.

They are commonly used to restart or reload services when configuration files change.

### Why Are Handlers Used?

Suppose an administrator modifies the Nginx configuration file.

Instead of restarting Nginx every time the playbook runs, a handler can restart the service only when the configuration changes.

### Example of Handler

```yaml
---
- name: Configure Nginx
  hosts: webservers
  become: yes

  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present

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

### Explanation

1. Ansible installs Nginx.
2. It copies the configuration file.
3. If the file changes, Ansible triggers the handler.
4. The handler restarts Nginx.
5. If the file does not change, the handler is not triggered.

### Advantages of Handlers

- Avoid unnecessary service restarts.
- Improve automation efficiency.
- Keep service management organized.
- Execute tasks only when notified.

---

## 6. Environment Variables in Ansible

Environment variables are variables defined outside a playbook and made available to processes running on a system.

They can store configuration values such as application environments, paths and connection settings.

### Common Environment Variables

| Variable | Purpose |
|---|---|
| `PATH` | Defines executable search locations. |
| `HOME` | Specifies the user's home directory. |
| `USER` | Specifies the current username. |
| `ANSIBLE_CONFIG` | Specifies the Ansible configuration file. |
| `ANSIBLE_INVENTORY` | Specifies the default inventory source. |
| `ANSIBLE_VAULT_PASSWORD_FILE` | Specifies a Vault password file. |

### Example: Set an Environment Variable

```bash
export APP_ENV=production
```

Defines an environment variable named APP_ENV.

### Example: Display Environment Variable

```bash
echo $APP_ENV
```

Displays its value.

### Using Environment Variables in a Playbook

```yaml
---
- name: Environment Variable Example
  hosts: localhost
  connection: local

  tasks:
    - name: Display application environment
      debug:
        msg: "Environment is {{ lookup('env', 'APP_ENV') }}"
```

The `lookup('env', 'APP_ENV')` expression reads the environment variable from the Ansible controller.

### Passing Environment Variables to Remote Tasks

```yaml
---
- name: Remote Environment Example
  hosts: webservers

  tasks:
    - name: Display application environment
      command: printenv APP_ENV
      environment:
        APP_ENV: production
```

The `environment` keyword sets the environment for the task on the managed node.

---

## 7. Variables in Ansible

Variables store values that can be reused in playbooks.

They make automation flexible because the same playbook can work with different values.

### Types and Sources of Variables

1. Playbook variables.
2. Inventory variables.
3. Host variables.
4. Group variables.
5. Role variables.
6. Default variables.
7. Command-line variables.
8. Registered variables.
9. Facts collected from managed nodes.

### Example of Variables

```yaml
---
- name: Variable Example
  hosts: localhost
  connection: local

  vars:
    username: Chintu
    tool: Ansible

  tasks:
    - name: Display username
      debug:
        msg: "Hello {{ username }}"

    - name: Display tool
      debug:
        msg: "Learning {{ tool }}"
```

### Variable Files

File: `vars.yml`

```yaml
username: Chintu
environment: development
application: nginx
```

### Using Variables from Another File

```yaml
---
- name: Load Variables
  hosts: localhost
  connection: local

  vars_files:
    - vars.yml

  tasks:
    - name: Display application
      debug:
        msg: "{{ application }}"
```

### Passing Variables Through the Command Line

```bash
ansible-playbook playbook.yml -e "environment=production"
```

This passes a variable named environment to the playbook.

### Benefits of Variables

- Avoid hardcoding values.
- Improve reusability.
- Make playbooks flexible.
- Simplify configuration management.
- Support different environments.

---

## 8. Facts in Ansible

Facts are system information automatically collected from managed nodes by Ansible.

They provide details about the operating system, hardware, network, memory and other system properties.

### Examples of Facts

| Fact | Information |
|---|---|
| `ansible_hostname` | System hostname. |
| `ansible_distribution` | Operating system distribution. |
| `ansible_default_ipv4` | Default IPv4 network information. |
| `ansible_processor_vcpus` | Number of virtual CPUs. |
| `ansible_memtotal_mb` | Total system memory in MB. |
| `ansible_architecture` | System architecture. |

### Gathering Facts

```bash
ansible all -i inventory -m setup
```

Collects facts from all managed nodes.

### Example: Display Hostname

```yaml
---
- name: Display Hostname
  hosts: all

  tasks:
    - name: Show hostname
      debug:
        var: ansible_hostname
```

### Example: Display Operating System

```yaml
---
- name: Display OS Information
  hosts: all

  tasks:
    - name: Show operating system
      debug:
        var: ansible_distribution
```

### Facts vs Variables

| Facts | Variables |
|---|---|
| Automatically gathered system information. | Values defined or supplied for automation. |
| Describe managed nodes. | Control playbook behavior and configuration. |
| Gathered using the setup module. | Defined in playbooks, inventories and other sources. |
| Example: hostname. | Example: application_port. |

---

## 9. User Prompts in Ansible

Ansible allows users to enter values during playbook execution.

The `vars_prompt` keyword is used to ask the user for input.

### Why Are User Prompts Used?

- Collect information at runtime.
- Avoid hardcoding values.
- Make playbooks interactive.
- Allow users to provide configuration details.

### Example: Username Prompt

```yaml
---
- name: User Input Example
  hosts: localhost
  connection: local

  vars_prompt:
    - name: username
      prompt: "Enter your username"

  tasks:
    - name: Display username
      debug:
        msg: "Welcome {{ username }}"
```

### Example: Password Prompt

```yaml
---
- name: Password Input Example
  hosts: localhost
  connection: local

  vars_prompt:
    - name: password
      prompt: "Enter your password"
      private: yes

  tasks:
    - name: Display confirmation
      debug:
        msg: "Password received successfully"
```

The `private: yes` option prevents the entered password from being displayed on the terminal.

Passwords should not be printed in logs or debug messages.

---

## 10. Tags in Ansible

Tags are used to select specific tasks or plays for execution.

They allow administrators to run only the required parts of a playbook instead of executing every task.

### Example Playbook with Tags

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

    - name: Check Nginx Status
      command: systemctl status nginx
      tags:
        - check
```

### Execute Specific Tag

```bash
ansible-playbook -i inventory playbook.yml --tags install
```

Executes tasks marked with the install tag.

### Execute Multiple Tags

```bash
ansible-playbook -i inventory playbook.yml --tags "install,start"
```

Executes tasks with either the install or start tag.

### Skip a Tag

```bash
ansible-playbook -i inventory playbook.yml --skip-tags check
```

Skips tasks marked with the check tag.

### List Available Tags

```bash
ansible-playbook -i inventory playbook.yml --list-tags
```

Displays the tags available in the playbook.

### Benefits of Tags

1. Execute selected tasks.
2. Save execution time.
3. Simplify large playbooks.
4. Support selective deployment.
5. Make troubleshooting easier.

---

## 11. Blocks in Ansible

Blocks allow administrators to group multiple tasks together.

They help organize playbooks and support shared conditions, privilege escalation and error handling.

### Main Uses of Blocks

1. Group related tasks.
2. Apply common conditions.
3. Handle task failures.
4. Execute recovery operations.
5. Improve playbook organization.

### Example of Block

```yaml
---
- name: Block Example
  hosts: webservers
  become: yes

  tasks:
    - name: Configure Web Server
      block:
        - name: Install Nginx
          apt:
            name: nginx
            state: present

        - name: Start Nginx
          service:
            name: nginx
            state: started
```

### Block with Rescue and Always

```yaml
---
- name: Error Handling Example
  hosts: localhost
  connection: local

  tasks:
    - name: Demonstrate Error Handling
      block:
        - name: Execute command
          command: /bin/false

      rescue:
        - name: Handle failure
          debug:
            msg: "The task failed. Executing recovery steps."

      always:
        - name: Final task
          debug:
            msg: "This task runs after the block."
```

### Explanation

- `block`: Contains the main tasks.
- `rescue`: Executes when a task in the block fails.
- `always`: Executes after the block and its recovery handling.

---

## 12. Ansible with AWS

Ansible can automate the configuration and management of applications running on Amazon Web Services (AWS).

It can work with AWS services to provision infrastructure, configure servers and deploy applications.

### AWS Services Commonly Used with Ansible

| AWS Service | Purpose |
|---|---|
| EC2 | Virtual server hosting. |
| S3 | Object storage. |
| VPC | Network isolation. |
| IAM | Identity and access management. |
| Security Groups | Network traffic control. |
| EBS | Block storage for EC2 instances. |

### Requirements

1. AWS account.
2. AWS CLI.
3. Ansible installed.
4. AWS credentials configured securely.
5. Appropriate IAM permissions.
6. Required AWS Ansible collection installed.

### Install AWS CLI

```bash
sudo apt install awscli -y
```

### Check AWS CLI Version

```bash
aws --version
```

### Configure AWS Credentials

```bash
aws configure
```

This command prompts for AWS access credentials, default region and output format.

For production, prefer IAM roles or other secure temporary credential mechanisms rather than storing long-lived access keys.

### Verify AWS Identity

```bash
aws sts get-caller-identity
```

Displays the AWS identity associated with the active credentials.

### Install AWS Ansible Collection

```bash
ansible-galaxy collection install amazon.aws
```

Installs the Amazon AWS collection for Ansible.

### Example: Launch EC2 Instance

The following example uses the `amazon.aws.ec2_instance` module.

```yaml
---
- name: Launch AWS EC2 Instance
  hosts: localhost
  connection: local
  gather_facts: false

  tasks:
    - name: Create EC2 instance
      amazon.aws.ec2_instance:
        name: Ansible-Web-Server
        key_name: my-key
        instance_type: t2.micro
        image_id: ami-xxxxxxxx
        region: ap-south-1
        wait: yes
        state: running
```

Replace the example AMI ID and key name with valid values for your AWS region and account. Ensure that the configured credentials have the required permissions.

### Explanation

- `name`: Name of the EC2 instance.
- `key_name`: EC2 SSH key pair name.
- `instance_type`: Defines the EC2 instance type.
- `image_id`: Specifies the Amazon Machine Image.
- `region`: Specifies the AWS region.
- `state: running`: Ensures that the instance is running.

### Deploying an Application on EC2

After provisioning an EC2 instance, Ansible can connect to it and install application software.

Example:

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

    - name: Copy website
      copy:
        src: index.html
        dest: /var/www/html/index.html
```

This playbook installs Nginx, starts the service and copies a website file to the remote server.

---

## 13. Ansible Vault

Ansible Vault is a feature used to encrypt sensitive information such as passwords, API keys and other confidential variables.

It helps protect sensitive data stored in Ansible project files.

### Benefits

1. Protects confidential information.
2. Encrypts sensitive YAML files.
3. Supports secure automation workflows.
4. Helps prevent accidental exposure of credentials.

### Create Encrypted File

```bash
ansible-vault create secrets.yml
```

Creates a new encrypted file.

### Encrypt Existing File

```bash
ansible-vault encrypt vars.yml
```

Encrypts an existing file.

### View Encrypted File

```bash
ansible-vault view secrets.yml
```

Displays the decrypted contents after authentication.

### Edit Encrypted File

```bash
ansible-vault edit secrets.yml
```

Opens the encrypted file for editing.

### Decrypt File

```bash
ansible-vault decrypt secrets.yml
```

Decrypts the file.

### Run Playbook Using Vault

```bash
ansible-playbook playbook.yml --ask-vault-pass
```

Prompts for the Vault password before executing the playbook.

---

## 14. Advantages of Advanced Ansible

1. **Reusability:** Roles allow automation tasks to be reused across projects.
2. **Flexibility:** Variables make playbooks adaptable to different environments.
3. **Efficiency:** Handlers prevent unnecessary service restarts.
4. **Security:** Ansible Vault protects sensitive information.
5. **Scalability:** Ansible can manage multiple servers.
6. **Selective Execution:** Tags allow specific tasks to run.
7. **Error Handling:** Blocks, rescue and always help manage failures.
8. **Cloud Automation:** Ansible can automate AWS infrastructure and application configuration.

## 15. Disadvantages of Advanced Ansible

1. Complex playbooks can become difficult to maintain.
2. Large automation environments require careful organization.
3. Incorrect inventory or SSH configuration can cause connection failures.
4. Sensitive credentials must be managed securely.
5. Debugging complex roles and variable precedence can be challenging.
6. Cloud automation requires suitable IAM permissions and provider configuration.

---

## 16. Difference Between Important Ansible Concepts

### Roles vs Playbooks

| Roles | Playbooks |
|---|---|
| Organize reusable automation components. | Define automation tasks and execution. |
| Follow a standard directory structure. | Written as YAML files. |
| Can be included in playbooks. | Can execute roles and tasks. |
| Improve reusability. | Define what automation should happen. |

### Variables vs Facts

| Variables | Facts |
|---|---|
| Store user-defined or supplied values. | Store information gathered from managed nodes. |
| Can be defined in multiple locations. | Usually gathered automatically. |
| Example: application_port. | Example: ansible_hostname. |

### Handlers vs Tasks

| Handlers | Tasks |
|---|---|
| Run when notified. | Run according to playbook execution. |
| Commonly restart or reload services. | Perform regular operations. |
| Usually triggered by changes. | Execute normally when reached. |

### Tags vs Blocks

| Tags | Blocks |
|---|---|
| Select tasks for execution. | Group related tasks. |
| Help execute specific operations. | Help organize tasks and handle errors. |
| Used with `--tags` and `--skip-tags`. | Can contain `block`, `rescue` and `always`. |

---

## 17. Important Interview Questions and Answers

### Q1. What are Ansible Roles?

Ansible roles are reusable structures that organize tasks, variables, handlers, templates and files into separate directories.

### Q2. Why are roles used in Ansible?

Roles improve reusability, organization, scalability and maintainability of automation projects.

### Q3. What is Ansible Galaxy?

Ansible Galaxy is a platform and command-line tool used to discover, download and manage Ansible roles and collections.

### Q4. What are handlers in Ansible?

Handlers are special tasks that execute when notified by another task, commonly to restart or reload services after configuration changes.

### Q5. What are environment variables?

Environment variables are values defined outside a playbook that can be accessed by processes and automation tasks.

### Q6. What are facts in Ansible?

Facts are system information collected from managed nodes, such as hostname, operating system, memory and network details.

### Q7. What is the difference between variables and facts?

Variables are values defined or supplied for automation, while facts are system information collected from managed nodes.

### Q8. What is vars_prompt?

`vars_prompt` is used to ask users to enter values during playbook execution.

### Q9. What are tags in Ansible?

Tags allow administrators to select specific tasks or plays for execution.

### Q10. What are blocks in Ansible?

Blocks group related tasks and support shared conditions and error handling through block, rescue and always sections.

### Q11. What is Ansible Vault?

Ansible Vault is a feature used to encrypt sensitive information such as passwords and API keys.

### Q12. How can Ansible work with AWS?

Ansible can use AWS collections and modules to provision and manage cloud resources, configure EC2 instances and deploy applications.

### Q13. What is the purpose of the rescue section?

The rescue section executes recovery tasks when a task inside a block fails.

### Q14. What is the purpose of the always section?

The always section executes after a block, regardless of whether its tasks succeed or fail, subject to normal playbook control flow.

### Q15. What is the difference between Ansible and Ansible Galaxy?

Ansible is an automation tool, while Ansible Galaxy is used to discover and manage reusable roles and collections.

---

## 18. Important Exam Revision Table

| Topic | Key Point |
|---|---|
| Ansible Roles | Reusable automation structures. |
| Ansible CLI | Command-line automation interface. |
| Playbooks | YAML automation files. |
| Handlers | Tasks triggered by notifications. |
| Environment Variables | External configuration values. |
| Variables | Store reusable values. |
| Facts | Information collected from managed nodes. |
| vars_prompt | Collects user input. |
| Tags | Select specific tasks for execution. |
| Blocks | Group tasks and support error handling. |
| Rescue | Handles task failures. |
| Always | Executes after block processing. |
| Ansible Vault | Encrypts sensitive information. |
| AWS Collection | Provides AWS automation modules. |
| EC2 | AWS virtual machine service. |

**End of Chapter 6 – Advanced Ansible**
