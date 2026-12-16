# Investigation Scope:
- The investigation examined Sysmon logs to identify unexpected registry value modifications potentially related to persistence.
- The investigation covered events recorded on December 13, 2026.
- The investigation focused on reviewing registry modifications, network activity, and process creation events.

----------------

# Scenario:
- The logs generated showed a Registry Run Key modification pointing to update.exe, followed by process execution and outbound network activity involving the same executable.
- The activity was identified during a review of Event Viewer Sysmon logs.
- The objective was to determine whether the registry modification and outbound connection were authorized or suspicious.

--------------------

# Investigation Methodology:
- The investigation used Event Viewer and Sysmon Event IDs 1, 13, and 3 to identify registry modifications, process creation, and network activity.

------------------

# Evidence:

The important fields identified in the events were:

**Event ID 1:**

UtcTime: 2026-12-13 13:28:26.751  
ProcessGuid: {9081fc58-9d7a-6b1e-1309-000000005000}  
Image: C:\Windows\System32\reg.exe  
CommandLine: reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v "SecurityHealthCheck" /t REG_SZ /d "C:\Users\Public\update.exe" /f  
ParentImage: C:\Windows\System32\cmd.exe  
ParentProcessGuid: {9081fc58-9d68-6b1e-e608-000000005000}.

**Event ID 13:**

ProcessGuid: {9081fc58-9d7a-6b1e-1309-000000005000}  
EventType: SetValue  
UtcTime: 2026-12-13 13:28:26.786  
Image: C:\Windows\system32\reg.exe  
TargetObject: HKU\S-1-5-21-3241751756-1599535966-1680581044-1000\SOFTWARE\Microsoft\Windows\CurrentVersion\Run\SecurityHealthCheck  
Details: C:\Users\Public\update.exe.

**Event ID 1:**

UtcTime: 2026-12-13 13:35:41.290  
ProcessGuid: {9081fc58-9f2d-6b1e-550d-000000005000}  
ProcessId: 2296  
Image: C:\Users\Public\update.exe  
CommandLine: "C:\Users\Public\update.exe"  
ParentImage: C:\Windows\explorer.exe  
ParentProcessGuid: {9081fc58-9f18-6b1e-170d-000000005000}.

**Event ID 3:**

UtcTime: 2026-12-13 13:35:40.352  
ProcessGuid: {9081fc58-9f2d-6b1e-550d-000000005000}  
ProcessId: 2296  
Image: C:\Users\Public\update.exe  
Initiated: true  
SourceIp: 192.168.1.15  
SourceHostname: Windows10passso  
SourcePort: 50952  
DestinationIp: 192.168.1.4  
DestinationPort: 8080.

-------------------------

# Analysis:

- The observed activity suggests a Registry Run Key modification followed by process execution and network activity.

Analyzing the recorded events in the investigation:

Event 1 (Event ID 1): cmd.exe launched reg.exe to add a value to the Windows Run registry key, pointing to update.exe.

Event 2 (Event ID 13): The image reg.exe set a registry value named SecurityHealthCheck, pointing to update.exe.

Event 3 (Event ID 1): explorer.exe was recorded as the parent process of update.exe.

Event 4 (Event ID 3): The file update.exe initiated an outbound TCP connection to 192.168.1.4 on port 8080.

- This behavior may indicate a Registry Run Key persistence mechanism and suspicious outbound network communication.
- However, the available evidence does not establish whether the activity was authorized or whether the network connection represented command-and-control communication.

----------------------

# Verdict:

- The investigation identified a Registry Run Key modification pointing to update.exe, followed by process execution and outbound network activity involving the same executable.
- The activity was classified as Suspicious based on the recorded events.
- The available evidence supports the presence of a Registry Run Key persistence mechanism, but does not establish malicious intent or command-and-control activity.

-----------------------

# Response / Containment:

- The response action performed was removing the SecurityHealthCheck registry value using PowerShell and quarantining the associated update.exe file using Microsoft Defender.
- The registry modification was performed by the SOC analyst, while the file quarantine was handled automatically by Microsoft Defender.

------------

# Validation & Closure:

- The validation was performed by checking the registry path and reviewing Microsoft Defender Protection History.
- The validation confirmed that the registry value was no longer present in its original location and that update.exe was successfully quarantined by Microsoft Defender.

---------------------

# Recommended Actions:

- Further investigation should focus on correlating the available ProcessGuids and ParentProcessGuids to identify the process that launched reg.exe and cmd.exe.
- Review the destination 192.168.1.4:8080 to determine whether the network communication was authorized.