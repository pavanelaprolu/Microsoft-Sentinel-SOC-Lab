
# Day 04 - Suspicious IP Investigation Report

## Case Information

| Field | Details |
|---|---|
| Case ID | SENTINEL-004 |
| Investigation Type | Suspicious IP Investigation |
| Platform | Microsoft Sentinel |
| Primary Data Source | SigninLogs |
| Threat Intelligence Source | ThreatIntelIndicators |
| Analyst | Pavan Elaprolu |
| Status | Investigation Exercise |

## 1. Investigation Summary

This investigation exercise examines suspicious authentication source IP addresses using Microsoft Sentinel KQL queries.

The objective is to identify unusual authentication volumes, multiple-account targeting, new source IP addresses, and potential matches against threat intelligence indicators.

## 2. Investigation Queries

1. High Sign-in Activity by IP.
2. IP Addresses Targeting Multiple Accounts.
3. Successful Sign-ins from New IPs.
4. Failed and Successful Login Correlation.
5. Threat Intelligence IP Correlation.

Reference: queries/Suspicious-IP-Investigation.kql

## 3. Evidence Collection

| Evidence | Status |
|---|---|
| High-activity source IPs | Pending execution |
| IPs targeting multiple accounts | Pending execution |
| New IP sign-in activity | Pending execution |
| Failed-to-successful patterns | Pending execution |
| Threat intelligence matches | Pending execution |

## 4. Threat Intelligence Review

For every matched indicator, record:

- Source IP address.
- Intelligence source.
- Confidence score.
- Indicator validity.
- Associated threat context.
- Investigation timestamp.

Do not classify an IP as malicious based only on an unverified reputation result.

## 5. Analyst Assessment

The investigation findings must be correlated with authentication history, account behavior, geographical context, and available threat intelligence.

An unfamiliar IP or high login volume alone does not confirm a security incident.

## 6. Recommended Actions

- Review related authentication events.
- Validate unusual activity with the appropriate security team.
- Examine account security and MFA events.
- Escalate confirmed malicious activity.
- Follow authorized network-blocking procedures.
- Preserve investigation evidence.

## 7. Final Conclusion

This exercise demonstrates practical suspicious IP investigation techniques using Microsoft Sentinel, KQL, authentication analysis, and threat intelligence correlation.

Actual IP findings and evidence will be added after successful query execution against an appropriately configured workspace.

## Report Status

Day 04 - Investigation queries and documentation prepared.

Execution evidence: Pending.

## Analyst

Pavan Elaprolu
