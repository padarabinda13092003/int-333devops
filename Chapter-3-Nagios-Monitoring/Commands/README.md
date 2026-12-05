# Chapter 3: Nagios Monitoring
## Practical Commands with Short Descriptions
### INT333 – Advanced Configuration Management

---

## 1. System Information Commands

### 1. Check Linux Version
```bash
cat /etc/os-release
```
Description: Displays Linux distribution and version information.

### 2. Check IP Address
```bash
ip addr
```
Description: Displays network interfaces and IP addresses.

### 3. Check Hostname
```bash
hostname
```
Description: Displays the system hostname.

### 4. Check System Uptime
```bash
uptime
```
Description: Displays how long the system has been running.

### 5. Check Memory Usage
```bash
free -h
```
Description: Displays RAM and swap memory usage.

### 6. Check Disk Usage
```bash
df -h
```
Description: Displays available and used disk space.

---

## 2. Installing Nagios Prerequisites

### 7. Update Package Repository
```bash
sudo apt update
```
Description: Updates the package repository information.

### 8. Upgrade Packages
```bash
sudo apt upgrade -y
```
Description: Upgrades installed packages.

### 9. Install Build Tools
```bash
sudo apt install build-essential gcc make autoconf wget unzip -y
```
Description: Installs tools required to compile software from source.

### 10. Install Apache
```bash
sudo apt install apache2 -y
```
Description: Installs the Apache web server.

### 11. Install PHP and Required Modules
```bash
sudo apt install php libapache2-mod-php php-gd php-mysql -y
```
Description: Installs PHP and common Apache PHP modules.

### 12. Install Nagios Plugins Dependencies
```bash
sudo apt install libssl-dev libgd-dev openssl -y
```
Description: Installs libraries required by Nagios and its plugins.

---

## 3. Installing Nagios Core

The following commands demonstrate a source-based installation on Ubuntu.

### 13. Create Nagios User
```bash
sudo useradd -m -s /bin/bash nagios
```
Description: Creates a dedicated Nagios user.

### 14. Create Nagios Group
```bash
sudo groupadd nagcmd
```
Description: Creates a group for Nagios command access.

### 15. Add Nagios User to Group
```bash
sudo usermod -aG nagcmd nagios
```
Description: Adds the Nagios user to the nagcmd group.

### 16. Download Nagios Core
```bash
wget https://github.com/NagiosEnterprises/nagioscore/releases/download/nagios-4.5.9/nagios-4.5.9.tar.gz
```
Description: Downloads the Nagios Core source archive. Check the official release page for the latest compatible version.

### 17. Extract Nagios Archive
```bash
tar -xzf nagios-4.5.9.tar.gz
```
Description: Extracts the downloaded source archive.

### 18. Enter Nagios Directory
```bash
cd nagios-4.5.9
```
Description: Opens the extracted Nagios source directory.

### 19. Configure Nagios
```bash
./configure --with-command-group=nagcmd
```
Description: Configures Nagios before compilation.

### 20. Compile Nagios
```bash
make all
```
Description: Compiles Nagios source code.

### 21. Install Nagios
```bash
sudo make install
```
Description: Installs Nagios Core.

### 22. Install Configuration Files
```bash
sudo make install-config
```
Description: Installs the default Nagios configuration files.

### 23. Install Service Files
```bash
sudo make install-daemoninit
```
Description: Installs service initialization files.

---

## 4. Apache Web Server Configuration

### 24. Install Apache Configuration for Nagios
```bash
sudo make install-webconf
```
Description: Installs the Apache configuration required for Nagios.

### 25. Enable Apache Rewrite Module
```bash
sudo a2enmod rewrite
```
Description: Enables Apache URL rewriting.

### 26. Enable Apache CGI Module
```bash
sudo a2enmod cgi
```
Description: Enables CGI support in Apache.

### 27. Restart Apache
```bash
sudo systemctl restart apache2
```
Description: Restarts Apache after configuration changes.

### 28. Check Apache Status
```bash
sudo systemctl status apache2
```
Description: Displays Apache service status.

### 29. Enable Apache at Startup
```bash
sudo systemctl enable apache2
```
Description: Configures Apache to start automatically during boot.

---

## 5. Nagios User Authentication

