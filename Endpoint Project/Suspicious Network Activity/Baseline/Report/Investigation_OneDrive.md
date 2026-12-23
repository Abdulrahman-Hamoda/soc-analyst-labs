# Investigation Scope:
- The investigation examined Event Viewer Sysmon logs to identify suspicious network activity.
- The investigation covered events recorded on December 16, 2026.
- The investigation focused on identifying and verifying network behavior and traffic.

--------------------

# Scenario:
- The logs generated showed an outbound connection involving OneDrive.Sync.Service.exe.
- The objective was to determine whether the image and its network activity were authorized or suspicious.
- The activity was identified during a review of Sysmon Event ID 3.

-------------------------------

# Investigation Methodology:
- The investigation used Event Viewer and Sysmon Event IDs 1, 3, and 22 to identify process creation, network connections, and DNS queries.

----------------------

# Evidence:

**Event ID 3:**

ProcessGuid: {9081fc58-8a6c-6b22-ad01-000000005200}  
Image: C:\Users\abdo\AppData\Local\Microsoft\OneDrive\26.213.1101.0009\OneDrive.Sync.Service.exe  
User: WINDOWS10PASSSO\abdo  
Protocol: TCP  
Initiated: true  
SourceIp: 192.168.1.16  
SourceHostname: Windows10passso  
SourcePort: 49905  
DestinationIp: 52.123.243.17  
DestinationPort: 443  
DestinationPortName: https.

--------------------

**Event ID 22:**

ProcessGuid: {9081fc58-8a6c-6b22-ad01-000000005200}  
ProcessId: 10220  
QueryName: ecs.office.com  
QueryStatus: 0  
QueryResults: type: 5 ecs.office.trafficmanager.net; type: 5 mira.config.skype.com; type: 5 atm.teams.mira.tm.svc.cloud.microsoft; ::ffff:52.123.243.17; ::ffff:52.123.243.10; ::ffff:52.123.243.14; ::ffff:52.123.243.2; ::ffff:52.123.243.18; ::ffff:52.123.243.15; ::ffff:52.123.243.19; ::ffff:52.123.243.16.  
Image: C:\Users\abdo\AppData\Local\Microsoft\OneDrive\26.213.1101.0009\OneDrive.Sync.Service.exe  
User: WINDOWS10PASSSO\abdo.

------------------------

**Event ID 1:**

ProcessGuid: {9081fc58-8a6c-6b22-ad01-000000005200}  
Image: C:\Users\abdo\AppData\Local\Microsoft\OneDrive\26.213.1101.0009\OneDrive.Sync.Service.exe  
CommandLine: "C:\Users\abdo\AppData\Local\Microsoft\OneDrive\26.213.1101.0009\OneDrive.Sync.Service.exe" /silentConfig  
Hashes: MD5=9CFEE444AE86D2BC1D93485169AF7104, SHA256=1CE3BE82EA60A469419A660AD91FB9D737447AA6858947DF21F8B5FA190B1BA8, IMPHASH=80E58F2477C35ECC4DFEBFE3FC340DE7  
ParentProcessGuid: {9081fc58-8a51-6b22-5e01-000000005200}  
ParentImage: C:\Users\abdo\AppData\Local\Microsoft\OneDrive\OneDrive.exe.

-------------------

**Event ID 1:**

ProcessGuid: {9081fc58-8a51-6b22-5e01-000000005200}  
Image: C:\Users\abdo\AppData\Local\Microsoft\OneDrive\OneDrive.exe  
CommandLine: "C:\Users\abdo\AppData\Local\Microsoft\OneDrive\OneDrive.exe" /background  
ParentProcessGuid: {9081fc58-8a22-6b22-f500-000000005200}  
ParentImage: C:\Windows\explorer.exe.

------------------------

# Analysis:

- The observed activity suggests that Event ID 3 is correlated with Event IDs 22 and 1 because the three events share the same ProcessGuid. The associated ParentImage identifies OneDrive.exe as the parent process, while the recorded ParentImage of OneDrive.exe is explorer.exe.

- This behavior may indicate normal network activity involving OneDrive.Sync.Service.exe.

---------------------

# Validation & Closure:

- The investigation was validated by searching the file hash on VirusTotal and checking the file's digital signature and alternate data streams using PowerShell.
- The validation confirmed that the file hash was not identified as suspicious on VirusTotal and that the digital signature was valid and issued to Microsoft Corporation.
- The file verification was performed by the SOC analyst using PowerShell and the VirusTotal platform.

-------------------

# Verdict:

- The investigation identified an outbound connection involving OneDrive.Sync.Service.exe, with OneDrive.exe recorded as its parent process.
- The activity was classified as Benign based on the recorded ProcessGuids, file hash results, and process tree.
- The available evidence supports the conclusion that the file hash was not identified as malicious by VirusTotal.