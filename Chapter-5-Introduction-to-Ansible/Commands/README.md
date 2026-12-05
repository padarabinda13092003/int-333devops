# Chapter 5: Introduction to Ansible

## Practical Commands

## 1. System Preparation Commands

### 1. Update Package List

```bash
sudo apt update
```

Description: Updates the Ubuntu package repository information.

### 2. Upgrade Installed Packages

```bash
sudo apt upgrade -y
```

Description: Upgrades installed packages to available versions.

### 3. Check Python Version

```bash
python3 --version
```

Description: Checks whether Python 3 is installed.

### 4. Install Python

```bash
sudo apt install python3 -y
```

Description: Installs Python 3.

### 5. Install SSH Client

```bash
sudo apt install openssh-client -y
```

Description: Installs the SSH client required for connecting to remote Linux servers.

---

## 2. Ansible Installation Commands

### 6. Install Ansible

```bash
sudo apt install ansible -y
```

Description: Installs Ansible on Ubuntu.

### 7. Check Ansible Version

```bash
ansible --version
```

Description: Displays the installed Ansible version and configuration details.

### 8. Display Ansible Help

```bash
ansible --help
```

Description: Displays available Ansible command options.

### 9. Check Ansible Configuration

```bash
ansible-config dump
```

Description: Displays the active Ansible configuration settings.

### 10. Display Configuration File Path

```bash
ansible --version
```

Description: Displays the configuration file path if Ansible has detected one.

---

## 3. Ansible Project Setup Commands

### 11. Create Project Directory

```bash
mkdir ansible-project
```

Description: Creates a directory for the Ansible project.

### 12. Enter Project Directory

```bash
cd ansible-project
```

Description: Moves into the project directory.

### 13. Create Inventory File

```bash
touch inventory
```

Description: Creates a file to store managed node information.

### 14. Create Playbook File

```bash
touch playbook.yml
```

Description: Creates a YAML file for Ansible tasks.

### 15. Create Ansible Configuration File

```bash
touch ansible.cfg
```

Description: Creates a file for project-specific Ansible settings.

### 16. List Project Files

```bash
ls -la
```

Description: Displays files and directories in the current location.

---

## 4. Inventory Management Commands

### 17. Open Inventory File

```bash
nano inventory
```

Description: Opens the inventory file for editing.

### 18. Example Inventory Configuration

```ini
[webservers]
192.168.1.10
192.168.1.11

[databases]
192.168.1.20
```

Description: Defines two groups of managed hosts.

Note: Replace these example IP addresses with the actual addresses of your managed machines.

### 19. Display Inventory File

```bash
cat inventory
```

Description: Displays the inventory configuration.

### 20. List All Inventory Hosts

```bash
ansible all -i inventory --list-hosts
```

Description: Displays all hosts defined in the inventory.

### 21. List Web Servers

```bash
ansible webservers -i inventory --list-hosts
```

Description: Displays hosts belonging to the webservers group.

### 22. List Database Servers

```bash
ansible databases -i inventory --list-hosts
```

Description: Displays hosts belonging to the databases group.

### 23. Check Inventory Graph

```bash
ansible-inventory -i inventory --graph
```

Description: Displays the inventory structure in a graphical tree format.

### 24. Display Inventory Details

```bash
ansible-inventory -i inventory --list
```

Description: Displays inventory information in JSON format.

---

## 5. SSH Connection Commands

### 25. Connect to Remote Server

```bash
ssh username@192.168.1.10
```

Description: Connects to a remote Linux server using SSH.

### 26. Generate SSH Key

```bash
ssh-keygen
```

Description: Generates an SSH key pair.

### 27. Copy SSH Public Key

```bash
ssh-copy-id username@192.168.1.10
```

Description: Adds the public SSH key to the remote user's authorized keys.

### 28. Test SSH Connection

```bash
ssh username@192.168.1.10
```

Description: Tests whether SSH access to the remote server works.

### 29. Exit Remote Server

```bash
exit
```

Description: Ends the current SSH session.

