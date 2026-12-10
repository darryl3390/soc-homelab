# INV-001: Wazuh Rule 92058, Application Compatibility Database Launched

| Field | Value |
|---|---|
| **Date** | Phase 2, Session 11 (see build log Entry 011) |
| **Alert** | Wazuh rule 92058, level 12: "Application Compatibility Database launched" |
| **Host** | WIN11 (domain workstation, AD_LAB) |
| **Telemetry** | Sysmon Event ID 1 (process creation) → Wazuh agent → Wazuh manager |
| **ATT&CK** | T1546.011, Event Triggered Execution: Application Shimming |
| **Verdict** | **False positive (benign system activity)** |
| **Analyst** | Darryl Briggs |

## 1. Why it fired

`sdbinst.exe` installs shim databases (`.sdb`). Attackers use shims for persistence, so Wazuh scores any launch at level 12.

## 2. Context gathered

| Question | Evidence | Read |
|---|---|---|
| Who launched it? | Parent process `svchost.exe` (Windows service host) | System service, not a user or script |
| What did it load? | `.sdb` under `C:\Windows\` | Protected system path, not user-writable |
| Any scripting parent? | No `powershell.exe`, `cmd.exe`, `wscript.exe` or Office parent | No sign of an interactive or delivered payload |
| Any user-writable path? | None (`AppData`, `Temp`, `Downloads` absent) | Consistent with OS maintenance |

## 3. Verdict

Benign. The activity is consistent with Windows Update or compatibility maintenance. A high severity score is a reason to investigate, not a verdict on its own.

## 4. Action

- No escalation.
- Watch for recurrence. If it fires on a fixed schedule from the same parent and path, write a scoped Wazuh exception for that parent + path combination only. Never suppress the rule globally.

## 5. What would have changed the verdict

- A parent of `powershell.exe`, `cmd.exe`, `mshta.exe` or an Office application
- An `.sdb` written to a user-writable directory
- A new registry key under `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\InstalledSDB` that doesn't line up with a patch window

In any of those cases: escalate, isolate the host, and collect the `.sdb` and the process tree.
