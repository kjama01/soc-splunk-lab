# 03 - Universal Forwarder Deployment

## Overview

The purpose of this stage is to deploy Splunk Universal Forwarder on the Windows endpoint and establish communication with the central Splunk Enterprise server.

## Installation

Splunk Universal Forwarder was downloaded from the
official Splunk website and installed on the Windows
11 endpoint.

The default installation directory
`C:\Program Files\SplunkUniversalForwarder`

## Service Account Configuration

The Universal Forwarder was configured to run under
a dedicated least-privileged Windows service account:

`NT SERVICE\SplunkForwarder`

## Windows Service Configuration

The SplunkForwarder service was configured to start
automatically during system startup.

![Universal Forwarder Service](../screenshots/03-universal-forwarder/01-forwarder-service.png)

## Forwarding Configuration

The Universal Forwarder was configured to communicate with the Splunk Enterprise server.

| Parameter | Value |
| --- | --- |
| Receiving Indexer | 192.168.100.10 |
| Destination Port | 9997 |
| Protocol | TCP |

## Configuration Files

The Universal Forwarder configuration is managed
through files located in:

`C:\Program Files\SplunkUniversalForwarder\etc\system\local`

## Forwarding Connection Validation

The connection between the Universal Forwarder and
Splunk Enterprise was verified using the following
command:

```cmd
splunk.exe list forward-server
```

The receiving indexer was listed as an active.

![Forwarder Connection](../screenshots/03-universal-forwarder/02-forwarder-connection.png)
