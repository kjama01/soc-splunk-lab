# 04 - Windows Event Log Collection

## Overview

The purpose of this stage is to configure centralized
Windows Event Log collection using Splunk Universal Forwarder
and validate data ingestion into Splunk Enterprise.

## Event Log Permissions

The Universal Forwarder service account was added to
the built-in Event Log Readers group to provide access
to Windows Event Logs.

```cmd
net localgroup "Event Log Readers" "NT SERVICE\SplunkForwarder" /add
```

## Data Sources

The following Windows Event Logs were selected for collection:

| Event Log | Description |
| --- | --- |
| Security | Authentication, account activity and security auditing |
| System | Operating system and service-related events |
| Application | Application events and errors |

## Input Configuration

The `inputs.conf` file was configured in the Universal
Forwarder local configuration directory:

`C:\Program Files\SplunkUniversalForwarder\etc\system\local`

All selected event logs are forwarded to the dedicated
`windows` index using XML format.

| Parameter | Value |
| --- | --- |
| disabled | 0 |
| index | windows |
| renderXml | 1 |
| current_only | 0 |
| start_from | oldest |

Configuration is available here:

[inputs.conf](../configuration/windows/inputs.conf)

## Log Ingestion Validation

Successful Windows Event Log ingestion was verified
using the following SPL query:

```spl
index=windows
```

![Windows Event Ingestion](../screenshots/04-windows-event-collection/01-windows-event-logs.png)

The collected events were grouped by host and source
to validate the configured data sources:

```spl
index=windows
| stats count by host, source
```

![Event Source Validation](../screenshots/04-windows-event-collection/02-event-source-validation.png)

## Summary

Centralized Windows Event Log collection was successfully
implemented using Splunk Universal Forwarder.

Security, System and Application events are collected
and indexed in Splunk Enterprise, providing a foundation
for security monitoring.
