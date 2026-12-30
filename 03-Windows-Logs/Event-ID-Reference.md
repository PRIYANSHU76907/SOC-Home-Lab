# Windows Event Log Analysis

## Windows Security Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful authentication |
| 4625 | Failed authentication |

## Sysmon Event IDs Observed

| Event ID | Description |
|---|---|
| 1 | Process creation |
| 4 | Sysmon service state change |
| 5 | Process termination |
| 11 | File creation |
| 12 | Registry object creation or deletion |
| 16 | Sysmon configuration change |
| 22 | DNS query |

## Log Sources

- Windows Security
- Windows Application
- Windows System
- Microsoft-Windows-Sysmon/Operational

## Analysis Objectives

- Identify repeated authentication failures.
- Detect suspicious PowerShell execution.
- Investigate parent and child processes.
- Correlate events using ProcessGuid.
- Identify associated endpoint activity.
