# Chapter 3: Nagios Monitoring
## INT333 – Advanced Configuration Management

---

# 1. Continuous Monitoring Concepts

## 1.1 What is Continuous Monitoring?

Continuous Monitoring is the process of continuously observing and checking IT infrastructure, applications, servers, networks and services to ensure they are working properly.

It helps administrators identify problems before they affect users.

Examples:
- Monitoring CPU and RAM usage.
- Checking server availability.
- Monitoring website uptime.
- Checking network connectivity.
- Monitoring disk space.

## 1.2 Importance of Continuous Monitoring

1. Helps identify problems early.
2. Improves system availability.
3. Reduces downtime.
4. Improves performance.
5. Helps maintain security.
6. Supports troubleshooting.
7. Ensures reliable IT infrastructure.

## 1.3 Benefits of Continuous Monitoring

| Benefit | Description |
|---|---|
| Early Detection | Identifies problems before they become serious. |
| High Availability | Helps keep services operational. |
| Performance | Identifies performance bottlenecks. |
| Reduced Downtime | Helps administrators resolve failures quickly. |
| Security | Helps identify suspicious activities when security monitoring is configured. |
| Resource Management | Tracks CPU, RAM, disk and network usage. |

## 1.4 Types of Monitoring

**1. Server Monitoring**

Checks server health, CPU, memory and disk usage.

**2. Network Monitoring**

Checks network connectivity, bandwidth and availability.

**3. Application Monitoring**

Monitors application performance and availability.

**4. Service Monitoring**

Checks whether services such as Apache, MySQL and SSH are running.

---

# 2. Introduction to Nagios

## 2.1 What is Nagios?

Nagios is an open-source IT infrastructure monitoring system used to monitor servers, networks, applications and services.

It helps administrators identify failures and receive alerts when monitored resources experience problems.

Nagios Core is the open-source monitoring engine.

## 2.2 Why Nagios?

Nagios is used because it:

1. Monitors servers and network devices.
2. Detects service failures.
3. Provides alert notifications.
4. Monitors applications and services.
5. Supports plugins.
6. Provides a web-based monitoring interface.
7. Helps reduce downtime.

## 2.3 Features of Nagios

| Feature | Description |
|---|---|
| Host Monitoring | Monitors server and device availability. |
| Service Monitoring | Checks services running on hosts. |
| Alerting | Sends notifications when problems occur. |
| Plugin Support | Extends monitoring capabilities. |
| Web Interface | Displays monitoring information. |
| Event Handlers | Executes actions when specified events occur. |
| Reporting | Provides monitoring and performance information. |
| Remote Monitoring | Supports monitoring remote systems. |

## 2.4 Uses of Nagios

- Monitoring web servers.
- Monitoring database servers.
- Monitoring network devices.
- Checking server availability.
- Monitoring disk usage.
- Monitoring system services.
- Detecting infrastructure failures.

---

# 3. Nagios Architecture

## 3.1 What is Nagios Architecture?

Nagios Architecture describes how different components of Nagios work together to monitor IT infrastructure.

The Nagios Core monitoring engine communicates with plugins to collect monitoring information and determine the status of hosts and services.

## 3.2 Main Components of Nagios Architecture

### 1. Nagios Core

Nagios Core is the central monitoring engine.

Responsibilities:
- Schedules monitoring checks.
- Processes check results.
- Determines host and service states.
- Generates notifications.
- Executes event handlers.

### 2. Plugins

Plugins are executable programs used to perform monitoring checks.

Examples:
- Check CPU usage.
- Check disk space.
- Check HTTP availability.
- Check network connectivity.

### 3. Hosts

A Host represents a physical or virtual machine or network device being monitored.

Examples:
- Linux server.
- Windows server.
- Router.
- Switch.

### 4. Services

Services represent specific resources or functionalities monitored on a host.

Examples:
- HTTP.
- SSH.
- CPU usage.
- Disk space.
- MySQL.

### 5. Notifications

Notifications inform administrators about monitoring problems.

They can be delivered through:
- Email.
- SMS through configured integrations.
- Other notification mechanisms.

### 6. Web Interface

The Nagios Web Interface displays:
- Host status.
- Service status.
- Alerts.
- Monitoring events.
- Downtimes.
- Comments.

### 7. Configuration Files

Nagios configuration files define:
- Hosts.
- Services.
- Commands.
- Contacts.
- Host groups.
- Service groups.

## 3.3 Working of Nagios Architecture

