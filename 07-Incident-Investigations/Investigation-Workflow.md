# SOC Incident Investigation Methodology

## Investigation Workflow

1. Receive the security alert.
2. Review alert severity and timestamp.
3. Identify the affected endpoint.
4. Examine associated security events.
5. Analyze usernames and command-line arguments.
6. Correlate related events using ProcessGuid where applicable.
7. Map detected behaviour to MITRE ATT&CK.
8. Determine whether the activity is authorized or malicious.
9. Document findings and response recommendations.
10. Close the incident with an appropriate classification.

## Investigated Scenarios

- INC-001: Potential Brute Force Activity.
- INC-002: Suspicious PowerShell Execution.

## Investigation Outcome

Both scenarios were authorized security simulations.
Detection rules successfully identified the tested behaviour.
No actual compromise was established by these tests.