Note: Replace `username` and the example IP address with actual server details.

---

## 6. Ansible Connectivity Commands

### 30. Test All Hosts

```bash
ansible all -i inventory -m ping
```

Description: Tests Ansible connectivity to all managed hosts using the ping module.

### 31. Test Web Servers

```bash
ansible webservers -i inventory -m ping
```

Description: Tests connectivity to the webservers group.

### 32. Test Database Servers

```bash
ansible databases -i inventory -m ping
```

Description: Tests connectivity to the databases group.

### 33. Test with a Specific User

```bash
ansible all -i inventory -m ping -u ubuntu
```

Description: Connects using the specified remote username.

### 34. Use a Private SSH Key

```bash
ansible all -i inventory -m ping --private-key ~/.ssh/id_rsa
```

Description: Uses the specified private key for SSH authentication.

---

## 7. Ansible Ad-Hoc Commands

Ad-hoc commands execute individual tasks without creating a playbook.

### 35. Check Remote Uptime

```bash
ansible all -i inventory -m command -a "uptime"
```

Description: Displays system uptime on all managed hosts.

### 36. Check Disk Space

```bash
ansible all -i inventory -m command -a "df -h"
```

Description: Displays disk usage on managed hosts.

### 37. Check Memory Usage

```bash
ansible all -i inventory -m command -a "free -h"
```

Description: Displays memory usage.

### 38. Display Hostname

```bash
ansible all -i inventory -m command -a "hostname"
```

Description: Displays the hostname of each managed machine.

### 39. Check Current User

```bash
ansible all -i inventory -m command -a "whoami"
```

Description: Displays the current remote user.

### 40. Check Operating System Information

```bash
ansible all -i inventory -m command -a "uname -a"
```

Description: Displays operating system and kernel information.

### 41. Execute Shell Command

```bash
ansible all -i inventory -m shell -a "echo Hello Ansible"
```

Description: Executes a command through the remote shell.

---

## 8. Common Ansible Module Commands

### 42. Install Nginx

```bash
ansible webservers -i inventory -m apt -a "name=nginx state=present" -b
```

Description: Installs Nginx on all web servers.

### 43. Remove Nginx

```bash
ansible webservers -i inventory -m apt -a "name=nginx state=absent" -b
```

Description: Removes Nginx from managed web servers.

### 44. Start Nginx Service

```bash
ansible webservers -i inventory -m service -a "name=nginx state=started" -b
```

Description: Starts the Nginx service.

### 45. Stop Nginx Service

```bash
ansible webservers -i inventory -m service -a "name=nginx state=stopped" -b
```

Description: Stops the Nginx service.

### 46. Enable Nginx at Boot

```bash
ansible webservers -i inventory -m service -a "name=nginx enabled=yes" -b
```

Description: Enables Nginx to start automatically during system boot.

### 47. Create Directory

```bash
ansible all -i inventory -m file -a "path=/tmp/ansible-demo state=directory" -b
```

Description: Creates a directory on managed nodes.

### 48. Create Empty File

```bash
ansible all -i inventory -m file -a "path=/tmp/demo.txt state=touch" -b
```

Description: Creates an empty file.

### 49. Delete File

```bash
ansible all -i inventory -m file -a "path=/tmp/demo.txt state=absent" -b
```

Description: Deletes the specified file.

### 50. Create User

```bash
ansible all -i inventory -m user -a "name=devuser state=present" -b
```

Description: Creates a user named devuser.

### 51. Copy File to Remote Server

```bash
ansible all -i inventory -m copy -a "src=hello.txt dest=/tmp/hello.txt" -b
```

Description: Copies a local file to managed nodes.

Note: Create `hello.txt` in the current project directory before running this command.

---

## 9. Ansible Playbook Commands

### 52. Create Playbook

```bash
touch playbook.yml
```

Description: Creates an Ansible playbook file.

### 53. Open Playbook

```bash
nano playbook.yml
```

Description: Opens the playbook for editing.

### 54. Example Nginx Installation Playbook

