# Chapter 5: Introduction to Ansible

## 1. Introduction to Ansible

**Ansible** is an open-source automation and configuration management tool used to automate IT tasks such as software installation, server configuration, application deployment, and infrastructure management.

Ansible helps system administrators and DevOps engineers manage multiple servers from a central control machine.

### Key Features of Ansible

1. **Agentless:** Ansible does not require an agent to be installed on managed nodes.
2. **Simple:** It uses YAML, which is easy to read and understand.
3. **Open Source:** Ansible is freely available.
4. **Idempotent:** Running the same playbook repeatedly should maintain the desired state without making unnecessary changes.
5. **Secure:** It commonly uses SSH for Linux server communication.
6. **Automation:** It automates repetitive tasks such as configuration and deployment.
7. **Cross-platform:** It supports Linux, Windows and other managed environments through suitable connection methods.

### Real-World Example

Suppose a company manages 100 Linux servers. Installing Nginx manually on every server would take considerable time.

Using Ansible, an administrator can write one playbook and install Nginx on all 100 servers automatically.

---

## 2. Configuration Management

Configuration management is the process of maintaining computer systems, servers, and software in a consistent and desired state.

It helps ensure that all systems have the correct software, settings, services, and configurations.

### Main Activities

- Installing and updating software.
- Managing users and permissions.
- Configuring network settings.
- Managing services.
- Deploying applications.
- Maintaining system consistency.

### Benefits

1. Reduces manual work.
2. Saves time.
3. Minimizes human errors.
4. Improves consistency.
5. Makes infrastructure easier to manage.
6. Supports automation and scalability.

### Examples of Configuration Management Tools

| Tool | Description |
|---|---|
| Ansible | Agentless automation and configuration management. |
| Puppet | Configuration management using manifests. |
| Chef | Configuration management using recipes and cookbooks. |
| SaltStack | Automation and remote execution platform. |
| CFEngine | Automated configuration management tool. |

---

## 3. How Ansible Works

Ansible follows a simple architecture in which a control node manages multiple managed nodes.

The administrator writes instructions in an Ansible playbook. Ansible connects to the target machines and executes the required tasks.

### Working Process

1. The administrator creates an inventory file containing the target server information.
2. The administrator writes a playbook in YAML format.
3. Ansible reads the inventory and playbook.
4. Ansible connects to managed nodes, commonly through SSH for Linux systems.
5. Ansible executes the required modules.
6. The managed nodes reach the desired configuration state.
7. Ansible displays the execution results.

### Example

An administrator wants to install Apache on three Ubuntu servers.

Ansible reads the server addresses from the inventory file, connects to the servers and executes the package installation task.

---

## 4. Modern Infrastructure Management

Modern infrastructure management involves managing servers, networks, applications, storage, and cloud resources using automation.

Traditional infrastructure management depends heavily on manual configuration. Modern infrastructure management uses automation tools such as Ansible, Terraform, and Kubernetes.

### Traditional vs Modern Infrastructure Management

| Traditional Infrastructure | Modern Infrastructure |
|---|---|
| Manual configuration | Automated configuration |
| Time-consuming | Faster execution |
| More human errors | Reduced human errors |
| Difficult to scale | Easier to scale |
| Repetitive manual tasks | Reusable automation |
| Limited consistency | Consistent configurations |

### Role of Ansible in Modern Infrastructure

- Automates server configuration.
- Deploys applications.
- Manages cloud infrastructure configurations.
- Installs and updates software.
- Supports continuous integration and continuous delivery workflows.
- Helps maintain consistent environments.

---

## 5. Ansible and Red Hat

Ansible was originally developed by Michael DeHaan and released as an open-source automation project.

Red Hat acquired Ansible in 2015.

Red Hat provides enterprise automation products and services based on Ansible technology.

### Ansible Automation Platform

Red Hat Ansible Automation Platform provides enterprise automation capabilities.

It helps organizations manage automation across large and complex IT environments.

### Important Points

1. Ansible is an open-source automation tool.
2. Red Hat acquired Ansible in 2015.
3. Ansible uses YAML for playbooks.
4. It supports agentless automation.
5. Red Hat provides enterprise automation solutions based on Ansible.

