# 05 - Sysmon Deployment

## Overview

The purpose of this stage is to extend endpoint visibility
by deploying Microsoft Sysmon and integrating its logs
with Splunk Enterprise.

Sysmon provides detailed system activity monitoring beyond
standard Windows Event Logs.

## Installation

Sysmon was downloaded from the official Microsoft
Sysinternals website and extracted to:

`C:\Sysmon`

The following command was used to install Sysmon
with a custom configuration file.

```cmd
Sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

## Sysmon Configuration

The SwiftOnSecurity Sysmon configuration was selected
as a baseline for endpoint security monitoring.

This configuration provides extended system activity
visibility while filtering common background noise.

Original project:
[SwiftOnSecurity/sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config)

The deployed configuration is available here:

[sysmonconfig.xml](../configs/windows/sysmonconfig.xml)

## Monitored Activity

The configuration provides visibility into selected
system activities, including:

| Event ID | Description |
| --- | --- |
| 1 | Process Creation |
| 3 | Network Connection |
| 5 | Process Termination |
| 6 | Driver Load |
| 8 | CreateRemoteThread |
| 11 | File Creation |
| 12-14 | Registry Activity |
| 19-21 | WMI Activity |
| 22 | DNS Query |

## Service Validation

The Sysmon service were verified using
the following command:

```cmd
sc query Sysmon64
```

![Sysmon Installation](../screenshots/05-sysmon-deployment/01-sysmon-installation.png)

## Splunk Integration

Sysmon generates events in the following Windows
Event Log channel:

`Microsoft-Windows-Sysmon/Operational`

The existing Universal Forwarder configuration
was extended to collect Sysmon events.

```ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = windows
renderXml = 1
current_only = 0
start_from = oldest
```

The Universal Forwarder service was restarted
to apply the updated configuration.

```cmd
net stop SplunkForwarder
net start SplunkForwarder
```

The complete input configuration is available here:

[inputs.conf](../configs/windows/inputs.conf)

## Log Ingestion Validation

Successful Sysmon event ingestion was verified
in Splunk Enterprise using the following SPL query:

```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
```

![Sysmon Ingestion](../screenshots/05-sysmon-deployment/02-sysmon-splunk-logs.png)

## Summary

Sysmon was successfully deployed and integrated
with the existing SIEM infrastructure.

The additional endpoint telemetry provides a foundation
for threat detection, process analysis, network activity
monitoring and incident investigation.
