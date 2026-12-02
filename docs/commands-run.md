# Complete command log — everything run to build the environment

Chronological record of every command used, end to end, so the whole build is reproducible.
Portal-only steps are noted as **[Portal]**. Replace `<...>` placeholders with your own values.

> Real subscription/tenant IDs are intentionally redacted here — keep them in your private notes, not a public repo.

---

## Phase 0 — Azure foundation  **[Portal]**
- Azure account (free tier). Tenant `<TENANT_NAME>`, subscription `<SUBSCRIPTION>`.
- Resource group: `mslabs` — region **East US**.
- Create **Log Analytics workspace** (e.g. `law-sentinel`).
- Enable **Microsoft Sentinel** on that workspace.
- Set a **daily ingestion cap** on the workspace (Usage and estimated costs → Daily cap) so the environment can't overspend.

## Phase 1 — Azure Arc onboarding (run ON each server: DC01, then Member1)

> **Two agents, don't confuse them:**
> 1. **Connected Machine agent** (`azcmagent`) — installed here; it's what Arc uses to register the server into Azure.
> 2. **Azure Monitor Agent (AMA)** — installed *automatically* by the Data Collection Rule in Phase 2; it's what actually collects and ships the logs.
> Windows uses the `.msi` below; **Linux later uses the same two-agent model** (Connected Machine agent for Linux + AMA for Linux) — see [roadmap.md](roadmap.md).

Install the Connected Machine agent:
```powershell
# download the agent
Invoke-WebRequest -Uri https://aka.ms/AzureConnectedMachineAgent -OutFile AzureConnectedMachineAgent.msi
# install it
msiexec /i AzureConnectedMachineAgent.msi /qn
```

Connect the server into Azure:
```powershell
azcmagent connect `
  --resource-group "mslabs" `
  --subscription-id "<SUBSCRIPTION_ID>" `
  --tenant-id "<TENANT_ID>" `
  --location "eastus" `
  --use-device-code
```
> `--use-device-code` prints a code you enter in a browser on the host — avoids the broken in-VM browser popup.

Verify:
```powershell
azcmagent show          # expect: Agent Status: Connected
```
Repeat for **Member1**. Both should show **Connected** in Azure Arc → Machines.

## Phase 2 — Data Collection Rule (Windows Security Events → AMA)  **[Portal]**
1. Microsoft Sentinel / Azure Monitor → **Data Collection Rules** → **Create** → `dcr-win-sec`.
2. **Resources:** add the Arc-connected machines (DC01, Member1).
3. **Collect and deliver:** add data source **Windows Event Logs → Security**
   (basic path lands in the `Event` table; the dedicated **Windows Security Events** connector uses the richer `SecurityEvent` table).
   - Event set: start **Common**; switch to **All** temporarily when you need 4688, then back to **Common** to control ingestion.
4. **Destination:** the Log Analytics workspace. This auto-installs the **Azure Monitor Agent (AMA)** on the machines.
5. Verify AMA extension = **Succeeded** (Arc → machine → Extensions).

## Phase 3 — Enable command-line auditing (DC01, elevated) — richer 4688
```cmd
auditpol /set /subcategory:"Process Creation" /success:enable
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit" /v ProcessCreationIncludeCmdLine_Enabled /t REG_DWORD /d 1 /f
```

## Phase 4 — Verify the pipeline (Sentinel → Logs, KQL)
```kql
Heartbeat | summarize max(TimeGenerated) by Computer   // agents alive?
SecurityEvent | take 10                                // events flowing? (or: Event | take 10)
```

## Phase 5 — Attack simulation (TEST HOSTS ONLY)
```cmd
:: privilege escalation (DC01)
net user hacker P@ssw0rd123! /add /domain
net group "Domain Admins" hacker /add /domain

:: recon (DC01)
whoami /all & net user /domain & net group "Domain Admins" /domain & nltest /dclist:corp

:: brute force + lockout (Member1 -> DC01)
for /L %i in (1,1,10) do net use \\DC01\C$ /user:CORP\Administrator WrongPass%i

:: log tampering (DC01, do last)
wevtutil cl Security
```
```powershell
# Defender EICAR test (real-time protection ON)
Set-Content "$env:TEMP\eicar.com" 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*'
Get-MpThreatDetection | Select -Last 1 ActionSuccess, ThreatID, Resources
```

## Phase 6 — Detections  **[Portal]**
Import each file from [`../detections`](../detections) as **Sentinel → Analytics → Scheduled query rule**,
map to the ATT&CK technique noted in the file header, run the matching sim step, confirm the Incident.

## Cleanup
```cmd
net user hacker /delete /domain
```
Set the DCR event set back to **Common**. (Optional) re-disable Defender RTP if you want the VM lighter.

---

## Session 2026-09-19 (eve) — finish Phase 1 (Member1 into the pipe)

Context: rebuilt networking earlier put DC01+Member1 on the same NAT-Network (10.0.2.x). Member1 was
never actually associated to the DCR, so only DC01 was shipping. Closed that here.

Verify Member1's Arc state (it SELF-HEALED once network + clock were fixed — the earlier CA 530035
device-code error was just a broken-window symptom; no service-principal workaround needed):
```powershell
azcmagent show      # Agent Status: Connected, heartbeat current, no error, all services running
```

**[Portal]** Add Member1 to the DCR (this is what installs AMA on it):
- Azure portal → **Data collection rules** → `dcr-win-sec` → **Resources** → **+ Add** →
  check **Member1** (RG `mslabs`, type *Machine - Azure Arc*) → **Apply**.
- Member1 was NOT previously in the list (only DC01 was) — that was the whole bug.
- AMA auto-installs; wait ~5–10 min.

Verify both boxes shipping — **KQL now runs in the unified Defender portal → Advanced hunting**
(workspace picker = `mslabs`), NOT the classic Sentinel Logs blade:
```kql
Heartbeat
| where TimeGenerated > ago(15m)
| summarize LastSeen = max(TimeGenerated) by Computer
| order by Computer
```
Result: both `DC01.corp.forestova.local` + `Member1.corp.forestova.local` → **Phase 1 closed.**

> Note: Heartbeat timestamps were reading a future date (VM clock drift) — fix on the boxes with
> `w32tm /resync /force` and, durably, VBox Guest Additions time-sync. Skew breaks Kerberos + certs.

---

## Planned phases (not yet built — see [roadmap.md](roadmap.md))
- **Linux onboarding:** Arc + AMA (Linux) → `Syslog` (auth/authpriv) + auditd, on the local Ubuntu VMs.
- **CEF:** CEF/syslog forwarder (Linux VM + AMA CEF data source) → `CommonSecurityLog` for third-party appliances.
- Commands for these get filled in here as each phase is built.
