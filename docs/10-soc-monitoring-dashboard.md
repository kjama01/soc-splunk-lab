# 10 - SOC Monitoring Dashboard

## Overview

The purpose of this stage is to create a centralized
security monitoring dashboard providing a quick
overview of collected Windows and Sysmon telemetry.

## Dashboard Components

| Panel | Visualization | Purpose |
| --- | --- | --- |
| Total Events | Single Value | Total number of collected events |
| Failed Logons | Single Value | Failed authentication attempts |
| Process Creations | Single Value | Process execution activity |
| Encoded PowerShell | Single Value | PowerShell encoded command executions |
| Event Volume Over Time | Line Chart | Event activity over time |
| Events by Source | Bar Chart | Distribution of collected events |
| Recent Security Activity | Table | Selected security-related events |

## Implementation

Dashboard panels were created using SPL searches
and the built-in visualization features in Splunk Web.

The dashboard was configured as the default view
of the SOC Home Lab application.

![SOC Overview](../screenshots/10-soc-monitoring-dashboard/01-soc-overview-dashboard.png)

## Configuration Management

The automatically generated dashboard XML configuration
is stored in the project repository for maintenance.

## Outcome

A centralized monitoring dashboard was implemented
to provide a readable overview of endpoint telemetry
and selected security-related activity.
