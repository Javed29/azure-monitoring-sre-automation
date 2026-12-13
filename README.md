# Azure Monitoring & SRE Automation

[![Azure Monitor](https://img.shields.io/badge/Azure_Monitor-Log_Analytics-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![KQL](https://img.shields.io/badge/KQL-SLA%2FSLO_Monitoring-00D2FF?style=for-the-badge)](https://learn.microsoft.com/azure/data-explorer/kusto/query/)

End-to-end **Azure Monitor**, **Log Analytics Workspace**, **Application Insights**, **Alerts & Action Groups**, **KQL queries**, VM availability/performance monitoring, **Service & Resource Health**, and **SLA/SLO** reporting.

## Monitoring & Alerting Flow

```mermaid
flowchart LR
    RES["Azure VMs & Apps (App Insights)"] --> LAW["Log Analytics Workspace"]
    LAW -->|KQL Queries| ALT["Azure Monitor Alerts & Action Groups"]
    ALT --> SLA["SLA / SLO Availability Reporting"]
```
