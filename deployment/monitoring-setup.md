# Monitoring and Detection Setup

## Azure Monitor Agent (AMA) and Data Collection Rule (DCR)
The Windows Security Events via AMA data connector was configured through Microsoft Sentinel.

During the setup, the Windows VM (`VMSOCWindows`) was selected as the target machine and a Data Collection Rule named `DCR-Windows-Security` was created.

This configuration deployed the Azure Monitor Agent (AMA) extension to the VM and associated the DCR with it.

The Azure Monitor Agent collects the selected Windows Security events, while the DCR defines which events are collected and where the telemetry is sent.

### Steps taken to configure the AMA and DCR
1. Open Microsoft Sentinel
2. Go to **Content Hub**
3. Search and Install `Windows Security Events by AMA`
4. Select it and click on `Open connector page`
5. Create `Data collection Rule`
6. Select the VM for our project
7. Selected Common event collection level
8. Complete

Following these steps, Azure will handle the deployment automatically. A DCR will be created and associated with the selected VM. An AMA will automatically be created with the selected VM

### Extension Overview
![Azure Resource Group](../Screenshots/DataCollectionRule.png)
![Azure Resource Group](../Screenshots/AzureMonitorWindowsAgent.png)

## Telemetry Collection 
After configuring the Windows Security Events via AMA connector and the associated Data Collection Rule, Windows Security events from the VM were forwarded to the Log Analytics workspace.

The SecurityEvent table was queried using Kusto Query Language (KQL) to verify the collected events and inspect the available Windows security activity.

This provided an overview of the different types of Windows events collected by the workspace

![Azure Resource Group](../Screenshots/TelemetryOverview.png)

To verify that the monitoring setup was working, I performed a controlled failed login attempt I performed a controlled failed login attempt on the Windows virtual machine. The resulting Windows Security event (Event ID 4625) was collected and made available in the Log Analytics workspace.

A KQL query within the Microsoft Sentinel Logs was run to investigate the event and including relevant information about the event.

![Azure Resource Group](../Screenshots/FailedLogonInvestigation.png)

## Analytics Rule
Microsoft Sentinel analytics rules allow security events to be monitored for specific patterns of activity. In this lab, I created a scheduled analytics rule named `MultipleFailedWindowsLogons` to identify repeated failed Windows logon attempts.

The rule uses Event ID 4625 from the SecurityEvent table to identify failed authentication attempts.

![Azure Resource Group](../Screenshots/IncidentInvestigationDetails.png)

### Configuration
The analytics rule was configured with Medium severity and scheduled to run every 5 minutes, checking the previous 5 minutes of security events. It uses the `Credential Access - T1110 Brute force` tactic within the MITRE ATT&CK setting.

The rule was configured to generate an alert when the query returned at least one result.

### Detection Threshold 
A detection threshold was configured to identify repeated failed logon attempts. The rule looks for 5 or more failed logon attempts associated with the same account within a 5-minute period.

This helps identify repeated authentication failures that may indicate suspicious login activity.

![Azure Resource Group](../Screenshots/DetectionThreshold.png)

### Steps taken to create the analytics rule
1. Open Microsoft Sentinel.
2. Select your Sentinel workspace.
3. In the left navigation, select Analytics.
4. Select + Create.
5. Select Scheduled query rule.
6. For MITRE ATT&CK, the relevant mapping is:<br>
- Tactic: Credential Access<br>
- Technique: T1110 – Brute Force<br>
7. Paste the detection threshold query
8. Run query every - 5 mins<br> 
Lookup data from the last - 5 mins<br>
9. Under *Alert threshold*
  - Generate alert when number of query results - Is greater than
  - Number of events - 0
10. Enable *Create incidents from alerts triggered by this analytics rule*.
11. Review and Create

## KQL Queries
KQL queries used in this project were developed with the assistance of learning resources and AI guidance. I do not claim to know to write KQL queries with high proficiency, nor do i claim to have come up with these queries all on my own. This is simply a learning step. I used these queries to explore Windows security events, investigate failed logon attempts and configure detection logic in Microsoft Sentinel. This project helped me gain practical exposure to KQL and understand how it can be used for security monitoring and investigation.

### Telemetry Collection
**Purpose:** Overview of all Windows events collected within the workspace
```Kusto
SecurityEvent
| where TimeGenerated > ago(30d)
| summarize EventCount = count() by EventID
| order by EventID desc
```

### Failed Windows Logon Attempts
**Purpose:** Identify failed logon attempts (Event ID 4625) and retrieve relevant details such as the account, computer, timestamp and source IP address. Sorted in descending order according to the time generated to show the latest entry first.

```Kusto
SecurityEvent
| where EventID == 4625
| where TimeGenerated > ago(1h)
| project TimeGenerated, Account, Computer, IpAddress
| order by TimeGenerated desc
```
### Failed Logon Detection Query
**Purpose:** Count failed logon attempts by account within five-minute intervals to identify repeated authentication failures.

```Kusto
SecurityEvent
| where EventID == 4625
| summarize FailedAttempts = count() by Account, bin(TimeGenerated, 5m)
| where FailedAttempts >= 5
```