### 30. Create Nagios Web User
```bash
sudo htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin
```
Description: Creates an authenticated Nagios web interface user. Use this command carefully because `-c` creates or replaces the password file.

### 31. Change Nagios User Password
```bash
sudo htpasswd /usr/local/nagios/etc/htpasswd.users nagiosadmin
```
Description: Updates the password for an existing Nagios web user.

---

## 6. Installing Nagios Plugins

### 32. Download Nagios Plugins
```bash
wget https://nagios-plugins.org/download/nagios-plugins-2.4.8.tar.gz
```
Description: Downloads the Nagios Plugins source archive. Verify the latest release before installation.

### 33. Extract Plugins
```bash
tar -xzf nagios-plugins-2.4.8.tar.gz
```
Description: Extracts the Nagios Plugins archive.

### 34. Enter Plugins Directory
```bash
cd nagios-plugins-2.4.8
```
Description: Opens the extracted plugin directory.

### 35. Configure Plugins
```bash
./configure --with-nagios-user=nagios --with-nagios-group=nagios
```
Description: Configures plugins for the Nagios user and group.

### 36. Compile Plugins
```bash
make
```
Description: Compiles Nagios Plugins.

### 37. Install Plugins
```bash
sudo make install
```
Description: Installs the compiled plugins.

---

## 7. Nagios Service Management

### 38. Start Nagios
```bash
sudo systemctl start nagios
```
Description: Starts the Nagios monitoring service.

### 39. Stop Nagios
```bash
sudo systemctl stop nagios
```
Description: Stops the Nagios service.

### 40. Restart Nagios
```bash
sudo systemctl restart nagios
```
Description: Restarts the Nagios service.

### 41. Check Nagios Status
```bash
sudo systemctl status nagios
```
Description: Displays Nagios service status.

### 42. Enable Nagios at Startup
```bash
sudo systemctl enable nagios
```
Description: Enables automatic startup of Nagios.

### 43. Reload Nagios
```bash
sudo systemctl reload nagios
```
Description: Reloads Nagios configuration when supported by the installed service definition.

---

## 8. Nagios Configuration Commands

### 44. Open Main Configuration File
```bash
sudo nano /usr/local/nagios/etc/nagios.cfg
```
Description: Opens the main Nagios configuration file.

### 45. Open Host Configuration
```bash
sudo nano /usr/local/nagios/etc/objects/localhost.cfg
```
Description: Opens the localhost monitoring configuration.

### 46. Open Command Configuration
```bash
sudo nano /usr/local/nagios/etc/objects/commands.cfg
```
Description: Opens the Nagios command definitions.

### 47. Validate Nagios Configuration
```bash
sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
```
Description: Checks Nagios configuration for errors before restarting.

### 48. Check Nagios Configuration with Debugging
```bash
sudo /usr/local/nagios/bin/nagios -v -d /usr/local/nagios/etc/nagios.cfg
```
Description: Runs configuration verification with debugging information where supported.

---

## 9. Monitoring Using Nagios Plugins

### 49. Check Network Connectivity
```bash
/usr/local/nagios/libexec/check_ping -H 127.0.0.1 -w 100.0,20% -c 500.0,60%
```
Description: Checks network response time and packet loss.

### 50. Check HTTP Service
```bash
/usr/local/nagios/libexec/check_http -H localhost
```
Description: Checks whether the local HTTP server responds.

### 51. Check HTTPS Service
```bash
/usr/local/nagios/libexec/check_http -H localhost -S
```
Description: Checks HTTPS availability.

### 52. Check SSH Service
```bash
/usr/local/nagios/libexec/check_ssh localhost
```
Description: Checks SSH service availability.

### 53. Check Disk Space
```bash
/usr/local/nagios/libexec/check_disk -w 20% -c 10% -p /
```
Description: Checks root filesystem disk usage and reports warning or critical conditions.

### 54. Check System Load
```bash
/usr/local/nagios/libexec/check_load -w 5,4,3 -c 10,8,6
```
Description: Checks system load averages.

### 55. Check Logged-in Users
```bash
/usr/local/nagios/libexec/check_users -w 5 -c 10
```
Description: Checks the number of logged-in users.

### 56. Check Running Processes
```bash
/usr/local/nagios/libexec/check_procs -w 150 -c 200
```
Description: Checks the number of running processes.

