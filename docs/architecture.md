# Architecture

## Components
| Layer | What | Role |
|---|---|---|
| Log sources | DC01 (domain controller), Member1 (member server) — VirtualBox VMs | generate Windows Security events |
| Onboarding | Azure Arc (Connected Machine agent) | brings on-prem servers *into* Azure |
| Collection | Data Collection Rule → Azure Monitor Agent (AMA) | forwards the Windows **Security** log |
| Store | Log Analytics workspace | central log store (KQL-queryable) |
| SIEM | Microsoft Sentinel (on the workspace) | analytics rules, incidents, hunting, SOAR |

## Data flow
1. Windows writes Security events (logon, group change, process creation, log clear) locally.
2. AMA (provisioned by the DCR) reads the Security log and ships events to the workspace.
3. Sentinel **Scheduled analytics rules** (KQL) run on that data and create **alerts**.
4. Alerts group into **Incidents** → triage in the investigation graph (user ↔ host ↔ IP ↔ alert).

## Design notes
The telemetry primitives — logon/logoff, privilege change, process start, log tampering — are stable
and identical across enterprise environments; at scale the differences are correlation, the
identity/cloud surface, and SOAR automation. The environment implements the same collect → detect →
investigate loop in a compact footprint.

## Tables used
- `SecurityEvent` — Windows Security log (via the dedicated Windows Security Events connector).
- `Event` — generic Windows event table (if using the basic "Windows Event Logs" DCR path).
- `Heartbeat` — agent liveness (`Heartbeat | summarize max(TimeGenerated) by Computer`).
- *(planned)* `Syslog`, auditd, `CommonSecurityLog` (CEF) — see [roadmap](roadmap.md).
