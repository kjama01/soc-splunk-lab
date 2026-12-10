# SOC Home Lab – Splunk SIEM

## Project Overview

This project documents the development of a
home Security Operations Center (SOC) lab
using VMware Workstation Pro, Splunk Enterprise,
Windows 11, and Sysmon.

The primary goal of this project is to gain hands-on experience in designing, deploying, and configuring a functional SOC home lab from scratch.

The project focuses primarily on building the underlying infrastructure, configuring SIEM components, integrating Windows log sources, and establishing a reliable log collection pipeline.

After deploying and configuring the environment,
basic security scenarios were performed to validate
log collection, field extraction, detection rules,
and automated alerting.

A custom Splunk application and dedicated dashboards
were created to improve log visualization and
security monitoring.

## Lab Architecture
- **Virtualization Platform:** VMware Workstation Pro
- **SIEM Server (Linux VM)**
  - Splunk Enterprise
  - Splunk Technology Add-ons
  - UFW Firewall
  - Custom SOC Application
  - Detections & Alerts
- **Monitored Endpoint (Windows 11 VM):**
  - Splunk Universal Forwarder – Log collection and forwarding
  - Microsoft Sysmon – Advanced endpoint telemetry
  - Windows Security Event Logs – Authentication and security auditing

![Lab Architecture](architecture/lab-architecture.png)

## Project Objectives

- Virtualized SOC infrastructure
- SIEM deployment and configuration
- Centralized Windows and Sysmon log collection
- Field extraction and normalization using Technology Add-ons
- Custom Splunk application with dedicated log views
- Basic security scenarios and detection testing using SPL
- Automated security alerts
- Centralized SOC monitoring dashboard

## Project Documentation

| Stage | Documentation |
|---|---|
| 01 | [Virtual Lab Infrastructure Setup](docs/01-lab-setup.md) |
| 02 | [Splunk Enterprise Deployment](docs/02-splunk-installation.md) |
| 03 | [Universal Forwarder Deployment](docs/03-universal-forwarder.md) |
| 04 | [Windows Event Collection](docs/04-windows-event-collection.md) |
| 05 | [Sysmon Deployment](docs/05-sysmon-deployment.md) |
| 06 | [Splunk Add-ons](docs/06-splunk-add-ons.md) |
| 07 | [Custom Splunk App](docs/07-custom-splunk-app.md) |
| 08 | [Basic Security Scenarios and Detection Testing](docs/08-security-scenarios.md) |
| 09 | [Alert Configuration](docs/09-alert-configuration.md) |
| 10 | [SOC Monitoring Dashboard](docs/10-soc-monitoring-dashboard.md) |

## Author
Kyjama
