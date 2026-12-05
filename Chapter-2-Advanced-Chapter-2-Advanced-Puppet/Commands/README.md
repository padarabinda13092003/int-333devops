# Chapter 2: Advanced Puppet
## Practical Commands with Short Descriptions
### INT333 – Advanced Configuration Management

---

## 1. Puppet Configuration Commands

### 1. Check Puppet Version
```bash
puppet --version
```
Description: Displays the installed Puppet version.

### 2. Display Puppet Configuration
```bash
sudo puppet config print
```
Description: Displays Puppet configuration settings.

### 3. Display Puppet Server
```bash
sudo puppet config print server
```
Description: Displays the configured Puppet Server hostname.

### 4. Display Puppet Configuration File
```bash
sudo puppet config print config
```
Description: Displays the location of the Puppet configuration file.

### 5. Open Puppet Configuration
```bash
sudo nano /etc/puppetlabs/puppet/puppet.conf
```
Description: Opens the Puppet configuration file for editing.

---

## 2. Package Management Commands

### 6. Install Apache Using Puppet
```puppet
package { 'apache2':
  ensure => installed,
}
```
Description: Ensures Apache is installed.

### 7. Remove Apache Using Puppet
```puppet
package { 'apache2':
  ensure => absent,
}
```
Description: Ensures Apache is removed.

### 8. Install Nginx Using Puppet
```puppet
package { 'nginx':
  ensure => installed,
}
```
Description: Ensures Nginx is installed.

### 9. Install Latest Package Version
```puppet
package { 'nginx':
  ensure => latest,
}
```
Description: Ensures the latest available Nginx version is installed.

### 10. Apply Package Manifest
```bash
sudo puppet apply packages.pp
```
Description: Executes the package configuration manifest locally.

---

## 3. Puppet Module Commands

### 11. Create a Puppet Module
```bash
sudo puppet module generate mymodule
```
Description: Generates a new Puppet module structure.

### 12. List Installed Modules
```bash
puppet module list
```
Description: Displays installed Puppet modules.

### 13. Install a Puppet Module
```bash
sudo puppet module install puppetlabs-apache
```
Description: Installs the Apache module from Puppet Forge.

### 14. Uninstall a Puppet Module
```bash
sudo puppet module uninstall puppetlabs-apache
```
Description: Removes the specified Puppet module.

### 15. Show Module Information
```bash
puppet module show puppetlabs-apache
```
Description: Displays information about the specified module.

---

## 4. Web Server Management Commands

### 16. Install Apache
```bash
sudo apt install apache2 -y
```
Description: Installs Apache on Ubuntu.

### 17. Start Apache
```bash
sudo systemctl start apache2
```
Description: Starts the Apache service.

### 18. Check Apache Status
```bash
sudo systemctl status apache2
```
Description: Displays Apache service status.

### 19. Enable Apache at Startup
```bash
sudo systemctl enable apache2
```
Description: Starts Apache automatically during system boot.

### 20. Restart Apache
```bash
sudo systemctl restart apache2
```
Description: Restarts the Apache service.

### 21. Install Nginx
```bash
sudo apt install nginx -y
```
Description: Installs Nginx on Ubuntu.

### 22. Check Website Response
```bash
curl http://localhost
```
Description: Checks whether the local web server returns an HTTP response.

---

## 5. Load Balancing Commands

### 23. Install HAProxy
```bash
sudo apt install haproxy -y
```
Description: Installs HAProxy load balancing software on Ubuntu.

### 24. Open HAProxy Configuration
```bash
sudo nano /etc/haproxy/haproxy.cfg
```
Description: Opens the HAProxy configuration file.

### 25. Validate HAProxy Configuration
```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```
Description: Checks HAProxy configuration syntax.

### 26. Restart HAProxy
```bash
sudo systemctl restart haproxy
```
Description: Restarts the HAProxy service.

### 27. Check HAProxy Status
```bash
sudo systemctl status haproxy
```
Description: Displays HAProxy service status.

---

## 6. Puppet Agent and Master Commands

### 28. Configure Puppet Server
```bash
sudo puppet config set server puppet-server
```
Description: Sets the Puppet Server hostname in the local configuration.

### 29. Start Puppet Agent
```bash
sudo systemctl start puppet
```
Description: Starts the Puppet Agent service.

### 30. Enable Puppet Agent
```bash
sudo systemctl enable puppet
```
Description: Enables Puppet Agent at system startup.

