# SOC Alert Classification

## Alert 1: Repeated Failed Login

- Source IP: 103.45.67.89
- Target Account: user01
- Failed Attempts: 3
- Severity: Medium
- Status: Requires Investigation

## Alert 2: Repeated Admin Login Failure

- Source IP: 185.22.10.5
- Target Account: admin
- Failed Attempts: 3
- Severity: High
- Status: Requires Investigation

## Alert Handling

1. Review the source IP and account activity.
2. Check whether the login attempts were authorised.
3. Monitor for additional suspicious activity.
4. Escalate the alert if suspicious behaviour continues.

## SOC Analyst Decision

Both alerts are flagged for investigation.
No confirmed security breach is established
from the available simulated logs.