```yaml
---
- name: Install and Start Nginx
  hosts: webservers
  become: yes

  tasks:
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

Description: Installs Nginx and ensures that its service is running and enabled at boot.

### 55. Execute Playbook

```bash
ansible-playbook -i inventory playbook.yml
```

Description: Executes the playbook against the specified inventory.

### 56. Execute Playbook with Privilege Escalation

```bash
ansible-playbook -i inventory playbook.yml --become
```

Description: Runs playbook tasks with elevated privileges where required.

### 57. Check Playbook Syntax

```bash
ansible-playbook -i inventory playbook.yml --syntax-check
```

Description: Checks the playbook for YAML and Ansible syntax errors.

### 58. Perform Dry Run

```bash
ansible-playbook -i inventory playbook.yml --check
```

Description: Runs the playbook in check mode to preview potential changes.

### 59. Display Playbook Tasks

```bash
ansible-playbook -i inventory playbook.yml --list-tasks
```

Description: Lists the tasks defined in the playbook.

### 60. Display Target Hosts

```bash
ansible-playbook -i inventory playbook.yml --list-hosts
```

Description: Displays the hosts targeted by the playbook.

### 61. Execute a Specific Tag

```bash
ansible-playbook -i inventory playbook.yml --tags install
```

Description: Executes tasks marked with the install tag.

---

## 10. Ansible Configuration Commands

### 62. Create Configuration File

```bash
touch ansible.cfg
```

Description: Creates an Ansible configuration file.

### 63. Open Configuration File

```bash
nano ansible.cfg
```

Description: Opens the configuration file for editing.

### 64. Example Configuration

```ini
[defaults]
inventory = ./inventory
host_key_checking = False
retry_files_enabled = False
```

Description: Sets the default inventory file and other Ansible settings.

Security note: Disabling host key checking is convenient in temporary lab environments, but it removes an SSH host authenticity check. Avoid it in production.

### 65. Check Configuration

```bash
ansible-config view
```

Description: Displays the active configuration file contents.

### 66. Display Effective Configuration

```bash
ansible-config dump
```

Description: Displays the effective Ansible configuration settings.

---

## 11. Ansible Facts Commands

### 67. Gather Facts from All Hosts

```bash
ansible all -i inventory -m setup
```

Description: Collects system information from all managed nodes.

### 68. Display Hostname Fact

```bash
ansible all -i inventory -m setup -a "filter=ansible_hostname"
```

Description: Displays hostname information.

### 69. Display Operating System Fact

```bash
ansible all -i inventory -m setup -a "filter=ansible_distribution"
```

Description: Displays operating system distribution information.

### 70. Display IP Address Fact

```bash
ansible all -i inventory -m setup -a "filter=ansible_default_ipv4"
```

Description: Displays default IPv4 network information.

---

## 12. Ansible Variables and Debug Commands

### 71. Create Variables File

```bash
touch vars.yml
```

Description: Creates a YAML file for storing variables.

### 72. Open Variables File

```bash
nano vars.yml
```

Description: Opens the variables file.

### 73. Example Variable Configuration

```yaml
app_name: nginx
app_port: 80
environment: development
```

Description: Defines application-related variables.

### 74. Create Debug Playbook

```bash
nano debug.yml
```

Description: Creates a playbook for displaying variable values.

### 75. Example Debug Playbook

```yaml
---
- name: Display Variables
  hosts: localhost
  connection: local

  vars:
    username: devops
    tool: Ansible

  tasks:
    - name: Display username
      debug:
        msg: "Username is {{ username }}"

    - name: Display tool
      debug:
        var: tool