### 31. Check Puppet Agent Status
```bash
sudo systemctl status puppet
```
Description: Displays Puppet Agent service status.

### 32. Run Puppet Agent
```bash
sudo puppet agent -t
```
Description: Triggers an agent run to retrieve and apply configuration from Puppet Server.

### 33. List Pending Certificate Requests
```bash
sudo puppetserver ca list
```
Description: Displays pending certificate requests on Puppet Server.

### 34. Sign Agent Certificate
```bash
sudo puppetserver ca sign --certname agent-node
```
Description: Signs the certificate request for the specified agent.

### 35. List All Certificates
```bash
sudo puppetserver ca list --all
```
Description: Displays signed and pending certificates.

---

## 7. Dynamic Configuration Commands

### 36. Display System Facts
```bash
facter
```
Description: Displays system information collected by Facter.

### 37. Display Operating System
```bash
facter operatingsystem
```
Description: Displays operating system information.

### 38. Display Hostname
```bash
facter hostname
```
Description: Displays the system hostname.

### 39. Display IP Address
```bash
facter ipaddress
```
Description: Displays the system IP address when available.

### 40. Display Memory Information
```bash
facter memory
```
Description: Displays system memory information.

---

## 8. Puppet Classes and Functions

### 41. Create a Class Manifest
```bash
nano webserver.pp
```
Description: Creates a Puppet manifest for defining a class.

### 42. Example Puppet Class
```puppet
class webserver {
  package { 'apache2':
    ensure => installed,
  }
}
```
Description: Defines a class that ensures Apache is installed.

### 43. Declare a Puppet Class
```puppet
include webserver
```
Description: Declares the webserver class in a manifest.

### 44. Apply Class Manifest
```bash
sudo puppet apply webserver.pp
```
Description: Applies the configuration defined in the manifest.

### 45. Validate Class Manifest
```bash
puppet parser validate webserver.pp
```
Description: Checks the manifest for syntax errors.

---

## 9. Managing Resources with puppet apply

### 46. Apply Manifest
```bash
sudo puppet apply site.pp
```
Description: Applies the configuration locally.

### 47. Apply Manifest in Test Mode
```bash
sudo puppet apply --noop site.pp
```
Description: Simulates configuration changes without applying them.

### 48. Display Package Resource
```bash
sudo puppet resource package apache2
```
Description: Displays the current state of the Apache package.

### 49. Display Service Resource
```bash
sudo puppet resource service apache2
```
Description: Displays the current state of the Apache service.

### 50. Display File Resource
```bash
sudo puppet resource file /etc/hosts
```
Description: Displays information about the specified file resource.

---

## 10. Puppet Manifest Commands

### 51. Create Manifest
```bash
nano site.pp
```
Description: Creates a Puppet manifest file.

### 52. Validate Manifest
```bash
puppet parser validate site.pp
```
Description: Checks the syntax of the manifest.

### 53. Apply Manifest
```bash
sudo puppet apply site.pp
```
Description: Executes the Puppet manifest.

### 54. Apply Manifest with Debugging
```bash
sudo puppet apply --debug site.pp
```
Description: Displays detailed debugging information during execution.

### 55. Apply Manifest with Verbose Output
```bash
sudo puppet apply --verbose site.pp
```
Description: Displays detailed execution information.

---

## 11. Important Command Summary

| Command | Purpose |
|---|---|
| `puppet --version` | Check Puppet version |
| `puppet config print` | Display configuration |
| `puppet module list` | List installed modules |
| `puppet module install` | Install a module |
| `puppet apply site.pp` | Apply a manifest |
| `puppet agent -t` | Run Puppet Agent |
| `facter` | Display system facts |
| `puppet parser validate` | Validate manifest |
| `systemctl status apache2` | Check Apache status |
| `systemctl restart haproxy` | Restart HAProxy |
| `puppet resource package apache2` | Inspect package resource |
| `puppetserver ca list --all` | List certificates |

---

## 12. Important Practical Notes

1. Puppet commands require Puppet to be installed and configured.
2. Ubuntu package commands use APT.
3. Puppet Agent and Puppet Server commands require a configured Master-Agent environment.
4. Certificate management commands must be executed on the Puppet Server.
5. Module installation may require internet connectivity.
6. Replace example hostnames and certificate names with actual environment values.
7. Always validate manifests before applying them.
8. Use `--noop` to preview changes safely.

**End of Chapter 2 – Advanced Puppet Commands**