---

## 6. Ansible Architecture

Ansible architecture consists of a control node, managed nodes, inventory, modules, plugins, playbooks and configuration files.

### Main Components

**1. Control Node**

The machine where Ansible is installed and from which automation tasks are executed.

**2. Managed Nodes**

The remote machines controlled by Ansible. These may include servers, virtual machines and cloud instances.

**3. Inventory**

A file that contains information about managed hosts and groups.

**4. Modules**

Small programs used by Ansible to perform specific tasks, such as installing packages, creating users and managing services.

**5. Playbooks**

YAML files containing instructions that define which tasks Ansible should execute.

**6. Plugins**

Extensions that add functionality to Ansible, such as connection handling, logging and data transformation.

**7. Facts**

Information collected from managed nodes, such as operating system details, IP addresses and memory.

**8. Ansible Configuration File**

The `ansible.cfg` file contains settings that control Ansible's behavior.

### Architecture Flow

```text
              Administrator
                    |
                    |
              Control Node
              (Ansible)
                    |
             Inventory File
                    |
               Playbook
                    |
              SSH Connection
                    |
          ---------------------
          |         |         |
       Server 1  Server 2  Server 3
          |         |         |
       Managed   Managed   Managed
         Node      Node      Node
```

---

## 7. Ansible vs Shell Scripts

Shell scripts are programs written using shell commands to automate tasks in Linux and Unix environments.

Ansible is an automation platform that manages configurations and executes tasks across multiple machines.

### Differences

| Shell Scripts | Ansible |
|---|---|
| Written using shell commands. | Uses YAML playbooks. |
| Often requires more scripting logic. | Provides ready-made modules. |
| Can be difficult to maintain at scale. | Supports reusable roles and playbooks. |
| Idempotency must usually be handled by the script author. | Many built-in modules support idempotent operations. |
| Remote execution requires additional setup or tools. | Supports remote management through connection plugins. |
| Error handling must be implemented in scripts. | Provides structured task results and error handling. |

### Example: Installing Nginx Using a Shell Script

```bash
#!/bin/bash

sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
```

### Example: Installing Nginx Using Ansible

```yaml
---
- name: Install Nginx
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

**Explanation:** The Ansible playbook uses modules to install and manage Nginx on all hosts in the `webservers` group.

---

## 8. Installing Ansible

Ansible can be installed on a Linux control node using the system package manager or other supported installation methods.

### Requirements

- Linux operating system or another supported control-node environment.
- Python support.
- Internet connection for package installation.
- SSH access to remote Linux managed nodes.
- Appropriate permissions on managed nodes.

### Installation on Ubuntu

Update the package list:

```bash
sudo apt update
```

Install Ansible:

```bash
sudo apt install ansible -y
```

Check the installed version:

```bash
ansible --version
```

### Verify Python

```bash
python3 --version
```

### Install SSH Client

```bash
sudo apt install openssh-client -y
```

### Important Point

Ansible is installed on the control node. It does not normally require an Ansible agent on Linux managed nodes.

---

## 9. Ansible Inventory

An inventory is a file that contains information about the managed nodes Ansible controls.

It tells Ansible which servers to connect to and how those servers are organized.

Inventory files can be written in INI or YAML format.

### Example of INI Inventory

```ini
[webservers]
192.168.1.10
192.168.1.11

[databases]
192.168.1.20

[production]
192.168.1.10
192.168.1.20
```

### Explanation

- `[webservers]` is a group of web servers.
- `[databases]` is a group of database servers.
- `[production]` is a group containing production servers.
- IP addresses identify the managed machines.

### Example of YAML Inventory

```yaml
all:
  children:
    webservers:
      hosts:
        web1:
          ansible_host: 192.168.1.10
        web2:
          ansible_host: 192.168.1.11

    databases:
      hosts:
        db1:
          ansible_host: 192.168.1.20
