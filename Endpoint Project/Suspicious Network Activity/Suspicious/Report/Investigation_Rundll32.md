# Investigation Scope
- The investigation examined Event Viewer to identify suspicious network activity.
- The investigation covered events recorded on December 20, 2026.
- The investigation focused on identifying and verifying network activity and traffic.

---

# Scenario
- The logs recorded an outbound TCP connection to 192.168.1.4, with Event IDs 22 and 1 related to the connection through ProcessGuid correlation.
- The objective was to determine whether the outbound connection was authorized or suspicious.
- The activity was identified while reviewing traffic in Wireshark and network connection events.

---

# Investigation Methodology
- The investigation was conducted using:

  * Wireshark TCP Connections.
  * Event Viewer > Applications and Services Logs > Microsoft > Windows > Sysmon > Operational > Event IDs 3, 22, and 1.

---

# Evidence

**Event ID 3**
- ProcessGuid: `{9081fc58-042a-6b28-f237-000000005400}`
- Image: `C:\Windows\system32\rundll32.exe`
- Initiated: `true`
- SourceIp: `192.168.1.16`
- SourcePort: `54730`
- DestinationIp: `192.168.1.4`
- DestinationPort: `8080`

**Event ID 22**
- ProcessGuid: `{9081fc58-042a-6b28-f237-000000005400}`
- QueryName: `192.168.1.4`
- QueryResults: `192.168.1.4;`
- Image: `C:\Windows\system32\rundll32.exe`

**Event ID 1**
- ProcessGuid: `{9081fc58-042a-6b28-f237-000000005400}`
- Image: `C:\Windows\System32\rundll32.exe`
- CommandLine: `rundll32.exe`
- ParentProcessGuid: `{9081fc58-042a-6b28-f137-000000005400}`
- ParentImage: `C:\Windows\System32\rundll32.exe`
- ParentCommandLine: `rundll32.exe "C:\Users\abdo\Downloads\svc_update.dll",0`
- Hashes:
  - MD5: `5A43032AEBD51583832EF3E96F5C81DA`
  - SHA256: `076592CA1957F8F357CC201F0015072C612F5770AD7DE85F87F254253C754DD7`
  - IMPHASH: `F207A867D6098266EE63A3CA677EB0FF`

**Event ID 1**
- ProcessGuid: `{9081fc58-042a-6b28-f137-000000005400}`
- Image: `C:\Windows\System32\rundll32.exe`
- CommandLine: `rundll32.exe "C:\Users\abdo\Downloads\svc_update.dll",0`
- ParentImage: `C:\Windows\System32\cmd.exe`
- ParentProcessGuid: `{9081fc58-040f-6b28-aa37-000000005400}`
- ParentCommandLine: `"C:\Windows\system32\cmd.exe"`
- Hashes:
  - MD5: `5A43032AEBD51583832EF3E96F5C81DA`
  - SHA256: `076592CA1957F8F357CC201F0015072C612F5770AD7DE85F87F254253C754DD7`
  - IMPHASH: `F207A867D6098266EE63A3CA677EB0FF`

**Event ID 1**
- ProcessGuid: `{9081fc58-040f-6b28-aa37-000000005400}`
- Image: `C:\Windows\System32\cmd.exe`
- CommandLine: `"C:\Windows\system32\cmd.exe"`
- IntegrityLevel: `High`
- ParentProcessGuid: `{9081fc58-bec5-6b23-9301-000000005400}`
- ParentImage: `C:\Windows\explorer.exe`

---

# Analysis
- The observed activity indicates an outbound TCP connection to 192.168.1.4 on port 8080 involving the rundll32.exe process associated with svc_update.dll. The connection was correlated with Event IDs 3 and 22, while Event ID 1 established the process relationship through matching ProcessGuid values. The associated ParentImage identifies rundll32.exe as the parent process, while the recorded ParentImage of the first rundll32.exe process is cmd.exe, whose recorded ParentImage is explorer.exe.

-  Wireshark recorded multiple packets TCP involving 192.168.1.4:8080
- The file was found without a valid digital signature.
- The SHA256 hash was checked on VirusTotal, where 52 out of 69 security vendors flagged the file as malicious.
- Multiple detection engines identified the file as a Trojan, Meterpreter, or Metasploit-related threat.
- The file metadata and Alternate Data Streams (ADS) were also examined.

---

# Verdict
- The investigation identified a suspicious outbound TCP connection involving the rundll32.exe process associated with svc_update.dll.
- The file was classified as malicious based on its digital signature status and VirusTotal detection results, where 52 out of 69 security vendors flagged it as malicious.
- The associated network activity was classified as suspicious based on its correlation with the process execution chain involving the malicious file.

---

# Response & Containment
- The response action performed was moving svc_update.dll to `C:\SOC_Quarantine`, a restricted quarantine directory with access limited to SYSTEM and Administrators.
- The response action was performed by the SOC analyst using PowerShell with Administrator privileges.

---

# Validation & Closure
- The response was validated by checking the file's original path and quarantine location.
- The validation confirmed that the file was no longer present in its original location and was moved to the quarantine directory.

---

# Recommended Actions
- Identify and verify the host associated with the activity and determine who generated it.
- Monitor Event IDs 1, 3, and 22 for future detection of unexpected process execution and network connections related to this activity.

