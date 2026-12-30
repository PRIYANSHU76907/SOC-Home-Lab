# INC-001: Brute Force Investigation

## Incident Overview
- Incident ID: INC-001
- Date: 28 December 2026
- Severity: Medium
- Endpoint: SIDHU
- Detection Tool: Splunk Enterprise
- Log Source: Windows Security
- Event ID: 4625
- Status: Closed - Authorized Simulation

## Incident Description
Multiple failed authentication attempts were detected on the Windows endpoint during a controlled security simulation.

## Detection Method
A custom Splunk detection rule was configured to identify three or more failed login events within a 15-minute period.

## SPL Detection Query

```spl
index=main source="WinEventLog:Security" EventCode=4625 earliest=-15m latest=now
| stats count AS Failed_Attempts by host
| where Failed_Attempts >= 3
| eval Severity="Medium"
| eval Alert="Potential Brute Force Activity"
| table host Failed_Attempts Severity Alert

## Step 2: Write the suspicious PowerShell investigation report

Copy and paste this entire block:

```powershell
@'
# INC-002: Suspicious PowerShell Investigation

## Incident Overview
- Incident ID: INC-002
- Date: 30 December 2026
- Severity: Medium
- Endpoint: SIDHU
- Detection Tool: Splunk Enterprise
- Log Source: Microsoft Sysmon
- Status: Closed - Authorized Simulation

## Incident Description
PowerShell processes using hidden window parameters were detected through Sysmon process creation logs.

## Detection Method
A custom Splunk detection rule identified PowerShell executions containing the WindowStyle Hidden parameter.

## Investigation Timeline
- 12:12:06 PM - Initial detection test
- 12:15:35 PM - Automated alert test
- 12:18:07 PM - Second automated alert test

## Investigation Findings
- Three PowerShell processes were identified.
- Process IDs: 29916, 17472 and 2032.
- All three shared parent process ID 31548.
- Initial PID-based correlation returned 16 events.
- ProcessGuid correlation isolated 12 relevant events.
- Four unrelated events were excluded due to PID reuse.

## Correlated Sysmon Events
- Event ID 1: Three process creation events.
- Event ID 11: Six file creation events.
- Event ID 5: Three process termination events.
- Event ID 3: No matching network events observed.
- Event ID 22: No matching DNS events observed.

## File Analysis
The generated temporary PSScriptPolicyTest files were consistent with normal PowerShell policy-checking behaviour.

## MITRE ATT&CK Mapping
- Tactic: Execution
- Technique: T1059.001 - PowerShell

## Incident Classification
- Detection verdict: True positive for tested behaviour.
- Security verdict: Benign authorized simulation.
- Containment required: No.

## Investigation Limitations
The absence of network and DNS events does not conclusively establish that no network activity occurred. Visibility depends on Sysmon configuration.

## Conclusion
The investigation validated endpoint monitoring, suspicious command-line detection, automated alerting, parent-child process analysis and ProcessGuid-based event correlation.