```

### Why Is Inventory Important?

1. It identifies managed nodes.
2. It organizes servers into groups.
3. It makes large infrastructure easier to manage.
4. It allows tasks to target specific groups.
5. It supports host-specific connection variables.

### Static and Dynamic Inventory

| Static Inventory | Dynamic Inventory |
|---|---|
| Hosts are manually defined. | Hosts are discovered from external sources. |
| Usually stored in INI or YAML files. | Often uses inventory plugins or scripts. |
| Suitable for smaller environments. | Useful for changing cloud environments. |
| Requires manual updates. | Can retrieve updated host information automatically. |

---

## 10. Ansible Modules

Modules are small programs that Ansible uses to perform specific operations on managed nodes.

Ansible provides many built-in modules.

### Common Modules

| Module | Purpose |
|---|---|
| `ping` | Tests Ansible connectivity. |
| `apt` | Manages packages on Debian-based systems. |
| `yum` | Manages packages on systems using YUM. |
| `dnf` | Manages packages on systems using DNF. |
| `service` | Manages system services. |
| `copy` | Copies files to managed nodes. |
| `file` | Manages files and directories. |
| `user` | Manages user accounts. |
| `command` | Executes commands on managed nodes. |
| `shell` | Executes commands through a shell. |
| `debug` | Displays messages and variable values. |

### Example: Ping Module

```bash
ansible all -i inventory -m ping
```

This checks whether Ansible can communicate with all hosts in the inventory.

### Example: Command Module

```bash
ansible all -i inventory -m command -a "uptime"
```

This executes the uptime command on all managed hosts.

---

## 11. Ansible Playbooks

A playbook is a YAML file that contains a sequence of tasks Ansible executes on managed nodes.

Playbooks are used to automate complex configuration and deployment operations.

### Main Elements of a Playbook

- `name`: Describes the play or task.
- `hosts`: Specifies the target hosts.
- `become`: Enables privilege escalation.
- `tasks`: Defines the operations to perform.
- `vars`: Defines variables.
- `handlers`: Defines actions triggered by notifications.

### Example Playbook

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

### Explanation

1. `name` identifies the playbook.
2. `hosts` specifies the webservers group.
3. `become: yes` enables privilege escalation.
4. The first task installs Nginx.
5. The second task starts Nginx and enables it at boot.

---

## 12. Ansible with Vagrant

Vagrant is an open-source tool used to create and manage virtual machine environments.

It helps developers create consistent development and testing environments.

Ansible can be integrated with Vagrant to automatically configure virtual machines.

### What Is Vagrant?

Vagrant automates the creation and configuration of virtual machines using a configuration file called `Vagrantfile`.

It commonly works with providers such as VirtualBox.

### Benefits of Using Ansible with Vagrant

1. Automates virtual machine configuration.
2. Creates repeatable development environments.
3. Reduces manual installation work.
4. Makes testing easier.
5. Helps maintain consistency between development environments.

### How They Work Together

1. Vagrant creates a virtual machine.
2. Vagrant starts the virtual machine.
3. Ansible connects to the virtual machine.
4. Ansible executes the provisioning tasks.
5. Required software and configurations are installed.

### Example Vagrantfile

```ruby
Vagrant.configure("2") do |config|

  config.vm.box = "ubuntu/jammy64"

  config.vm.network "private_network",
    ip: "192.168.56.10"

  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "playbook.yml"
  end

