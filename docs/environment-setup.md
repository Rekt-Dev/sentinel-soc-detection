# Environment setup

## Prerequisites
- Azure account (free tier is enough) with a Log Analytics workspace.
- Two Windows Server VMs in VirtualBox: **DC01** (promoted to a domain controller) and **Member1**.
- Outbound internet from the VMs.

## 1. Workspace + Sentinel
1. Create a **Log Analytics workspace** (e.g. RG `mslabs`, region East US).
2. Enable **Microsoft Sentinel** on that workspace.
3. Set a **daily ingestion cap** so the environment can't overspend.

## 2. Azure Arc onboarding (per server)
Installs the Connected Machine agent and registers the on-prem server into Azure.
```powershell
# install the agent
# (download from https://aka.ms/AzureConnectedMachineAgent)
azcmagent connect `
  --resource-group mslabs `
  --subscription-id <SUB_ID> `
  --tenant-id <TENANT_ID> `
  --location eastus `
  --use-device-code
azcmagent show   # expect: Agent Status: Connected
```
> `--use-device-code` avoids the broken in-VM browser popup: it prints a code you enter on the host browser.

Repeat for DC01 and Member1.

## 3. Data Collection Rule (Windows Security Events via AMA)
1. Sentinel/Monitor → **Data Collection Rules** → create `dcr-win-sec`.
2. Add the Arc-connected machines as resources.
3. Data source = **Windows Security Events** (event set: start with **Common**; bump to **All**
   temporarily when you need 4688, then back to Common to control ingestion).
4. Destination = your workspace. This auto-installs **AMA** on the machines.

## 4. Verify the pipeline
```kql
Heartbeat | summarize max(TimeGenerated) by Computer   // agents alive?
SecurityEvent | take 10                                // events flowing?
```
Confirm the AMA extension shows **Succeeded** (Arc → machine → Extensions).

## 5. Run detections
Import each file in [`../detections`](../detections) as a **Scheduled query rule** in
Sentinel → Analytics, then trigger the matching step in
[`../attack-sim/attack-simulation.md`](../attack-sim/attack-simulation.md) and watch the incident appear.
