# Attack simulation — generate real SOC telemetry

Safe, self-inflicted attacks against the **test hosts only** (DC01 + Member1) to validate the
detections. Each maps to a rule in [`../detections`](../detections).

> ⚠️ **TEST ENVIRONMENT ONLY.** Never run any of this against a system you don't own and haven't isolated.

## 0. Enable command-line auditing (DC01, elevated) — richer 4688
```cmd
auditpol /set /subcategory:"Process Creation" /success:enable
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit" /v ProcessCreationIncludeCmdLine_Enabled /t REG_DWORD /d 1 /f
```

## 1. Privilege escalation (DC01) → detects: new-account, privilege-escalation
```cmd
net user hacker P@ssw0rd123! /add /domain
net group "Domain Admins" hacker /add /domain
```

## 2. Recon (DC01) → detects: recon-cmdline
```cmd
whoami /all & net user /domain & net group "Domain Admins" /domain & nltest /dclist:corp
```

## 3. Brute force + lockout (Member1 → DC01) → detects: bruteforce, account-lockout
```cmd
for /L %i in (1,1,10) do net use \\DC01\C$ /user:CORP\Administrator WrongPass%i
```

## 4. Log tampering (DC01, do last) → detects: log-cleared
```cmd
wevtutil cl Security
```

## 5. Defender malware test (EICAR, real-time protection must be ON)
```powershell
Set-Content "$env:TEMP\eicar.com" 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*'
Get-MpThreatDetection | Select -Last 1 ActionSuccess, ThreatID, Resources
```

## Level up (optional)
- **Atomic Red Team** — real MITRE ATT&CK techniques, safely:
  ```powershell
  IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing); Install-AtomicRedTeam -getAtomics
  Invoke-AtomicTest T1136.001   # create account
  Invoke-AtomicTest T1059.001   # powershell exec
  ```
- **Sentinel Training Lab** (Content hub) — pre-baked incidents for console exercises.

## Cleanup
```cmd
net user hacker /delete /domain
```
Set the Data Collection Rule event set back to **Common** to control ingestion.

## Incident lifecycle
detect (rule fires) → **Incident** created → triage (severity/owner) → **Investigate** (graph:
user ↔ host ↔ alert) → contain → post-mortem → feed the lesson back into the rule.