end
```

### Example Ansible Playbook

```yaml
---
- name: Configure Vagrant VM
  hosts: all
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
```

### Important Vagrant Commands

```bash
vagrant init ubuntu/jammy64
```

Initializes a Vagrant project.

```bash
vagrant up
```

Creates and starts the virtual machine.

```bash
vagrant ssh
```

Connects to the virtual machine.

```bash
vagrant halt
```

Stops the virtual machine.

```bash
vagrant reload
```

Restarts the virtual machine.

```bash
vagrant destroy
```

Deletes the virtual machine.

```bash
vagrant status
```

Displays the current virtual machine status.

---

## 13. Advantages of Ansible

1. **Agentless Architecture:** No Ansible agent is normally required on Linux managed nodes.
2. **Easy to Learn:** YAML makes playbooks readable.
3. **Automation:** Reduces repetitive manual tasks.
4. **Scalability:** Manages multiple servers from one control node.
5. **Consistency:** Helps maintain the same configuration across systems.
6. **Open Source:** Available as an open-source automation tool.
7. **Integration:** Works with cloud platforms and DevOps tools.
8. **Idempotency:** Helps maintain the desired system state.

## 14. Disadvantages of Ansible

1. **SSH Dependency:** Linux remote management commonly depends on SSH connectivity.
2. **Performance:** Large automation jobs can take time depending on network and configuration.
3. **Debugging:** Complex playbooks can be difficult to troubleshoot.
4. **Learning Curve:** Advanced concepts such as roles, variables and templates require practice.
5. **Control Node Dependency:** Automation execution depends on the availability of the control node.
6. **Large Environments:** Complex enterprise environments may require additional automation infrastructure and management.

---

## 15. Ansible vs Puppet vs Chef

| Feature | Ansible | Puppet | Chef |
|---|---|---|---|
| Language | YAML | Puppet DSL | Ruby-based DSL |
| Architecture | Agentless by default | Agent-based architecture commonly used | Client-server architecture commonly used |
| Communication | SSH or other connection methods | Commonly uses agent-server communication | Commonly uses client-server communication |
| Learning | Relatively easy | Requires learning Puppet DSL | Requires Ruby knowledge |
| Configuration | Playbooks | Manifests | Recipes |
| Main Purpose | Automation and configuration management | Configuration management | Configuration management |

---

## 16. Important Interview Questions and Answers

### Q1. What is Ansible?

Ansible is an open-source automation and configuration management tool used to automate server configuration, application deployment and infrastructure management.

### Q2. Why is Ansible called agentless?

Ansible is called agentless because it does not normally require a separate Ansible agent to be installed on Linux managed nodes. It commonly uses SSH to communicate with them.

### Q3. What is an Ansible control node?

A control node is the machine where Ansible is installed and from which automation tasks are executed.

### Q4. What are managed nodes?

Managed nodes are the remote systems controlled by Ansible.

### Q5. What is an inventory file?

An inventory file contains the IP addresses, hostnames and groups of managed machines.

### Q6. What is a playbook?

A playbook is a YAML file containing instructions and tasks that Ansible executes on managed nodes.

### Q7. What is a module in Ansible?

A module is a small program used to perform a particular operation, such as installing software, creating users or managing services.

### Q8. What is YAML?

YAML stands for YAML Ain't Markup Language. It is a human-readable data serialization language used by Ansible to write playbooks and configuration files.

### Q9. What is idempotency in Ansible?

Idempotency means that executing the same task multiple times should maintain the desired state without making unnecessary changes.

### Q10. What is the difference between Ansible and shell scripting?

Shell scripting uses command-based scripts to automate tasks, while Ansible uses YAML playbooks and built-in modules to manage configurations across multiple systems.

### Q11. What is Vagrant?

Vagrant is a tool used to create and manage virtual machine environments for development and testing.

### Q12. What is the role of Red Hat in Ansible?

Red Hat acquired Ansible in 2015 and provides enterprise automation products and services based on Ansible technology.

### Q13. What is the difference between static and dynamic inventory?

Static inventory contains manually defined hosts, while dynamic inventory retrieves host information from external sources such as cloud platforms.

### Q14. What is the purpose of the ping module?

The ping module tests whether Ansible can communicate with managed nodes. It does not simply send a normal network ICMP ping.

### Q15. What is the difference between a playbook and a module?

A module performs an individual operation, while a playbook organizes multiple tasks and defines how they should be executed.

---

## 17. Important Exam Revision Points

| Topic | Key Point |
|---|---|
| Ansible | Open-source automation tool |
| Developer | Michael DeHaan |
| Acquired by Red Hat | 2015 |
| Language | YAML |
| Architecture | Agentless by default |
| Control Node | Machine running Ansible |
| Managed Node | Machine controlled by Ansible |
| Inventory | List of managed hosts |
| Playbook | YAML automation file |
| Module | Performs a specific task |
| Facts | Information collected from managed nodes |
| Plugins | Extend Ansible functionality |
| Vagrant | Creates and manages virtual machines |
| SSH | Common connection method for Linux nodes |
| Idempotency | Maintains desired state |

**End of Chapter 5 – Introduction to Ansible**
