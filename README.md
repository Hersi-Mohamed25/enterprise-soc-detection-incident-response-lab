# Enterprise SOC Detection & Incident Response Lab

## Project Overview

Designed and implemented a hands-on Security Operations Center (SOC) lab to collect, centralize, monitor, and investigate Windows endpoint security telemetry using Splunk Enterprise.

The lab simulates common SOC analyst responsibilities, including log ingestion, security event monitoring, suspicious activity detection, investigation, and incident documentation.

The project uses a Windows 11 endpoint with Sysmon and Splunk Universal Forwarder to collect endpoint telemetry and forward it to a centralized Splunk Enterprise server running on Ubuntu Server.

## Lab Architecture

The lab consists of a Windows 11 physical endpoint and an Ubuntu Server virtual machine hosted in VirtualBox.

**Windows 11 Endpoint**
- Hostname: surface-studio
- Sysmon for endpoint telemetry collection
- Splunk Universal Forwarder for log forwarding
- Windows Security, System, Application, and Sysmon event logs

**Ubuntu Server**
- Ubuntu Server 24.04.5 LTS
- Splunk Enterprise 10.6.2.5
- Centralized log ingestion, searching, and analysis
- Receiving port: 9997

**Data Flow**

Windows 11 Endpoint → Splunk Universal Forwarder → Splunk Enterprise on Ubuntu Server

The environment uses VirtualBox host-only networking to connect the Windows endpoint to the Ubuntu Splunk server.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Splunk Enterprise 10.6.2.5 | Centralized log ingestion, searching, and analysis |
| Splunk Universal Forwarder | Forwarded Windows event logs to Splunk |
| Sysmon | Captured detailed Windows endpoint telemetry |
| Ubuntu Server 24.04.5 LTS | Hosted Splunk Enterprise |
| Windows 11 | Monitored endpoint |
| VirtualBox 7.1.6 | Virtualization and lab networking |
| Splunk Search Processing Language (SPL) | Detection searches and event analysis |
| MITRE ATT&CK | Referenced adversary techniques during investigations |

## Security Investigations

Five hands-on investigations were conducted using Windows endpoint telemetry collected in Splunk.

### 1. PowerShell Execution Policy Bypass
- Identified PowerShell execution using the `-ExecutionPolicy Bypass` parameter.
- Reviewed process details, parent process, and command-line arguments.
- MITRE ATT&CK: T1059.001 – PowerShell.
- Result: Identified controlled, benign lab activity.

### 2. Encoded PowerShell Execution
- Detected PowerShell processes using the `-EncodedCommand` parameter.
- Reviewed command-line evidence and encoded execution patterns.
- MITRE ATT&CK: T1059.001 – PowerShell.
- Result: Identified controlled, benign encoded execution.

### 3. Suspicious Process Execution
- Investigated process creation involving PowerShell, Command Prompt, and whoami.
- Reconstructed the parent-child process relationship.
- MITRE ATT&CK: T1059 – Command and Scripting Interpreter.
- Result: Documented a benign process execution chain.

### 4. Failed Logon Analysis
- Analyzed Windows Security Event ID 4625.
- Extracted usernames, logon types, source addresses, and failed attempt counts.
- MITRE ATT&CK: T1110 – Brute Force (behavioral reference).
- Result: Identified five failed network logon attempts against an invalid username, originating from the local host through the loopback interface.

### 5. Network Connection Analysis
- Investigated Sysmon Event ID 3 network connection telemetry.
- Reviewed process names, source and destination addresses, ports, and connection status.
- MITRE ATT&CK: T1049 – System Network Connections Discovery (investigative reference).
- Result: Identified expected lab and application network connections.

## SOC Monitoring Dashboard

Created an Enterprise SOC Monitoring Dashboard in Splunk to provide a centralized view of Windows endpoint telemetry.

The dashboard includes five panels:

1. Windows Event Log Overview
2. PowerShell Activity
3. Failed Logon Activity
4. Network Connection Activity
5. Process Execution Activity

The panels use SPL searches to summarize Windows event activity, PowerShell execution, failed authentication attempts, process creation, and network connections.

A dashboard screenshot is included in the project's Screenshots folder.

## Skills Demonstrated

- SIEM deployment and configuration
- Windows event log collection and centralized ingestion
- Sysmon endpoint telemetry analysis
- Splunk SPL search development
- PowerShell process monitoring
- Failed authentication analysis
- Process execution investigation
- Network connection analysis
- MITRE ATT&CK technique mapping
- Security investigation documentation
- SOC dashboard development

## Lab Scope and Limitations

This project was conducted in a controlled, personal lab environment using a Windows 11 endpoint and an Ubuntu-based Splunk server.

Suspicious-looking activity was intentionally generated for testing and investigation. The events documented in this project represent authorized lab activity and are not confirmed real-world attacks.

The project demonstrates foundational SOC monitoring, detection, investigation, and documentation workflows.

## Project Evidence

- Dashboard screenshot: `Screenshots/06-Enterprise-SOC-Monitoring-Dashboard.png`
- Investigation reports: `Incident-Reports/`
- SPL detection searches: `Splunk-Queries/`
- Sysmon configuration: `Sysmon/`