
# Microsoft Sentinel - SOC Architecture

## 1. Architecture Overview

Microsoft Sentinel is a cloud-native SIEM and SOAR solution that helps security teams collect, analyze, detect, investigate, and respond to security threats.

This project demonstrates a conceptual SOC monitoring and investigation architecture.

## 2. Architecture Components

### Data Sources

Security information can originate from:

- Microsoft Entra ID
- Windows security logs
- Microsoft Defender
- Azure resources
- Third-party security solutions

### Data Collection

Data connectors collect security information from supported sources.

### Log Analytics Workspace

Collected log information is stored and queried through the workspace.

### Detection and Analysis

Kusto Query Language (KQL) is used to investigate:

- Failed authentication attempts
- Suspicious IP activity
- Multiple-account targeting
- Unusual authentication patterns

### Analytics Rules

Scheduled analytics rules evaluate security data and generate alerts when configured detection conditions are met.

### Incident Management

Related alerts can be grouped into incidents for SOC investigation and tracking.

### Response

SOC analysts investigate alerts, assess severity, document findings, and follow approved response procedures.

Automation rules and Logic Apps playbooks can support incident workflows.

## 3. SOC Investigation Architecture

```text
Security Data Sources
         |
         v
   Data Connectors
         |
         v
 Log Analytics Workspace
         |
         v
    KQL Investigation
         |
         v
   Analytics Rules
         |
         v
    Security Alerts
         |
         v
  Incident Management
         |
         v
   SOC Investigation
         |
         v
  Incident Response
         |
         v
 Documentation and Review
```

## 4. Project Investigation Modules

| Module | Purpose |
|---|---|
| KQL Query Development | Security log analysis |
| Failed Login Analysis | Authentication failure monitoring |
| Suspicious IP Investigation | IP activity investigation |
| Threat Intelligence | Indicator correlation |
| Analytics Rules | Detection logic development |
| Incident Response | SOC investigation workflow |

## 5. Security Considerations

- Apply least-privilege access.
- Protect credentials and sensitive logs.
- Validate detection results before escalation.
- Avoid treating every unfamiliar IP as malicious.
- Maintain investigation evidence.
- Follow authorized incident response procedures.

## 6. Conclusion

This architecture demonstrates the major components and investigation workflow of a Microsoft Sentinel-based SOC environment.

It provides a conceptual foundation for cloud SIEM monitoring and security investigation.
