# 09 - Alert Configuration

## Overview

The purpose of this stage is to validate automated
detection and alerting capabilities within the
configured Splunk environment.

Two alerts were configured based on previously
tested detection searches.

## Alert Configuration

Alerts were created using the Save As Alert option

| Parameter | Value |
| --- | --- |
| Alert Type | Scheduled |
| Cron Expression | */5 * * * * |
| Trigger Condition | Number of results greater than 0 |
| Trigger | Once |
| Trigger Action | Add to Triggered Alerts |
| Severity | Medium |
| Expiration | 24 hours |
| Throttling | Disabled |

![Alert Configuration](../screenshots/09-alert-configuration/01-alert-configuration.png)
![Alert Configuration](../screenshots/09-alert-configuration/02-alert-configuration-encoding.png)

## Configured Alerts

### Multiple Failed Logon Attempts

Detects five or more failed logon attempts against
the same account on a single host within a
five-minute search window.

- Data source: Windows Security
- Event ID: 4625
- Detection type: Threshold-based

### PowerShell Encoded Command

Detects PowerShell execution with the EncodedCommand
parameter.

- Data source: Sysmon
- Event ID: 1
- Detection type: Event-based

## Alert Validation

The previously performed security scenarios were
repeated to verify automated alert triggering.

Both alerts were successfully triggered and displayed
in the Triggered Alerts section of Splunk Web.

![Triggered Alerts](../screenshots/09-alert-configuration/03-triggered-alerts.png)

## Outcome

The configured alerts validated the ability of Splunk
to automatically execute detection searches and
generate alerts when predefined conditions are met.

The alerts were implemented for laboratory testing
rather than production security monitoring.