---

## 10. Apache and Web Application Monitoring

### 57. Check Apache Status
```bash
sudo systemctl status apache2
```
Description: Checks whether Apache is running.

### 58. Test Website Locally
```bash
curl http://localhost
```
Description: Sends an HTTP request to the local web server.

### 59. Check HTTP Response Headers
```bash
curl -I http://localhost
```
Description: Displays HTTP response headers.

### 60. Create an HTML File
```bash
sudo nano /var/www/html/index.html
```
Description: Creates or edits a simple web application page.

### 61. Restart Apache
```bash
sudo systemctl restart apache2
```
Description: Restarts Apache after configuration changes.

### 62. Check Apache Error Logs
```bash
sudo tail -f /var/log/apache2/error.log
```
Description: Displays Apache error logs in real time.

### 63. Check Apache Access Logs
```bash
sudo tail -f /var/log/apache2/access.log
```
Description: Displays incoming HTTP request logs.

---

## 11. Nagios Web Interface

### 64. Open Nagios Web Interface

```text
http://SERVER-IP/nagios
```

Description: Opens the Nagios monitoring dashboard in a browser. Replace SERVER-IP with the actual server IP address.

### 65. Check Server IP
```bash
hostname -I
```
Description: Displays the server's IP addresses.

### 66. Check Apache Configuration
```bash
sudo apache2ctl configtest
```
Description: Checks Apache configuration syntax.

### 67. Restart Nagios and Apache
```bash
sudo systemctl restart nagios apache2
```
Description: Restarts both monitoring and web server services.

---

## 12. Nagios Troubleshooting Commands

### 68. Check Nagios Logs
```bash
sudo tail -f /usr/local/nagios/var/nagios.log
```
Description: Displays Nagios logs in real time.

### 69. Check Nagios Service Logs
```bash
sudo journalctl -u nagios
```
Description: Displays system journal logs for Nagios.

### 70. Check Recent Nagios Errors
```bash
sudo journalctl -u nagios -n 50
```
Description: Displays the last 50 Nagios service log entries.

### 71. Check Apache Logs
```bash
sudo journalctl -u apache2 -n 50
```
Description: Displays recent Apache service logs.

### 72. Check Nagios Process
```bash
ps aux | grep nagios
```
Description: Displays Nagios-related running processes.

### 73. Check Listening Ports
```bash
sudo ss -tulnp
```
Description: Displays listening network ports and associated processes.

### 74. Check Nagios Executable
```bash
ls -l /usr/local/nagios/bin/nagios
```
Description: Checks whether the Nagios executable exists.

### 75. Check Plugin Directory
```bash
ls /usr/local/nagios/libexec/
```
Description: Lists installed Nagios plugins.

---

## 13. Important Command Summary

| Command | Purpose |
|---|---|
| `sudo apt update` | Update package information |
| `sudo apt install apache2 -y` | Install Apache |
| `sudo systemctl start nagios` | Start Nagios |
| `sudo systemctl status nagios` | Check Nagios status |
| `sudo systemctl restart nagios` | Restart Nagios |
| `sudo systemctl enable nagios` | Enable Nagios at startup |
| `nagios -v nagios.cfg` | Validate Nagios configuration |
| `check_ping` | Check network connectivity |
| `check_http` | Check HTTP availability |
| `check_ssh` | Check SSH availability |
| `check_disk` | Check disk space |
| `check_load` | Check system load |
| `hostname -I` | Display server IP |
| `curl -I localhost` | Check HTTP response headers |
| `journalctl -u nagios` | View Nagios logs |

---

## 14. Important Practical Notes

1. These commands primarily target Ubuntu/Debian systems.
2. Source installation paths may differ depending on installation options.
3. The Nagios plugin directory may differ between installations.
4. Install Nagios Core and Nagios Plugins separately when using the source installation method.
5. Configure Apache authentication before exposing the Nagios web interface.
6. Validate configuration files before restarting Nagios.
7. Run monitoring plugins manually to troubleshoot monitoring issues.
8. Replace example IP addresses and hostnames with actual server details.
9. Do not expose the Nagios dashboard publicly without proper access controls.

**End of Chapter 3 – Nagios Monitoring Commands**
