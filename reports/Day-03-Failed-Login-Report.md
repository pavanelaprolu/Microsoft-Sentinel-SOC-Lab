
# Day 03 - Failed Login Investigation Report

## Case Information

| Field | Details |
|---|---|
| Case ID | SENTINEL-003 |
| Investigation Type | Failed Login Analysis |
| Platform | Microsoft Sentinel |
| Data Source | SigninLogs |
| Time Window | Last 24 Hours |
| Analyst | Pavan Elaprolu |
| Status | Investigation Exercise |

## 1. Alert Description

This investigation exercise focuses on repeated failed authentication attempts that may indicate brute-force or password spraying activity.

## 2. Investigation Questions

1. Which accounts experienced repeated failed login attempts?
2. Which source IP addresses generated the failures?
3. Were multiple accounts targeted by the same IP?
4. Were repeated failures observed within a short time window?
5. Were any related successful sign-ins observed?

## 3. KQL Queries Used

- Query 1: Failed Login Events
- Query 2: Repeated Failed Login Accounts
- Query 3: IP Addresses Targeting Multiple Accounts
- Query 4: Potential Brute-Force Patterns

Reference: queries/Failed-Login-Detection.kql

## 4. Evidence Collection

| Evidence | Result |
|---|---|
| Total failed attempts | Pending query execution |
| Affected accounts | Pending query execution |
| Source IP addresses | Pending query execution |
| Repeated failures | Pending query execution |
| Related successful logins | Pending query execution |

## 5. Analyst Assessment

The identified patterns must be reviewed against legitimate authentication behavior and organizational context.

A failed login pattern alone is insufficient to confirm an attack.

## 6. Recommended Response

If suspicious activity is confirmed:

- Review the affected account's sign-in history.
- Validate the activity with the account owner or security team.
- Review MFA and Conditional Access events.
- Follow organizational account-protection procedures.
- Escalate confirmed incidents to the appropriate security team.
- Document investigation evidence and actions.

## 7. MITRE ATT&CK

T1110 - Brute Force

T1110.001 - Password Guessing

T1110.003 - Password Spraying

## 8. Final Conclusion

This investigation exercise demonstrates failed authentication monitoring and KQL-based identification of potential credential attacks using Microsoft Sentinel.

Actual findings will be recorded after executing the queries against available sign-in logs.

## Report Status

Day 03 - Documentation and detection queries prepared.

Execution evidence: Pending.