1. Nagios schedules a monitoring check.
2. The appropriate plugin executes.
3. The plugin checks the host or service.
4. The plugin returns a status code and output.
5. Nagios processes the result.
6. Nagios updates the monitoring status.
7. Notifications are generated when configured conditions are met.
8. Results are displayed through the web interface.

---

# 4. Nagios Plugins

## 4.1 What are Nagios Plugins?

Nagios Plugins are executable scripts or programs that perform specific monitoring tasks.

They collect information about hosts and services and return results to Nagios Core.

## 4.2 Common Nagios Plugins

| Plugin | Purpose |
|---|---|
| check_ping | Checks network connectivity. |
| check_http | Checks HTTP web server availability. |
| check_ssh | Checks SSH service availability. |
| check_disk | Checks disk space usage. |
| check_load | Checks system load. |
| check_users | Checks logged-in users. |
| check_procs | Checks running processes. |
| check_tcp | Checks TCP port availability. |

## 4.3 Plugin Return Codes

Nagios plugins generally return four standard exit codes.

| Exit Code | State | Meaning |
|---|---|---|
| 0 | OK | Everything is working normally. |
| 1 | WARNING | A warning condition has occurred. |
| 2 | CRITICAL | A serious problem has occurred. |
| 3 | UNKNOWN | The monitoring result cannot be determined. |

## 4.4 Advantages of Plugins

- Extend monitoring capabilities.
- Support different monitoring requirements.
- Allow custom monitoring scripts.
- Monitor multiple services.
- Provide flexible monitoring.

---

# 5. Soft and Hard States in Nagios

## 5.1 What is a Soft State?

A Soft State occurs when a host or service check initially detects a problem, but the problem has not yet been confirmed through the configured number of check attempts.

Nagios performs additional checks before treating the problem as confirmed.

## 5.2 What is a Hard State?

A Hard State occurs when Nagios confirms a host or service problem according to its configured check and retry settings.

Hard states can trigger notifications and event handlers according to the configuration.

## 5.3 Difference Between Soft State and Hard State

| Soft State | Hard State |
|---|---|
| Initial or unconfirmed state. | Confirmed monitoring state. |
| Occurs during retry checks. | Occurs after the required checks confirm the state. |
| Usually does not trigger normal problem notifications. | Can trigger notifications. |
| Helps prevent unnecessary alerts. | Indicates a confirmed problem or recovery. |

## 5.4 Example

Suppose a web server stops responding.

1. Nagios performs the first check.
2. The check fails and the service enters a Soft Critical state.
3. Nagios performs additional retry checks.
4. If the problem continues, it becomes a Hard Critical state.
5. Nagios can send a notification to the administrator.

---

# 6. Installation of Nagios

## 6.1 System Requirements

Before installing Nagios, prepare:

- Linux operating system.
- Ubuntu or another supported Linux distribution.
- Root or sudo access.
- Internet connectivity.
- Required development packages.
- Apache web server.
- GCC compiler and other build tools when compiling from source.

## 6.2 Installation Methods

Nagios can be installed using different methods:

### 1. Package Managers

Package managers simplify software installation.

Examples:
- apt-get.
- dpkg.
- yum.
- rpm.

### 2. Compiling from Source

Source installation involves downloading the source code, compiling it and installing the required files.

### 3. Installing Prerequisites

Prerequisites are software packages required before installing Nagios.

Examples:
- GCC.
- Make.
- Apache.
- PHP.
- Required development libraries.

## 6.3 Installation Using Package Managers

### APT

APT is a package management system used in Debian-based distributions such as Ubuntu.

### DPKG

DPKG is a low-level package management tool used to install and manage `.deb` packages.

### YUM

YUM is a package management tool used in older Red Hat-based Linux distributions.

### RPM

RPM is a package management system and package format used in Red Hat-based distributions.

## 6.4 Compiling and Installing Nagios

Compiling means converting source code into executable programs.

General installation process:

1. Download Nagios source code.
2. Extract the downloaded archive.
3. Configure the source.
4. Compile the source code.
5. Install Nagios.
6. Configure the web interface.
7. Start Nagios services.
8. Verify installation.

---

# 7. Setting Up a Web Server

## 7.1 What is a Web Server?

A Web Server is software that receives HTTP or HTTPS requests and delivers web pages or other web resources to clients.

Examples:
- Apache HTTP Server.
- Nginx.

## 7.2 Role of Apache in Nagios

Apache is commonly used to provide access to the Nagios web interface.

