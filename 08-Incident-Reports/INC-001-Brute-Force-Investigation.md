# INC-001: Brute Force Investigation

## Incident Overview
Incident ID: INC-001
Date: 28 December 2026
Severity: Medium
Endpoint: SIDHU
Detection Tool: Splunk Enterprise
Log Source: Windows Security
Event ID: 4625
Status: Closed - Authorized Simulation

## Incident Description
Multiple failed authentication attempts were detected
on a Windows endpoint during a controlled simulation.

## Detection Method
A custom Splunk rule detected three or more failed
authentication events within a 15-minute period.

## SPL Detection Query
index=main source="WinEventLog:Security" EventCode=4625 earliest=-15m latest=now
| stats count AS Failed_Attempts by host
| where Failed_Attempts >= 3
| eval Severity="Medium"
| eval Alert="Potential Brute Force Activity"
| table host Failed_Attempts Severity Alert

## Investigation Findings
- Six failed authentication events were detected.
- Affected endpoint: SIDHU.
- Test account: SOC_Test_Invalid.
- Source address: ::1 (IPv6 loopback).
- Logon Type: 2 (Interactive).
- Scheduled Splunk alert triggered successfully.

## MITRE ATT&CK Mapping
Tactic: Credential Access
Technique: T1110 - Brute Force

## Incident Classification
Detection Verdict: True positive for tested behaviour.
Security Verdict: Benign authorized simulation.
Containment Required: No.

## Recommended Response
Investigate the source address, targeted account,
successful logins and surrounding activity.
Escalate confirmed malicious activity.

## Conclusion
The simulation successfully validated Windows
authentication monitoring, threshold-based detection
and automated security alert generation using Splunk.
