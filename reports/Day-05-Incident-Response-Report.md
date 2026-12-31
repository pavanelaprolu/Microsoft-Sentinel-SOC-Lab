
# Day 05 - Analytics Rules and Incident Response Report

## Case Information

| Field | Details |
|---|---|
| Case ID | SENTINEL-005 |
| Project | Microsoft Sentinel SOC Lab |
| Investigation Type | Detection Engineering and Incident Response |
| Platform | Microsoft Sentinel |
| Data Source | SigninLogs |
| Analyst | Pavan Elaprolu |
| Status | Practical Lab Exercise |

## 1. Objective

Develop scheduled KQL detection logic to identify repeated failed login attempts and suspicious authentication activity involving multiple accounts.

Understand how alerts are generated and how SOC analysts manage security incidents.

## 2. Detection Rules

### Rule 1: Repeated Failed Login Detection

- Source: SigninLogs
- Detection: Five or more failures against one account from one IP within ten minutes.
- Suggested severity: Medium.
- MITRE ATT&CK: T1110.

### Rule 2: Multiple Account Targeting

- Source: SigninLogs
- Detection: One IP targeting three or more accounts within one hour.
- Suggested severity: High.
- MITRE ATT&CK: T1110.003.

## 3. Detection Configuration

| Configuration | Rule 1 | Rule 2 |
|---|---|---|
| Query frequency | 5 minutes | 5 minutes |
| Lookback | 10 minutes | 1 hour |
| Alert threshold | Greater than 0 | Greater than 0 |
| Incident creation | Enabled | Enabled |

## 4. Alert and Incident Workflow

1. Security events are collected.
2. Analytics rules evaluate the events.
3. Detection queries identify matching patterns.
4. Alerts are generated.
5. Incidents are created according to configured settings.
6. SOC analysts investigate the incidents.
7. Findings and response actions are documented.

## 5. Incident Investigation Checklist

- Review alert details.
- Identify affected accounts.
- Identify source IP addresses.
- Check event timestamps.
- Review related authentication events.
- Validate whether activity is malicious.
- Assign incident severity.
- Record investigation findings.
- Escalate confirmed threats.

## 6. Incident Response Recommendations

If malicious activity is confirmed:

- Follow organizational incident response procedures.
- Escalate the incident to the appropriate security team.
- Review account authentication and MFA activity.
- Follow authorized account-protection procedures.
- Coordinate containment with authorized administrators.
- Preserve investigation evidence.

## 7. Evidence Collection

| Evidence | Status |
|---|---|
| Rule 1 KQL query | Prepared |
| Rule 2 KQL query | Prepared |
| Analytics rule configuration | Documented |
| Actual alerts generated | Pending portal execution |
| Actual incidents created | Pending portal execution |
| Response actions | Workflow documented |

## 8. Final Assessment

This lab exercise demonstrates the design of scheduled detection rules and a structured SOC incident response workflow.

Actual alert generation and incident creation require a configured Microsoft Sentinel workspace with suitable authentication data.

No real security incident or successful portal deployment is claimed by this report.

## 9. Conclusion

The Day 5 exercise demonstrates foundational detection engineering, alert triage, incident classification, and response workflow documentation relevant to an entry-level SOC Analyst.

## Project Status

Day 05 - Detection rules and incident response documentation prepared.

Execution evidence: Pending.

## Analyst

Pavan Elaprolu
