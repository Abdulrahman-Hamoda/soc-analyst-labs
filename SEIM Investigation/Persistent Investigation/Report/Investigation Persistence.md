# Persistence Investigation Report

## Investigation Scope
- The investigation examined Registry Run Keys.
- The investigation focused on identifying persistence-related activity.

## Evidence
- Registry Path: `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`
- Registry Value: `NBqlw5hQ`
- Registry Type: `REG_EXPAND_SZ`
- Registry Data: A command involving CMD and hidden PowerShell execution.

## Analysis
- The observed Registry entry contains a command that launches PowerShell with a hidden window.
- The command includes `Invoke-Expression` and Unicode string decoding.
- This pattern is consistent with potentially suspicious persistence-related activity.

## Verdict
- The available evidence does not establish whether the Registry entry represents unauthorized persistence.

## Recommended Actions
- Verify the origin and legitimacy of the Registry entry.
- Remove the Registry entry if confirmed unauthorized.
- Review related process creation events (Event ID 4688) to investigate subsequent execution.