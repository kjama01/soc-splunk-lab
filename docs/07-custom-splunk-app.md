# 07 - Custom Splunk App and Log Visualization

## Overview

The purpose of this stage is to create a dedicated SOC
workspace within Splunk, providing readable views of
Windows and Sysmon telemetry.

The custom application separates event visualization
and future detection logic from Add-ons.

## Application Configuration

A custom application was created using the Splunk
Web interface.

| Parameter | Value |
| --- | --- |
| Application Name | SOC Home Lab |
| Application ID | soc_home_lab |
| Version | 1.0.0 |
| Template | barebones |

## Design Decisions and Rationale

A dedicated application was selected instead of
storing custom dashboards and configurations within
the default Search & Reporting application.

This approach provides better organization,
and configuration separation.

Dashboards were created using the Splunk Web interface
and Classic Dashboards (Simple XML).

## Authentication

This dashboard provides a structured view of successful
and failed Windows logon events.

```spl
index=windows source="WinEventLog:Security"
(EventCode=4624 OR EventCode=4625)
| table _time host EventCode TargetUserName LogonType IpAddress
```

![Authentication](../screenshots/07-custom-splunk-app/01-authentication-view.png)

## Process Activity

This dashboard provides visibility into process
execution, command-line arguments, users and
parent processes using Sysmon Event ID 1.

```spl
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| table _time host User Image CommandLine ParentImage
```

![Process Activity](../screenshots/07-custom-splunk-app/02-process-activity-view.png)

## DNS Activity

This dashboard provides visibility into DNS queries using
Sysmon Event ID 22.

```spl
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=22
| table _time host User Image QueryName QueryResults
```

![DNS Activity](../screenshots/07-custom-splunk-app/03-dns-activity-view.png)

## Windows Events

This dashboard provides a centralized view of Windows
Security, System and Application event logs.

```spl
index=windows (source="WinEventLog:Security" OR source="WinEventLog:System" OR source="WinEventLog:Application")
| table _time host source EventCode signature
```

![Windows Events](../screenshots/07-custom-splunk-app/04-windows-events-view.png)

## Custom Navigation

The application navigation menu was customized
to provide direct access to individual dashboards,
simplifying access to different types of telemetry.

![Custom Navigation](../screenshots/07-custom-splunk-app/05-custom-navigation.png)

## Configuration Management

Dashboards were created using the Save As option
in Splunk Web, allowing Splunk to automatically
generate their XML configurations.

Both dashboard and navigation XML configurations
are stored in the project repository.

[Application configuration](../configuration/splunk/soc_home_lab/)

## Outcome

A dedicated SOC application was created with structured
and readable views of Windows and Sysmon telemetry,
improving accessibility and usability of collected
security events.
