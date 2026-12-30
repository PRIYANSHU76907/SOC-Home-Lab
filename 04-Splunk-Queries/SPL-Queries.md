# SPL Query Collection

## Total Indexed Events

index=main | stats count

## Log Source Distribution

index=main | stats count by source

## Successful Logins

index=main source="WinEventLog:Security" EventCode=4624

## Failed Logins

index=main source="WinEventLog:Security" EventCode=4625

## Sysmon Event Distribution

index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
| stats count by EventCode
| sort - count

## Process Creation Monitoring

index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| table _time host Image CommandLine ParentImage ProcessGuid

## Failed Authentication Analysis

index=main source="WinEventLog:Security" EventCode=4625
| stats count by host Account_Name
| sort - count
