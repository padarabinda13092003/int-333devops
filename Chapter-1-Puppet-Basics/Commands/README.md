# Chapter 1: Puppet Basics
## Practical Commands with Short Descriptions
### INT333 – Advanced Configuration Management

---

## 1. System Information Commands

### 1. Check Operating System

```bash
cat /etc/os-release
```
Description: Displays Linux distribution and version information.

### 2. Check Hostname

```bash
hostname
```
Description: Displays the system hostname.

### 3. Check IP Address

```bash
ip addr
```
Description: Displays network interfaces and IP addresses.

### 4. Check Current User

```bash
whoami
```
Description: Displays the currently logged-in user.

### 5. Check System Memory

```bash
free -h
```
Description: Displays RAM and swap memory usage.

---

## 2. Package Management Commands

### 6. Update Package Repository

```bash
sudo apt update
```
Description: Updates the package repository information on Ubuntu/Debian.

### 7. Upgrade Installed Packages

```bash
sudo apt upgrade -y
```
Description: Installs available package updates.

### 8. Install Puppet Agent

```bash
sudo apt install puppet-agent
```
Description: Installs Puppet Agent if the package repository is configured.

### 9. Check Puppet Version

```bash
puppet --version
```
Description: Displays the installed Puppet version.

### 10. Check Facter Version

```bash
facter --version
```
Description: Displays the installed Facter version.

---

## 3. Facter Commands

### 11. Display All System Facts

```bash
facter
```
Description: Displays system information collected by Facter.

### 12. Display Hostname

```bash
facter hostname
```
Description: Displays the machine hostname.

### 13. Display Operating System

```bash
facter operatingsystem
```
Description: Displays the operating system name.

### 14. Display IP Address

```bash
facter ipaddress
```
Description: Displays the system IP address when available.

### 15. Display Memory Information

```bash
facter memory
```
Description: Displays system memory information.

---

## 4. Puppet Manifest Commands

### 16. Create a Manifest File

```bash
nano hello.pp
```
Description: Creates or opens a Puppet manifest file.

### 17. Validate Manifest Syntax

```bash
puppet parser validate hello.pp
```
Description: Checks the Puppet manifest for syntax errors.

### 18. Apply a Puppet Manifest

```bash
sudo puppet apply hello.pp
```
Description: Executes the manifest locally and applies its configuration.

### 19. Apply Manifest in Test Mode

```bash
sudo puppet apply --noop hello.pp
```
Description: Simulates configuration changes without applying them.

---

## 5. Puppet Resource Examples

### 20. Install Apache Package

```puppet
package { 'apache2':
  ensure => installed,
}
```
Description: Ensures that Apache2 is installed.

### 21. Start Apache Service

```puppet
service { 'apache2':
  ensure => running,
  enable => true,
}
```
Description: Ensures Apache is running and enabled at system startup.

### 22. Create a File

```puppet
file { '/tmp/demo.txt':
  ensure  => present,
  content => 'Hello from Puppet',
}
```
Description: Creates a file containing the specified text.

### 23. Delete a File

```puppet
file { '/tmp/demo.txt':
  ensure => absent,
}
```
Description: Ensures that the specified file does not exist.

### 24. Create a Directory

```puppet
file { '/tmp/puppet-demo':
  ensure => directory,
}
```
Description: Creates a directory.

---

## 6. Puppet Agent and Master Commands

These commands apply to a configured Puppet Master-Agent environment.

### 25. Check Puppet Agent Status

```bash
sudo systemctl status puppet
```
Description: Displays Puppet Agent service status.

### 26. Start Puppet Agent

```bash
sudo systemctl start puppet
```
Description: Starts the Puppet Agent service.

### 27. Stop Puppet Agent

```bash
sudo systemctl stop puppet
```
Description: Stops the Puppet Agent service.

### 28. Enable Puppet Agent

```bash
sudo systemctl enable puppet
```
Description: Configures Puppet Agent to start automatically at boot.

### 29. Run Puppet Agent Manually

```bash
sudo puppet agent -t
```
Description: Triggers a Puppet Agent run and retrieves configuration from the Master.

### 30. Check Puppet Agent Configuration

```bash
sudo puppet config print server
```
Description: Displays the configured Puppet Server hostname.

---

## 7. Certificate Management Commands

These commands are generally executed on the Puppet Server.

### 31. List Certificate Requests

```bash
sudo puppetserver ca list
```
Description: Lists pending certificate signing requests.

### 32. Sign an Agent Certificate

```bash
sudo puppetserver ca sign --certname agent-node
```
Description: Signs the certificate request for the specified agent.

### 33. List Signed Certificates

```bash
sudo puppetserver ca list --all
```
Description: Displays signed and pending certificates.

---

## 8. Important Practical Commands

| Command | Purpose |
|---|---|
| `puppet --version` | Check Puppet version |
| `facter --version` | Check Facter version |
| `facter` | Display system facts |
| `puppet parser validate file.pp` | Validate manifest |
| `puppet apply file.pp` | Apply manifest locally |
| `puppet apply --noop file.pp` | Test without changes |
| `puppet agent -t` | Trigger agent run |
| `systemctl status puppet` | Check agent service |
| `apt update` | Update package information |
| `hostname` | Display hostname |

---

## 9. Important Notes

1. Most installation commands in this chapter are intended for Ubuntu/Debian systems.
2. Puppet package installation may require configuring the official Puppet repository first.
3. Puppet Server and Puppet Agent are different components.
4. Master-Agent commands require a properly configured environment.
5. Certificate signing commands must be executed on the Puppet Server.
6. Always validate manifests before applying them.
7. Use `--noop` to preview changes safely.

---

**End of Chapter 1 – Puppet Basics Commands**