It handles browser requests and serves the Nagios monitoring interface.

## 7.3 Web Server Configuration

The configuration process generally involves:

1. Installing Apache.
2. Configuring the Nagios web interface.
3. Setting up authentication.
4. Configuring required access permissions.
5. Starting the Apache service.
6. Accessing the Nagios interface through a browser.

## 7.4 Advantages of a Web Interface

- Easy monitoring.
- Centralized information.
- Host and service visibility.
- Alert management.
- Easier administration.

---

# 8. Command-Line Interfaces in Nagios

## 8.1 What is a Command-Line Interface?

A Command-Line Interface (CLI) allows administrators to interact with the operating system and monitoring software by entering commands.

Nagios administration uses Linux commands for installation, configuration, validation and service management.

## 8.2 Common CLI Activities

- Installing Nagios.
- Starting and stopping services.
- Checking service status.
- Editing configuration files.
- Validating Nagios configuration.
- Executing monitoring plugins.
- Checking system logs.

## 8.3 Importance of CLI

- Provides direct system control.
- Supports automation.
- Helps troubleshoot errors.
- Makes configuration management easier.
- Allows remote administration.

---

# 9. Nagios Configuration

## 9.1 What is Nagios Configuration?

Nagios Configuration is the process of defining the hosts, services, commands, contacts and monitoring rules that Nagios uses.

Configuration files generally use the `.cfg` extension.

## 9.2 Important Configuration Objects

### 1. Host

Defines a device or server to monitor.

### 2. Service

Defines a specific service or resource to monitor on a host.

### 3. Command

Defines a monitoring command or plugin execution.

### 4. Contact

Defines the person or group receiving notifications.

### 5. Host Group

Groups multiple hosts together.

### 6. Service Group

Groups related services together.

### 7. Time Period

Defines when monitoring checks and notifications are allowed.

## 9.3 Important Nagios Configuration Files

| File | Purpose |
|---|---|
| nagios.cfg | Main Nagios configuration file. |
| objects/commands.cfg | Defines monitoring commands. |
| objects/contacts.cfg | Defines notification contacts. |
| objects/localhost.cfg | Contains localhost monitoring definitions in common installations. |
| resource.cfg | Stores resource definitions and macros. |

The exact file locations depend on the installation method and Linux distribution.

## 9.4 Monitoring Web Servers

Nagios can monitor web servers using the `check_http` plugin.

It can check:
- HTTP availability.
- Server response.
- Expected response content.
- Response time.
- HTTPS availability.

## 9.5 Monitoring Services

Nagios can monitor services such as:
- HTTP.
- HTTPS.
- SSH.
- FTP.
- DNS.
- MySQL.

---

# 10. Using the Built-in Web Interface

## 10.1 What is Nagios Web Interface?

The Nagios Web Interface is a browser-based dashboard used to view and manage monitoring information.

It provides a graphical view of hosts, services, alerts and monitoring events.

## 10.2 Managing Hosts

Hosts represent monitored machines and network devices.

Administrators can:
- View host status.
- Check host availability.
- View host problems.
- Review host information.

## 10.3 Managing Services

Services represent monitored resources on hosts.

Administrators can:
- View service status.
- Check service availability.
- Review monitoring results.
- Identify service failures.

## 10.4 Managing Downtimes

Downtime is a scheduled period during which Nagios knows that a host or service is intentionally unavailable.

Examples:
- Server maintenance.
- Software upgrades.
- Hardware replacement.

Downtime scheduling helps avoid unnecessary notifications during planned maintenance.

## 10.5 Managing Comments

Comments allow administrators to attach notes to hosts or services.

Examples:
- Server undergoing maintenance.
- Network issue under investigation.
- Service restart scheduled.

## 10.6 Viewing Information

The web interface provides information such as:
- Current host status.
- Current service status.
- Monitoring history.
- Notifications.
- Downtime schedules.
- Comments.
- Configuration information.

## 10.7 Advantages of Nagios Web Interface

1. User-friendly dashboard.
2. Centralized monitoring.
3. Easy host management.
4. Easy service management.
5. Alert visibility.
6. Downtime management.
7. Faster troubleshooting.

---

# 11. Deploying a Simple Web Application on a Server

## 11.1 What is Web Application Deployment?

Web Application Deployment is the process of installing and making an application available on a web server so users can access it through a browser.

## 11.2 Deployment Process

