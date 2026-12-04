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

## Index Configuration

A dedicated event index named "windows" was created
to store logs collected from the Windows endpoint.

![Windows Index Configuration](../screenshots/02-splunk-installation/05-windows-index-configuration.png)

## Receiving Configuration

Splunk Enterprise was configured to listen on TCP port
9997 for incoming data from the Universal Forwarder.

## Firewall Configuration

Ubuntu's Uncomplicated Firewall (UFW) was enabled
to restrict unnecessary inbound network traffic.

### Default Policies

- Incoming traffic: Deny
- Outgoing traffic: Allow

### Inbound Rules

| Port | Protocol | Allowed Source | Purpose |
| --- | --- | --- | --- |
| 8000 | TCP | Physical host | Splunk Web access |
| 9997 | TCP | 192.168.100.0/24 | Log forwarding |

This configuration reduces the network attack surface
by allowing only the required inbound services.

![UFW Firewall Configuration](../screenshots/02-splunk-installation/06-ufw-firewall-configuration.png)

## Deployment Summary

Splunk Enterprise has been deployed as a central SIEM
platform running under a dedicated non-root system account.

The server is configured for automatic startup, restricted
network access, and incoming Windows event data.

