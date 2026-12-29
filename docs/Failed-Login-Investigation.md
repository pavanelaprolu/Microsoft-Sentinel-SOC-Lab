
# Failed Login Analysis - Microsoft Sentinel SOC Lab

## 1. Investigation Overview

This investigation focuses on identifying repeated failed authentication attempts using Microsoft Sentinel and Kusto Query Language (KQL).

Failed login monitoring helps SOC analysts identify suspicious authentication patterns and potential credential-based attacks.

## 2. Investigation Objectives

- Identify failed authentication events.
- Detect accounts experiencing repeated login failures.
- Identify source IP addresses generating suspicious activity.
- Investigate possible brute-force attempts.
- Identify possible password spraying patterns.
- Document investigation findings.

## 3. Data Source

Primary table: SigninLogs

This table contains Microsoft Entra ID sign-in activity.

Important fields:

| Field | Description |
|---|---|
| TimeGenerated | Event timestamp |
| UserPrincipalName | Account attempting authentication |
| IPAddress | Source IP address |
| AppDisplayName | Application involved |
| ResultType | Authentication result code |
| ResultDescription | Explanation of the result |

ResultType "0" indicates success. Other result codes generally represent unsuccessful sign-ins.

## 4. Investigation Methodology

### Step 1: Review Failed Authentication Events

Retrieve failed authentication events from the previous 24 hours.

### Step 2: Identify Targeted Accounts

Group failed login events by user account.

Identify accounts with five or more failed attempts.

### Step 3: Investigate Source IP Addresses

Group failed sign-in events by IP address.

Identify IP addresses associated with failures against three or more distinct accounts.

### Step 4: Identify Potential Brute-Force Patterns

Group authentication failures by IP address, user account, and ten-minute time window.

Flag groups containing five or more failures for further investigation.

## 5. Attack Patterns

### Brute-Force Attack

An attacker repeatedly attempts different passwords against a targeted account.

### Password Spraying

An attacker attempts a small set of commonly used passwords against multiple user accounts.

Both patterns can generate repeated authentication failures.

## 6. SOC Analyst Investigation Checklist

- Review event timestamps.
- Identify affected user accounts.
- Examine source IP addresses.
- Review authentication failure reasons.
- Check whether multiple accounts are targeted.
- Review related successful sign-ins.
- Assess the severity and business impact.
- Escalate suspicious activity according to organizational procedures.

## 7. Detection Limitations

- Failed sign-ins do not automatically indicate malicious activity.
- Multiple failures can result from legitimate user errors.
- Thresholds must be adjusted to the environment.
- IP addresses may represent shared networks or VPN gateways.
- Investigation requires sufficient authentication log coverage.

## 8. Investigation Conclusion

This exercise demonstrates how Microsoft Sentinel KQL queries can help identify repeated failed authentication attempts, targeted accounts, suspicious IP activity, and potential brute-force or password spraying patterns.

All detections require analyst validation before classifying activity as malicious.

## 9. MITRE ATT&CK Mapping

Tactic: Credential Access

Technique: T1110 - Brute Force

Sub-techniques:

- T1110.001 - Password Guessing
- T1110.003 - Password Spraying

Reference:
https://attack.mitre.org/techniques/T1110/

## 10. Project Status

Day 3 - Failed Login Analysis and KQL Detection Queries.

## Author

Pavan Elaprolu
