
# Microsoft Sentinel SOC Lab

**A Practical SIEM Investigation and Detection Engineering Project**

## Project Overview

This repository contains a six-day Microsoft Sentinel SOC lab focused on security monitoring, KQL-based threat investigation, authentication analysis, suspicious IP investigation, analytics rule development, and incident response workflows.

The project demonstrates foundational skills relevant to Security Operations Center (SOC) Analyst L1 and Security Analyst roles.

## Project Objectives

- Understand Microsoft Sentinel SIEM architecture.
- Develop practical KQL investigation queries.
- Analyze failed authentication attempts.
- Investigate suspicious IP activity.
- Understand threat intelligence correlation.
- Develop analytics detection rule logic.
- Document SOC incident response workflows.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Microsoft Sentinel | SIEM and security monitoring |
| Azure Log Analytics | Log querying and analysis |
| KQL | Security investigation queries |
| Microsoft Entra ID | Authentication event source |
| MITRE ATT&CK | Threat technique mapping |
| Git | Version control |
| GitHub | Project documentation and portfolio |

## Project Modules

### Day 1 - Microsoft Sentinel Overview

- Repository setup.
- Sentinel architecture fundamentals.
- SIEM and SOAR concepts.

### Day 2 - KQL Query Development

- Authentication monitoring.
- Successful and failed sign-in analysis.
- IP activity aggregation.
- Windows authentication event analysis.

### Day 3 - Failed Login Analysis

- Repeated failed login detection.
- Targeted account identification.
- Potential brute-force investigation.
- Password spraying analysis.

### Day 4 - Suspicious IP Investigation

- High-volume IP activity.
- Multiple-account targeting.
- New source IP investigation.
- Threat intelligence correlation.

### Day 5 - Analytics Rules and Incident Response

- Scheduled detection rule development.
- Alert and incident concepts.
- Incident severity and classification.
- SOC incident response workflow.

### Day 6 - Final Validation

- Repository audit.
- Architecture documentation.
- Final project report.
- Documentation review.

## Repository Structure

```text
Microsoft-Sentinel-SOC-Lab/
│
├── README.md
├── .gitignore
│
├── data/
│   ├── raw/
│   └── processed/
│
├── docs/
│   ├── Microsoft-Sentinel-Overview.md
│   ├── Microsoft-Sentinel-Architecture.md
│   ├── KQL-Query-Guide.md
│   ├── Failed-Login-Investigation.md
│   ├── Suspicious-IP-Investigation.md
│   └── Analytics-Rules-Incident-Response.md
│
├── queries/
│   ├── KQL-Query-Examples.kql
│   ├── Failed-Login-Detection.kql
│   ├── Suspicious-IP-Investigation.kql
│   └── Analytics-Detection-Rules.kql
│
├── scripts/
│
├── reports/
│   ├── Day-03-Failed-Login-Report.md
│   ├── Day-04-Suspicious-IP-Report.md
│   ├── Day-05-Incident-Response-Report.md
│   └── Final-Project-Report.md
│
└── screenshots/
```

## Key Investigation Scenarios

1. Failed authentication monitoring.
2. Repeated login failure analysis.
3. Potential brute-force detection.
4. Password spraying investigation.
5. Suspicious source IP analysis.
6. Threat intelligence matching.
7. Security alert and incident response.

## MITRE ATT&CK Mapping

- T1110 - Brute Force
- T1110.001 - Password Guessing
- T1110.003 - Password Spraying

## Important Project Notes

This repository contains documented lab exercises and KQL detection logic.

Execution of the queries requires the relevant Microsoft Sentinel workspace tables and data connectors.

Actual portal deployment and generated alert evidence should only be claimed when verified in a configured environment.

No confidential organizational logs, credentials, or access tokens should be published.

## Learning Outcomes

- SIEM fundamentals.
- KQL security investigation.
- Authentication log analysis.
- Suspicious IP investigation.
- Threat intelligence concepts.
- Detection engineering.
- SOC incident management.
- Security investigation documentation.

## Author

**Pavan Elaprolu**

GitHub: https://github.com/pavanelaprolu

## Project Status

Six-day project documentation and investigation exercises completed.

Repository validation and practical execution evidence are maintained separately.

## References

- Microsoft Sentinel:
  https://learn.microsoft.com/en-us/azure/sentinel/

- Kusto Query Language:
  https://learn.microsoft.com/en-us/kusto/query/

- MITRE ATT&CK:
  https://attack.mitre.org/
