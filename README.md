# SOC Home Lab – Splunk SIEM

## Project Overview

This project documents the development of a
home Security Operations Center (SOC) lab
using VMware Workstation Pro, Splunk Enterprise,
Windows 11, and Sysmon.

The primary goal of this project is to gain hands-on experience in designing, deploying, and configuring a functional SOC home lab from scratch.

The project focuses primarily on building the underlying infrastructure, configuring SIEM components, integrating Windows log sources, and establishing a reliable log collection pipeline.

Once the environment is operational, various security scenarios will be simulated, and the resulting logs will be collected and analyzed to identify suspicious activities, test detection rules, and evaluate the effectiveness of the monitoring setup.

## Planned Lab Architecture
- **Virtualization Platform:** VMware Workstation Pro
- **SIEM Server (Linux VM)**
  - Splunk Enterprise
- **Monitored Endpoint (Windows 11 VM):**
  - Splunk Universal Forwarder – Log collection and forwarding
  - Microsoft Sysmon – Advanced endpoint telemetry
  - Windows Security Event Logs – Authentication and security auditing

## Project Objectives

- Build a virtual SOC environment
- Collect Windows Event Logs
- Forward security logs to Splunk
- Analyze events using SPL queries
- Detect suspicious activity
- Create security alerts and dashboards
- Document investigation findings

## Project Documentation
1. [Virtual Lab Infrastructure Setup](docs/01-lab-setup.md)
2. [Splunk Enterprise Deployment](docs/02-splunk-installation.md)
3. [Universal Forwarder Deployment](docs/03-universal-forwarder.md)
4. [Windows Event Collection](docs/04-windows-event-collection.md)
5. [Sysmon Deployment](docs/05-sysmon-deployment.md)
6. [Splunk Add-ons](docs/06-splunk-add-ons.md)
7. [Custom Splunk App](docs/07-custom-splunk-app.md)
8. [Basic Security Scenarios and Detection Testing](docs/08-security-scenarios.md)
9. [Alert Configuration](docs/09-alert-configuration.md)
10. [SOC Monitoring Dashboard](docs/10-soc-monitoring-dashboard.md)
## Author
Kyjama
