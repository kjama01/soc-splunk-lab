# 06 - Splunk Add-ons and Data Normalization

## Overview

The purpose of this stage is to improve the usability
of collected Windows and Sysmon telemetry through
field extraction and data normalization.

## Initial Data Assessment

Windows events were successfully indexed in XML format.
However, important security-related fields were not
automatically extracted in the initial configuration.

This limited the ability to perform structured searches and 
event correlation.

The available fields were examined using the `fieldsummary`
command for both data sources.

### Windows Event Logs

```spl
index=windows source="WinEventLog:Security"
| fieldsummary
| table field count
```

### Sysmon Events

```spl
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| fieldsummary
| table field count
```

### Security Field Validation

A targeted search was performed to verify the availability
of specific security-related fields.

```spl
index=windows sourcetype="XmlWinEventLog:Security"
| table _time host EventCode EventID SubjectUserName
```
![Windows Fields After Extraction](../screenshots/06-splunk-add-ons/02-fields-after-extraction.png)
![Windows Field Extraction Details](../screenshots/06-splunk-add-ons/02-fields-after-extraction01.png)
![Sysmon Fields After Extraction](../screenshots/06-splunk-add-ons/03-sysmon-after-extraction.png)

## Technology Add-ons

The following add-ons were installed on the Splunk
Enterprise server:

| Add-on | Purpose |
| --- | --- |
| Splunk Add-on for Microsoft Windows | Windows Event Log extraction and normalization |
| Splunk Add-on for Sysmon | Sysmon telemetry extraction and normalization |

Installation sources:

[Splunk Add-on for Microsoft Windows](https://splunkbase.splunk.com/app/742)
[Splunk Add-on for Sysmon](https://splunkbase.splunk.com/app/5709)

## Design Decisions and Rationale

Windows Event Logs and Sysmon are widely supported
data sources with established Splunk integrations.
Therefore, I decided to use existing Technology Add-ons
to simplify configuration, ensure consistent field
extraction, and improve maintainability.

Custom `props.conf` and `transforms.conf` configurations
are more appropriate when integrating unsupported data
sources or when existing add-ons require customization.

## Field Extraction Validation

The original field extraction query was executed
again after installing the Windows add-on.

Additional security-related fields became available
for structured searches and event analysis.

![Field Extraction After](../screenshots/06-splunk-add-ons/02-fields-after-extraction.png)
![Field Extraction After](../screenshots/06-splunk-add-ons/02-fields-after-extraction01.png)
![Field Extraction After](../screenshots/06-splunk-add-ons/03-sysmon-after-extraction.png)

## Outcome

The installation of Technology Add-ons enabled structured
access to Windows and Sysmon telemetry through search-time
field extraction, while preserving the original XML events.