1. Prepare a Linux server.
2. Install Apache or Nginx.
3. Create the application files.
4. Configure the web server.
5. Start the web server.
6. Verify the application through a browser.
7. Configure Nagios to monitor the application.

## 11.3 Example Web Application

A simple HTML application:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Nagios Demo</title>
</head>
<body>
    <h1>Welcome to My Web Application</h1>
    <p>Monitoring with Nagios</p>
</body>
</html>
```

## 11.4 Role of Nagios in Web Application Monitoring

Nagios can monitor the deployed application by checking whether its HTTP endpoint responds successfully.

If the website becomes unavailable, Nagios can detect the problem and generate an alert according to the configured monitoring rules.

## 11.5 Benefits

- Detects website downtime.
- Checks application availability.
- Helps identify server failures.
- Improves service reliability.
- Supports faster troubleshooting.

---

# 12. Advantages and Disadvantages of Nagios

## Advantages

1. Open-source monitoring solution.
2. Supports host and service monitoring.
3. Provides alert notifications.
4. Supports plugins.
5. Offers a web-based interface.
6. Helps reduce downtime.
7. Supports customized monitoring.
8. Can monitor distributed infrastructure.

## Disadvantages

1. Initial configuration can be complex.
2. Requires knowledge of Linux and configuration files.
3. Large monitoring environments need careful planning.
4. Custom dashboards may require additional work.
5. Plugin installation and maintenance require administration.
6. Incorrect configurations can generate unnecessary alerts.

---

# 13. Important Viva and Interview Questions

**Q1. What is Nagios?**

Nagios is an open-source IT infrastructure monitoring system used to monitor servers, networks, applications and services.

**Q2. What is Continuous Monitoring?**

Continuous Monitoring is the process of continuously observing IT systems to identify problems and maintain availability.

**Q3. What is Nagios Core?**

Nagios Core is the central monitoring engine responsible for scheduling checks, processing results and generating notifications.

**Q4. What are Nagios Plugins?**

Nagios Plugins are executable programs that perform monitoring checks on hosts and services.

**Q5. What is a Host in Nagios?**

A Host represents a physical or virtual machine or network device being monitored.

**Q6. What is a Service in Nagios?**

A Service represents a specific resource or functionality monitored on a host.

**Q7. What is the difference between Soft State and Hard State?**

Soft State is an initial or unconfirmed problem state, whereas Hard State represents a confirmed monitoring state.

**Q8. What are the four Nagios plugin return codes?**

- 0 – OK.
- 1 – WARNING.
- 2 – CRITICAL.
- 3 – UNKNOWN.

**Q9. What is the purpose of Apache in Nagios?**

Apache provides web server functionality for accessing the Nagios web interface.

**Q10. What is check_http?**

It is a Nagios plugin used to monitor HTTP web server availability.

**Q11. What is Downtime in Nagios?**

Downtime is a scheduled maintenance period during which a host or service is expected to be unavailable.

**Q12. What is a Nagios Configuration File?**

It is a file containing definitions for hosts, services, commands, contacts and monitoring rules.

**Q13. What is the purpose of the Nagios Web Interface?**

It provides a graphical dashboard to view and manage hosts, services, alerts and monitoring information.

**Q14. What is a Nagios Contact?**

A Contact defines a person or group that receives monitoring notifications.

**Q15. Why are Plugins Important in Nagios?**

Plugins extend monitoring functionality and allow Nagios to check different resources and services.

**Q16. What is check_ping?**

It is a Nagios plugin used to check network connectivity and response time.

**Q17. What is Event Handling in Nagios?**

Event Handling allows Nagios to execute predefined commands when specified host or service state changes occur.

**Q18. Why is Continuous Monitoring Important?**

It helps detect failures early, reduce downtime and maintain system availability.

**Q19. What is the role of Nagios in web application deployment?**

Nagios monitors the availability of the deployed application and alerts administrators when problems occur.

**Q20. What is the difference between Host Monitoring and Service Monitoring?**

Host Monitoring checks the availability of a machine or network device, whereas Service Monitoring checks specific resources running on that host.

---

# 14. Chapter Summary

In this chapter, we studied Continuous Monitoring, Nagios introduction, features, architecture, plugins, Soft and Hard States, installation methods, prerequisites, web server setup, command-line interfaces, configuration files, web server monitoring, the Nagios Web Interface and web application deployment.

Nagios helps administrators monitor IT infrastructure, detect failures, generate alerts and maintain system availability.

**End of Chapter 3 – Nagios Monitoring**
