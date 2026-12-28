
# Kusto Query Language (KQL) - Practical Query Guide

## 1. Introduction

Kusto Query Language (KQL) is used in Microsoft Sentinel to search, filter, analyze, and investigate security log data.

SOC analysts use KQL to identify suspicious authentication activities, investigate IP addresses, monitor security events, and support threat detection.

## 2. Basic KQL Structure

A typical KQL query follows this structure:

```kusto
TableName
| where Condition
| summarize Aggregation
| project RequiredColumns
| order by ColumnName desc
| take 10
```

## 3. Important KQL Operators

| Operator | Purpose |
|---|---|
| where | Filters records |
| project | Selects specific columns |
| summarize | Aggregates records |
| count | Counts records |
| countif | Counts matching records |
| dcount | Counts distinct values |
| order by | Sorts query results |
| take | Limits returned records |
| extend | Creates calculated columns |
| distinct | Returns unique values |

## 4. Practical Query Investigations

### Query 1: Recent Sign-in Activity

Table: SigninLogs

Purpose:
Retrieve recent authentication events and inspect usernames, applications, IP addresses, and authentication results.

SOC Application:
Helps analysts understand recent authentication activity.

### Query 2: Successful vs Failed Sign-in Summary

Table: SigninLogs

Purpose:
Calculate successful and failed authentication attempts for each application.

SOC Application:
Helps identify applications experiencing unusual authentication failures.

### Query 3: Top IP Addresses by Sign-in Activity

Table: SigninLogs

Purpose:
Identify IP addresses generating the highest number of authentication events.

SOC Application:
Helps prioritize IP addresses for further investigation.

Note:
High activity alone does not prove malicious behavior.

### Query 4: Successful Sign-ins by Location

Table: SigninLogs

Purpose:
Summarize successful authentication events across geographical locations.

SOC Application:
Helps analysts investigate unusual geographical access patterns.

### Query 5: Windows Authentication Event Analysis

Table: SecurityEvent

Purpose:
Analyze Windows authentication events using Event IDs 4624 and 4625.

SOC Application:
Helps monitor successful and failed Windows logon activity.

## 5. Understanding KQL Query Results

When investigating query results, analysts should examine:

- Event timestamps.
- User accounts.
- Source IP addresses.
- Application names.
- Authentication result codes.
- Event frequency.
- Source locations.

Results must be interpreted in context before classifying activity as suspicious.

## 6. Important Security Investigation Concepts

### Authentication Monitoring

Monitoring successful and unsuccessful login attempts to identify abnormal access patterns.

### IP Address Analysis

Examining source IP addresses to identify unusual authentication activity.

### Event Aggregation

Grouping security events to understand activity frequency and identify patterns.

### Log Filtering

Reducing unnecessary records to focus on relevant security events.

## 7. Technical Limitations

These queries require the relevant tables and data connectors to be configured in Microsoft Sentinel.

SigninLogs requires Microsoft Entra sign-in data.

SecurityEvent requires Windows security event ingestion.

If the required data is unavailable, query execution may return an empty result or a missing-table error.

The query examples are provided as practical detection and investigation exercises. Actual execution results must be captured separately.

## 8. Conclusion

KQL is an essential skill for Microsoft Sentinel SOC analysts.

This exercise demonstrates foundational querying techniques, authentication analysis, IP activity aggregation, geographical analysis, and Windows security event monitoring.

## References

- Microsoft Learn - Common KQL Tasks:
  https://learn.microsoft.com/en-us/kusto/query/tutorials/common-tasks-microsoft-sentinel

- Microsoft Sentinel KQL Sample Queries:
  https://learn.microsoft.com/en-us/azure/sentinel/datalake/kql-sample-queries

- Microsoft Learn - KQL Training:
  https://learn.microsoft.com/en-us/training/paths/sc-200-utilize-kql-for-azure-sentinel/
