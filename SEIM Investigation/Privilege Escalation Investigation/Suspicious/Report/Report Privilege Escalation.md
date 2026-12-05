# SOC Investigation Report

## Investigation Scope

- The investigation examined Windows Security logs for privilege escalation-related activity.
- The investigation covered events recorded on November 16, 2026.
- The investigation focused on Event IDs 4672, 4688, 4720, and 4732.

## Scenario

- The Windows host generated special logon, process creation, user account creation, and security-enabled local group membership change events.
- The objective was to determine whether the observed activity was expected or associated with privilege escalation.
- The activity was investigated following a simulated UAC exploitation attempt in the lab.

## Investigation Methodology

- The investigation was conducted using Splunk searches for Event IDs 4672, 4688, 4720, and 4732 to identify potentially suspicious activity.
- The analysis included reviewing Creator_Process_Name, New_Process_Name, Process_Command_Line, Account_Name, and Account_Domain fields.
- The investigation correlated the Security Identifier (SID) from Event ID 4720 with the Member SID from Event ID 4732 to verify the identity of the added account.

## Evidence

- The logs recorded the following events:

**Event ID 4672:**
- A special logon event occurred at 9:45:59.406 PM.
- Account Name: SYSTEM
- Account Domain: NT AUTHORITY

**Event ID 4688:**
- A process creation event occurred at 10:03:16.711 PM, involving notepad.exe and cmd.exe.
- A process creation event occurred at 10:03:18.491 PM, involving cmd.exe and conhost.exe.
- A process creation event occurred at 10:08:25.191 PM, involving lsass.exe and cmd.exe.
- A process creation event occurred at 10:08:25.260 PM, involving cmd.exe and conhost.exe.
- A process creation event occurred at 10:12:04.025 PM, involving cmd.exe and net.exe.
- The recorded command line was: `net localgroup administrators`

**Event ID 4720:**
- A user account creation event occurred at 10:23:33.861 PM.
- Account Name: backdoor_admin
- Account Domain: WINDOWS10PASSSO
- Security Identifier (SID): S-1-5-21-3241751756-1599535966-1680581044-1002

**Event ID 4732:**
- A member was added to a security-enabled local group at 10:28:29.979 PM.
- Member SID: S-1-5-21-3241751756-1599535966-1680581044-1002
- Group Name: Administrators
- Group Domain: Builtin
- Subject Account Name: WINDOWS10PASSSO$
- Subject Account Domain: WORKGROUP

- The Member SID in Event ID 4732 matches the SID of backdoor_admin recorded in Event ID 4720.

## Analysis

- The observed activity suggests potentially suspicious privilege-related behavior.
- A new user account named backdoor_admin was created and subsequently added to the local Administrators group.
- The matching SIDs confirm that the account created in Event ID 4720 is the same account added in Event ID 4732.
- The process creation events also showed unusual process relationships that require further investigation.
- However, the available evidence does not confirm the exact mechanism used to obtain elevated privileges.

## Verdict

- The investigation identified the creation of a new user account and its addition to the local Administrators group.
- The activity was classified as Suspicious.
- The observed activity is consistent with the simulated privilege escalation scenario within the lab.
- The exact UAC exploitation mechanism was not established by the reviewed events.

## Recommended Actions

- Review Event ID 5156 and Wireshark traffic to determine whether a C2 connection was established.
- Review Event ID 4624 to determine whether the newly created account successfully logged in.
- Investigate the unusual process creation events, especially the lsass.exe to cmd.exe relationship.
- Identify and verify the host and account responsible for the group membership change to determine whether the activity was authorized.