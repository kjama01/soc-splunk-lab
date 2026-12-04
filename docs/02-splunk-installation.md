# 02 - Splunk Enterprise Deployment

## Overview

The purpose of this stage is to deploy and configure Splunk Enterprise as the central log collection, indexing, and analysis platform for the SOC home lab.

## Deployment Environment

| **Parameter** | **Value** |
| --- | --- |
| Operating System | Ubuntu Server |
| Hostname | soc-splunk |
| IP Address | 192.168.100.10 |
| Software | Splunk Enterprise |

## Installation

Splunk Enterprise was downloaded from the official Splunk website and installed on Ubuntu Server using the Debian package manager (dpkg).

The application was installed in the default directory:
"/opt/splunk"

## Service Account Configuration

A dedicated Linux system account named "splunk" was created to run the application without root privileges.

The ownership of the installation directory was assigned to the dedicated "splunk" account.

![Splunk Installation](../screenshots/02-splunk-installation/01-splunk-installation.png)
![Splunk Start](../screenshots/02-splunk-installation/02-splunk-start.png)

## Initial Startup and Web Access

Splunk Enterprise was successfully started.

The web interface was accessed remotely at our Splunk address: http://192.168.100.10:8000.
![Splunk Web Interface](../screenshots/02-splunk-installation/03-splunk-web-interface.png)

## Systemd Service Configuration

Splunk Enterprise was configured as a systemd-managed
service to ensure automatic startup after a system reboot.

```bash
sudo /opt/splunk/bin/splunk enable boot-start -systemd-managed 1 -user splunk -group splunk
```

Automatic startup and service availability were
successfully validated after rebooting the Ubuntu server.

![Splunk Systemd Service](../screenshots/02-splunk-installation/04-splunk-systemd-service.png)

## Firewall Configuration

Ubuntu's Uncomplicated Firewall (UFW) was enabled
to restrict unnecessary inbound network traffic.

The following default policies were configured:
- Incoming traffic: Deny
- Outgoing traffic: Allow

Access to Splunk Web (TCP 8000) was restricted
to the physical host's VMware VMnet8 IP address.