```

Description: Displays variable values using the debug module.

### 76. Run Debug Playbook

```bash
ansible-playbook debug.yml
```

Description: Executes the debug playbook locally.

---

## 13. Ansible with Vagrant Commands

### 77. Install Vagrant

```bash
sudo apt install vagrant -y
```

Description: Installs Vagrant on Ubuntu if the package is available in the configured repositories.

### 78. Check Vagrant Version

```bash
vagrant --version
```

Description: Displays the installed Vagrant version.

### 79. Create Vagrant Project Directory

```bash
mkdir vagrant-ansible
```

Description: Creates a project directory for Vagrant and Ansible.

### 80. Enter Project Directory

```bash
cd vagrant-ansible
```

Description: Moves into the project directory.

### 81. Initialize Vagrant

```bash
vagrant init ubuntu/jammy64
```

Description: Creates a Vagrantfile using the Ubuntu Jammy base box.

### 82. Start Virtual Machine

```bash
vagrant up
```

Description: Creates and starts the virtual machine using the configured provider.

### 83. Check Virtual Machine Status

```bash
vagrant status
```

Description: Displays the status of the Vagrant virtual machine.

### 84. Connect to Virtual Machine

```bash
vagrant ssh
```

Description: Opens an SSH session to the virtual machine.

### 85. Stop Virtual Machine

```bash
vagrant halt
```

Description: Stops the virtual machine.

### 86. Restart Virtual Machine

```bash
vagrant reload
```

Description: Restarts the virtual machine.

### 87. Delete Virtual Machine

```bash
vagrant destroy
```

Description: Removes the virtual machine created by Vagrant. It asks for confirmation by default.

---

## 14. Ansible Troubleshooting Commands

### 88. Check Ansible Version

```bash
ansible --version
```

Description: Checks the Ansible installation and version.

### 89. Check Inventory Syntax

```bash
ansible-inventory -i inventory --list
```

Description: Checks whether Ansible can parse the inventory file.

### 90. Check Playbook Syntax

```bash
ansible-playbook -i inventory playbook.yml --syntax-check
```

Description: Identifies syntax errors in the playbook.

### 91. Run Ansible in Verbose Mode

```bash
ansible all -i inventory -m ping -vvv
```

Description: Displays detailed execution and connection information.

### 92. Check SSH Connectivity

```bash
ssh username@192.168.1.10
```

Description: Tests direct SSH connectivity to a managed node.

### 93. Display Ansible Configuration

```bash
ansible-config dump
```

Description: Displays effective configuration settings.

### 94. Check Python on Remote Host

```bash
ansible all -i inventory -m command -a "python3 --version"
```

Description: Checks Python 3 availability on managed nodes.

---

## 15. Important Ansible Command Summary

| Command | Description |
|---|---|
| `ansible --version` | Checks Ansible version. |
| `ansible --help` | Displays command help. |
| `ansible all -i inventory --list-hosts` | Lists inventory hosts. |
| `ansible-inventory -i inventory --graph` | Displays inventory groups. |
| `ansible all -i inventory -m ping` | Tests Ansible connectivity. |
| `ansible all -i inventory -m setup` | Collects system facts. |
| `ansible-playbook -i inventory playbook.yml` | Executes a playbook. |
| `ansible-playbook playbook.yml --syntax-check` | Checks playbook syntax. |
| `ansible-playbook playbook.yml --check` | Performs a dry run. |
| `ansible-config dump` | Displays configuration settings. |
| `vagrant up` | Starts a virtual machine. |
| `vagrant ssh` | Connects to a virtual machine. |
| `vagrant halt` | Stops a virtual machine. |
| `vagrant destroy` | Deletes a virtual machine. |

---

## 16. Important Practical Notes

1. Install Ansible on the control node before running automation tasks.
2. Configure SSH access to Linux managed nodes.
3. Maintain correct IP addresses and usernames in the inventory.
4. Use the ping module to test Ansible connectivity.
5. Use YAML indentation carefully when writing playbooks.
6. Run syntax checks before executing playbooks.
7. Use `become: yes` when tasks require administrative privileges.
8. Use check mode to preview supported changes before applying them.
9. Do not store passwords or private SSH keys in public GitHub repositories.
10. Vagrant requires a suitable virtualization provider to create virtual machines.
11. Replace example IP addresses and usernames with actual environment details.
12. Commands using Ubuntu's `apt` module are intended for Debian-based managed nodes.

**End of Chapter 5 – Ansible Commands**
