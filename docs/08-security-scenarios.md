# 08 - Basic Security Scenarios and Detection Testing

## Overview

The purpose of this stage is to perform basic security
scenarios to validate log collection, field extraction,
and detection capabilities within the configured
Splunk environment.

These controlled scenarios serve as an introduction
to detection engineering rather than an advanced
attack simulation or incident investigation.


## Scenario 01 - Multiple Failed Logon Attempts

### Simulation

Six unsuccessful login attempts were manually performed
on the Windows 11 endpoint.

### Investigation

```spl
index=windows source="XmlWinEventLog:Security" EventCode=4625
| table _time host EventCode TargetUserName LogonType IpAddress Status
```

![Failed Logon Investigation](../screenshots/08-security-scenarios/01-failed-logon-investigation.png)

### Detection

The detection identifies five or more failed logon
attempts against the same account on a single host
within a fifteen-minute search window.

```spl
index=windows source="XmlWinEventLog:Security" EventCode=4625
| stats count AS failed_attempts by host TargetUserName
| where failed_attempts >= 5
```

![Failed Logon Detection](../screenshots/08-security-scenarios/02-failed-logon-detection.png)

## Scenario 02 - PowerShell Encoded Command

### Simulation

Four PowerShell commands were executed to compare
standard command execution with Base64-encoded
command execution.

```cmd
powershell.exe -NoProfile -Command "Get-Date"
powershell.exe -NoProfile -EncodedCommand RwBlAHQALQBEAGEAdABlAA==
powershell.exe -NoProfile -Command "Get-Service | Select-Object -First 5"
powershell.exe -NoProfile -EncodedCommand RwBlAHQALQBTAGUAcgB2AGkAYwBlACAAfAAgAFMAZQBsAGUAYwB0AC0ATwBiAGoAZQBjAHQAIAAtAEYAaQByAHMAdAAgADUA
```

### Investigation

```spl
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 Image="*powershell*"
| table _time host User Image CommandLine ParentImage
```

![PowerShell Investigation](../screenshots/08-security-scenarios/04-powershell-investigation.png)

### Detection

The detection identifies PowerShell processes executed
with the EncodedCommand parameter.

```spl
index=windows source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 Image="*powershell.exe*" CommandLine="*-EncodedCommand*"
| table _time host User Image CommandLine ParentImage
```

![PowerShell Detection](../screenshots/08-security-scenarios/03-powershell-detection.png)

## Scenario 03 - Local User Account Creation

### Simulation

A local test account was created using:

```cmd
net user backup * /add
```

### Investigation

```spl
index=windows source="XmlWinEventLog:Security" EventCode=4720 | tojson
```

![Account Creation Investigation](../screenshots/08-security-scenarios/06-account-creation-investigation.png)

### Detection

Windows Event ID 4720 was used to identify
new user account creation.

```spl
index=windows source="XmlWinEventLog:Security" EventCode=4720
| table _time host SubjectUserName TargetUserName TargetSid
```

![Account Creation Detection](../screenshots/08-security-scenarios/05-account-creation-detection.png)

## Scenario 04 - Administrators Group Modification

### Simulation

The previously created test account was added
to the local Administrators group.

```cmd
net localgroup Administrators backup /add
```

### Investigation

```spl
index=windows source="XmlWinEventLog:Security" EventCode=4732 | tojson
```

![Group Modification Investigation](../screenshots/08-security-scenarios/09-group-modification-investigation.png)

### Detection

The detection uses Event ID 4732 and target group name to identify additions
to the local Administrators group.

```spl
index=windows source="XmlWinEventLog:Security" EventCode=4732 TargetUserName="Administrators"
| table _time host SubjectUserName TargetUserName MemberName MemberSid
```

![Group Modification Detection](../screenshots/08-security-scenarios/08-group-modification-detection.png)

## Scenario 05 - Scheduled Task Creation

### Simulation

A scheduled task was created using schtasks.exe
to generate scheduled task creation telemetry.

### Audit Policy Configuration

Initially, Windows Security Event ID 4698 was
not available.

The required audit policy was enabled using:

```cmd
auditpol /set /subcategory:"Other Object Access Events" /success:enable
```

The configuration was verified using:

```cmd
auditpol /get /subcategory:"Other Object Access Events"
```

After restarting the endpoint and repeating the test,
Event ID 4698 was successfully generated.

### Investigation

```spl
index=windows source="XmlWinEventLog:Security" EventCode=4698
```

![Scheduled Task Investigation](../screenshots/08-security-scenarios/11-scheduled-task-investigation.png)

### Detection

```spl
index=windows source="XmlWinEventLog:Security" EventCode=4698
| table _time host SubjectUserName TaskName TaskContent
```

![Scheduled Task Detection](../screenshots/08-security-scenarios/10-scheduled-task-detection.png)

## Detection Management

The detection searches were saved as reports within
the custom SOC Home Lab application for reuse
and further alert configuration.

## Outcome

The controlled scenarios validated the ability of
the configured SIEM environment to collect,
process and detect selected security-related events.

The implemented detections are intended for
laboratory testing and are not production-ready
detection rules.
