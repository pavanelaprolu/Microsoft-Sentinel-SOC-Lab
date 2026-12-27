
# Microsoft Sentinel - Technical Overview

## 1. Introduction

Microsoft Sentinel is a cloud-native Security Information and Event Management (SIEM) solution.

It helps security teams collect security data, detect threats, investigate suspicious activities, and respond to security incidents across cloud and on-premises environments.

It also supports Security Orchestration, Automation and Response (SOAR).

## 2. Why Microsoft Sentinel?

Traditional security monitoring can involve multiple tools and separate log sources.

Microsoft Sentinel provides centralized security monitoring and helps SOC analysts:

- Monitor security events.
- Detect suspicious login attempts.
- Identify potential threats.
- Investigate security incidents.
- Perform proactive threat hunting.
- Automate repetitive response activities.

## 3. Core Components

### A. Data Connectors

Data connectors collect security information from different sources, including:

- Microsoft Entra ID
- Microsoft Defender
- Azure resources
- Windows and Linux systems
- Third-party security solutions

### B. Log Analytics Workspace

The workspace provides the log storage and querying foundation used by the Sentinel SIEM experience.

Security analysts can investigate collected information using KQL.

### C. Analytics Rules

Analytics rules examine incoming security data and identify suspicious patterns.

Examples:

- Multiple failed login attempts.
- Suspicious authentication activity.
- Unusual network connections.
- Potential brute-force attacks.

### D. Incidents

Incidents group related alerts and provide analysts with a way to investigate and manage potential security threats.

### E. Workbooks

Workbooks provide visual dashboards and reports for monitoring security activities.

### F. Threat Hunting

Threat hunting allows analysts to proactively search security data for suspicious behavior before an alert is generated.

### G. Automation Rules and Playbooks

Automation rules help manage incident workflows.

Playbooks use Azure Logic Apps to automate response and remediation activities.

## 4. SIEM and SOAR

### SIEM

Security Information and Event Management.

Main functions:

- Security log collection.
- Event correlation.
- Threat detection.
- Alert generation.
- Security investigation.

### SOAR

Security Orchestration, Automation and Response.

Main functions:

- Incident workflow automation.
- Automated alert handling.
- Response orchestration.
- Integration with external services.

## 5. SOC Analyst Workflow

1. Collect security logs.
2. Monitor security events.
3. Identify suspicious activity.
4. Investigate alerts and incidents.
5. Determine severity and impact.
6. Recommend or perform appropriate response actions.
7. Document investigation findings.

## 6. Kusto Query Language (KQL)

KQL is used to query and analyze log data.

It supports:

- Filtering events.
- Searching for suspicious activity.
- Grouping events.
- Counting failed login attempts.
- Identifying unusual IP addresses.

KQL examples and investigation queries will be documented in the queries directory during subsequent project days.

## 7. Project Investigation Scenarios

This lab focuses on:

- Failed login analysis.
- Suspicious IP investigation.
- Authentication monitoring.
- Analytics rule explanation.
- Incident response workflow.

## 8. Conclusion

Microsoft Sentinel provides SOC teams with centralized security monitoring, threat detection, investigation, hunting, and response capabilities.

This project demonstrates foundational SIEM operations and practical investigation techniques relevant to an entry-level SOC Analyst role.

## References

- Microsoft Sentinel Overview:
  https://learn.microsoft.com/en-us/azure/sentinel/sentinel-overview

- Microsoft Sentinel SIEM:
  https://learn.microsoft.com/en-us/azure/sentinel/overview

- Microsoft Sentinel Documentation:
  https://learn.microsoft.com/en-us/azure/sentinel/
