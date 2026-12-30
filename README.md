# SOC Home Lab - Threat Detection and Incident Investigation

## Project Overview

A hands-on Security Operations Center (SOC) home lab built
using Splunk Enterprise and Microsoft Sysmon to monitor
Windows endpoint activity, detect suspicious behaviour,
generate automated alerts and investigate security incidents.

The project demonstrates practical SOC Level 1 workflows
through controlled security simulations.

## Project Objectives

- Centralize Windows security and system logs.
- Monitor endpoint activity using Sysmon.
- Develop custom SPL detection rules.
- Generate automated security alerts.
- Investigate suspicious endpoint activity.
- Document incidents using MITRE ATT&CK.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Splunk Enterprise | SIEM and security monitoring |
| Microsoft Sysmon | Endpoint activity monitoring |
| Windows Event Logs | Security event collection |
| PowerShell | Configuration and controlled simulations |
| SPL | Log analysis and threat detection |
| MITRE ATT&CK | Threat classification |
| Markdown | Technical documentation |

## System Architecture

Windows Endpoint --> Windows Logs and Sysmon
--> Splunk SIEM --> Detection Rules and Dashboards
--> Security Alerts --> Investigation --> Incident Reports

[View Detailed Architecture](02-Architecture/Architecture.md)

## Key Achievements

- Collected over 6,000 Windows events during initial setup.
- Successfully indexed over 4,600 Sysmon events during testing.
- Integrated four Windows event log sources.
- Developed and validated two custom detection rules.
- Detected six failed authentication events.
- Investigated three suspicious PowerShell executions.
- Correlated twelve Sysmon events using ProcessGuid.
- Generated automated medium-severity security alerts.
- Created two security incident investigation reports.

## Detection Rules

| Detection | Event ID | Severity | MITRE ATT&CK |
|---|---|---|---|
| Potential Brute Force | 4625 | Medium | T1110 |
| Suspicious PowerShell | Sysmon 1 | Medium | T1059.001 |

## Incident Investigations

### INC-001 - Potential Brute Force

Detected repeated failed authentication attempts using
Windows Security Event ID 4625 and a threshold-based
Splunk detection rule.

### INC-002 - Suspicious PowerShell Execution

Detected PowerShell execution with hidden window parameters.
Investigated command-line arguments, parent processes,
process identifiers and associated file activity.

Both investigations involved authorized, benign simulations
designed to validate detection capabilities.

## Incident Reports

- [Brute Force Investigation](08-Incident-Reports/INC-001-Brute-Force-Investigation.md)
- [Suspicious PowerShell Investigation](08-Incident-Reports/INC-002-Suspicious-PowerShell-Investigation.md)

## Project Structure

```text
SOC-Home-Lab/
|-- 01-Lab-Setup/
|-- 02-Architecture/
|-- 03-Windows-Logs/
|-- 04-Splunk-Queries/
|-- 05-Detection-Rules/
|-- 06-Security-Dashboards/
|-- 07-Incident-Investigations/
|-- 08-Incident-Reports/
|-- 09-Screenshots/
|-- 10-Tools/
|-- README.md
```

## Project Screenshots

[View Implementation Screenshots](09-Screenshots/)

## Skills Demonstrated

- SIEM Monitoring
- Windows Event Log Analysis
- Endpoint Security Monitoring
- SPL Query Development
- Threat Detection
- Detection Engineering Fundamentals
- Security Alert Triage
- Process Correlation
- Incident Investigation
- MITRE ATT&CK Mapping
- Technical Documentation

## Limitations

This project uses a single Windows endpoint in a controlled
lab environment. Automated containment and multi-endpoint
monitoring are not implemented. Scheduled alert availability
depends on the Splunk license.

## Future Enhancements

- Linux endpoint integration.
- Centralized multi-endpoint monitoring.
- Threat intelligence enrichment.
- Network traffic analysis using Wireshark.
- Additional detection rules.
- Python-based security automation.

## Disclaimer

This project was developed for educational and defensive
cybersecurity purposes. All security simulations were
performed in an authorized personal lab environment.

## Author

Priyanshu Rana
