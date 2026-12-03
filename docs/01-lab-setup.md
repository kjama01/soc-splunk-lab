# 01 - Virtual Lab Infrastructure Setup

## Overview

The purpose of this stage is to prepare the virtual infrastructure required for the SOC home lab, including system configuration, resource allocation, network configuration, and connectivity validation.

## Virtualization Platform

- VMware Workstation Pro
- Host memory: 16 GB RAM

## Virtual Machines
| Component | SIEM Server | Monitored Endpoint |
| --- | --- | --- |
| Operating System | Ubuntu | Windows 11 |
| Hostname | soc-splunk | SOC-WIN11-01 |
| RAM | 6 GB | 4 GB |
| vCPU | 2 | 4 |
| Disk Space | 60 GB | 80 GB |
| Network Mode | NAT | NAT |
| IP Address | 192.168.100.10 | DHCP |
| Role | SIEM Server | Windows Endpoint |

## Network Configuration

Both virtual machines will operate within the same VMware NAT network, allowing communication between the SIEM server and the monitored endpoint.

The SIEM server will use a static IP address to ensure a consistent destination for log forwarding.
| Network Parameter | Planned Value |
| --- | --- |
| Virtual Network Name | VMnet8 |
| Network Mode | NAT |
| Subnet | 192.168.100.0/24 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.100.2 |
| SIEM Server IP | 192.168.100.10 |
| Windows Endpoint IP | DHCP assigned |
| Log Forwarding Port | TCP 9997 |

### VMware NAT Configuration

Both virtual machines were connected to the VMnet8
NAT network.

![VMware NAT Network](../screenshots/01-lab-setup/01-vmware-nat-network.png)

### NAT Gateway and DHCP Configuration

The NAT gateway provides external network connectivity,
while the DHCP service automatically assigns network
parameters to the Windows endpoint.

![NAT Gateway](../screenshots/01-lab-setup/02-nat-gateway-settings.png)

![DHCP Configuration](../screenshots/01-lab-setup/03-dhcp-settings.png)

### Ubuntu Server Network Configuration

A static IPv4 address was configured using
Netplan to ensure a consistent destination for future
log forwarding.

![Ubuntu Network Configuration](../screenshots/01-lab-setup/04-ubuntu-server-baseline.png)

### Windows Endpoint Network Configuration

The Windows endpoint receives its network configuration
automatically through DHCP.

![Windows Network Configuration](../screenshots/01-lab-setup/05-windows-endpoint-baseline.png)

### Network Connectivity Validation

Network connectivity between the Windows endpoint
and the Ubuntu server was verified using ICMP.

![Connectivity Test](../screenshots/01-lab-setup/06-network-ping-test.png)
