# SOC Home Lab - System Architecture

## Overview

A Windows-based SOC Home Lab using Splunk Enterprise and
Microsoft Sysmon for security monitoring, threat detection,
automated alerting and incident investigation.

## Architecture Diagram

```mermaid
flowchart TD
    A[Windows Endpoint] --> B[Windows Event Logs]
    A --> C[Microsoft Sysmon]
    B --> D[Splunk Enterprise]
    C --> D
    D --> E[Centralized Log Index]
    E --> F[SPL Detection Engine]
    E --> G[Security Dashboard]
    F --> H[Brute Force Detection]
    F --> I[Suspicious PowerShell Detection]
    H --> J[Automated Alerts]
    I --> J
    J --> K[Incident Investigation]
    G --> K
    K --> L[Process Correlation]
    L --> M[MITRE ATT&CK Mapping]
    M --> N[Incident Reports]
```

## Technologies Used

- Windows
- Splunk Enterprise
- Microsoft Sysmon
- PowerShell
- Search Processing Language (SPL)
- MITRE ATT&CK
- Markdown and Mermaid

## Detection Rules

- Brute Force Detection - T1110
- Suspicious PowerShell Execution - T1059.001

## Project Scope

Single-endpoint security monitoring with automated alerts,
authorized attack simulations and manual incident investigation.
Automated containment is not implemented.
