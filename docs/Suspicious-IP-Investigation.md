
# Suspicious IP Investigation - Microsoft Sentinel SOC Lab

## 1. Investigation Overview

This investigation focuses on identifying and analyzing suspicious source IP addresses using Microsoft Sentinel and Kusto Query Language (KQL).

SOC analysts investigate IP addresses to understand authentication patterns, identify unusual access activity, and correlate observed IPs with threat intelligence indicators.

## 2. Investigation Objectives

- Identify IP addresses generating unusually high sign-in activity.
- Detect IP addresses targeting multiple user accounts.
- Investigate successful sign-ins from previously unseen IP addresses.
- Correlate failed and successful authentication attempts.
- Match observed IP addresses with available threat intelligence.
- Document investigation findings and recommendations.

## 3. Data Sources

### SigninLogs

Contains Microsoft Entra ID authentication activity.

Important fields:

| Field | Description |
|---|---|
| TimeGenerated | Authentication event timestamp |
| IPAddress | Source IP address |
| UserPrincipalName | User account |
| AppDisplayName | Application |
| ResultType | Authentication result |
| LocationDetails | Geographic information |

### ThreatIntelIndicators

Contains STIX-based threat intelligence indicators ingested into Microsoft Sentinel.

Important fields:

| Field | Description |
|---|---|
| ObservableValue | Indicator value, such as an IP |
| ObservableKey | Observable type |
| Confidence | Indicator confidence |
| IsActive | Indicator activity status |
| ValidFrom | Indicator validity start |
| ValidUntil | Indicator expiration |

## 4. Investigation Methodology

### Step 1: Identify High-Activity IPs

Analyze authentication events grouped by source IP address.

Review total attempts, unique accounts, successful attempts, and failed attempts.

### Step 2: Identify IPs Targeting Multiple Accounts

Group failed authentication events by IP address.

Investigate IP addresses associated with multiple distinct accounts.

### Step 3: Investigate New Source IPs

Compare recent successful sign-ins against the previous 30-day IP baseline for each user.

New IP addresses should be reviewed for unusual authentication behavior.

### Step 4: Correlate Authentication Results

Investigate IP addresses associated with repeated failed attempts followed by successful authentication.

Review timestamps and authentication context.

### Step 5: Threat Intelligence Correlation

Compare observed authentication IP addresses with active indicators in the ThreatIntelIndicators table.

Review confidence, validity, and indicator context before making a classification.

## 5. Threat Intelligence Concepts

### IOC - Indicator of Compromise

An observable artifact that may indicate malicious activity.

Examples:

- Suspicious IP addresses.
- Malicious domains.
- File hashes.
- URLs associated with malicious infrastructure.

### IP Reputation

IP reputation investigation examines available intelligence about an IP address.

Relevant information includes:

- Abuse reports.
- Threat intelligence references.
- Hosting or network ownership.
- Geographical context.
- Indicator confidence and validity.

### Threat Intelligence Confidence

Confidence represents how strongly an intelligence provider believes an indicator is correct.

A high confidence score is useful context, but does not independently prove that an IP is attacking the organization.

## 6. SOC Analyst Investigation Checklist

- Identify the source IP address.
- Review associated user accounts.
- Analyze authentication timestamps.
- Examine failed and successful login patterns.
- Review application and location details.
- Check available threat intelligence.
- Validate indicator confidence and expiration.
- Assess potential business impact.
- Document evidence and investigation conclusions.
- Escalate confirmed suspicious activity.

## 7. Investigation Limitations

- High authentication volume alone does not confirm malicious activity.
- New IP addresses can result from VPNs, mobile networks, or travel.
- Shared public IP addresses can represent many legitimate users.
- Threat intelligence coverage may be incomplete.
- Indicators can expire or become outdated.
- Findings require analyst validation.

## 8. Recommended Response

If malicious activity is confirmed:

1. Escalate the investigation according to organizational procedures.
2. Review the affected accounts and related sign-in events.
3. Evaluate MFA and Conditional Access information.
4. Follow approved account-protection procedures.
5. Request network-level investigation or blocking through authorized teams when appropriate.
6. Preserve evidence and document response actions.

## 9. Conclusion

This exercise demonstrates IP-based authentication investigation, detection of unusual sign-in activity, baseline comparison, authentication correlation, and threat intelligence matching using Microsoft Sentinel.

An IP address should only be classified as malicious when sufficient contextual evidence supports that conclusion.

## 10. References

- Microsoft Sentinel Threat Intelligence:
  https://learn.microsoft.com/en-us/azure/sentinel/work-with-threat-indicators

- ThreatIntelIndicators Table:
  https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/ThreatIntelIndicators

- Microsoft Sentinel KQL Examples:
  https://learn.microsoft.com/en-us/azure/sentinel/datalake/kql-sample-queries

## Project Status

Day 4 - Suspicious IP Investigation and Threat Intelligence Correlation.

## Author

Pavan Elaprolu
