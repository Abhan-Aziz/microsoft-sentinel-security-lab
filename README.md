# microsoft-sentinel-security-lab
Hands-on Microsoft cloud security monitoring and threat detection project  using Microsoft sentinel, Log Analytics and a bit of KQL.

## Overview
This project involved building a small security monitoring environment using Microsoft Azure and Microsoft Sentinel. The objective was to configure Windows security event collection, monitor activity on a Windows virtual machine, investigate security events using Kusto Query Language (KQL), and create an analytics rule to detect repeated failed logon attempts.

The lab provided hands-on experience with cloud-based security monitoring, log collection, event investigation and basic detection engineering.

## Learning Objectives
1. Deploy and configure Azure resources for a security monitoring environment.
2. Set up Windows Security Event collection using Azure Monitor Agent (AMA).
3. Configure a Data Collection Rule (DCR) to collect Windows security events.
4. Forward security telemetry to a Log Analytics workspace.
5. Use KQL to query and investigate Windows security events.
6. Create a Microsoft Sentinel analytics rule to detect repeated failed logon attempts.
7. Investigate the resulting security incident.

## Architecture
The lab uses a Windows Server virtual machine as the monitored endpoint. Windows Security events are collected by Azure Monitor Agent according to the configured Data Collection Rule and forwarded to the Log Analytics workspace.

Microsoft Sentinel is connected to the workspace and uses the collected security data for monitoring, detection and incident investigation.

For a more detailed explanation, see [Architecture Documentation](architecture/architecture.md).

## Implementation

### Azure Resource Deployment

The foundational Azure resources were deployed in the UAE North region:<br>
Resource Group: RG-SOC-Lab<br>
Log Analytics Workspace: LAW-SOC-Lab<br>
Microsoft Sentinel: Connected to the Log Analytics workspace<br>
Virtual Machine: VMSOCWindows<br>
The monitored virtual machine was deployed without a public IP address.<br>

See [Azure resources documentation](deployment/azure-resources.md).

### Monitoring and Telemetry Collection

The Windows Security Events via AMA solution was installed through Microsoft Sentinel Content Hub.

The associated data connector was configured to collect security events from the Windows virtual machine. A Data Collection Rule named DCR-Windows-Security was created using the Common event collection level.

Windows Security events were subsequently made available in the Log Analytics workspace through the Azure Monitor Agent.

See [Monitoring and Detection setup](deployment/monitoring-setup.md).

### Security Event Investigation

KQL queries were used to inspect Windows Security events, including:

Failed Windows logon attempts (Event ID 4625).

A controlled failed logon test was performed on the virtual machine to verify that the resulting security event was collected and could be investigated.

### Analytics Rule and Detection

A scheduled analytics rule named MultipleFailedWindowsLogons was created in Microsoft Sentinel.

The rule was configured to identify five or more failed Windows logon attempts associated with the same account within a five-minute interval.

Event ID: 4625
Severity: Medium
Detection threshold: 5 or more failed attempts
Time window: 5 minutes
Rule frequency: Every 5 minutes
When the detection condition was met, Microsoft Sentinel generated an incident for investigation.

### Screenshots and Evidence

Screenshots documenting the Azure deployment, telemetry collection, KQL investigations, detection configuration and Sentinel incident are available in the Screenshots directory.

## Learning Outcomes

Through this project, I gained practical exposure to:

1. Deploying and configuring cloud-based security monitoring resources.
2.Understanding the relationship between Azure Monitor Agent, Data Collection Rules and Log Analytics.
3. Collecting and querying Windows Security events.
4. Using KQL to investigate authentication and process-related activity.
5. Configuring scheduled analytics rules in Microsoft Sentinel.
6. Understanding how security alerts and incidents are generated and investigated.

KQL queries were developed with assistance from learning resources and AI guidance. I used and adapted them throughout the project to understand their functionality and application in security monitoring.

## Project Scope and Limitations

This was an educational home lab using a single Windows Server virtual machine and a controlled testing environment.

The failed logon activity was deliberately generated on my own virtual machine to test the monitoring and detection workflow. No external systems were targeted, and the project was not intended to simulate a full-scale enterprise SOC environment.

## Conclusion

This project provided hands-on experience with Microsoft Azure and Microsoft Sentinel, demonstrating the process of collecting Windows security telemetry, investigating events using KQL and configuring a detection rule to identify repeated failed logon attempts.

It also helped develop a practical understanding of how cloud-based security monitoring and incident detection work together.
