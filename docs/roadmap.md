# Roadmap

Living document — expanded as each phase lands. Current environment = Windows (DC01 + Member1) → Sentinel.

## Phase 2 — Linux onboarding (local Ubuntu servers)
Bring self-hosted Ubuntu VMs in as Linux log sources.
- [ ] Arc-onboard each Ubuntu box (Connected Machine agent for Linux):
  ```bash
  # install the Linux Connected Machine agent
  wget https://aka.ms/azcmagent -O install_linux_azcmagent.sh
  bash install_linux_azcmagent.sh
  # register into Azure
  sudo azcmagent connect \
    --resource-group "mslabs" \
    --subscription-id "<SUBSCRIPTION_ID>" \
    --tenant-id "<TENANT_ID>" \
    --location "eastus" \
    --use-device-code
  azcmagent show   # expect: Connected
  ```
- [ ] DCR for **Syslog** (facilities: auth, authpriv) + **auditd** — auto-installs **AMA for Linux**.
- [ ] Verify `Syslog | take 10` and `Heartbeat` show the Linux hosts.
- [ ] Linux detections mirroring the Windows set:
  - failed SSH (`Syslog` "Failed password") — T1110
  - sudo/su abuse — privilege use
  - new user (`useradd`) — T1136
  - auditd `execve` recon
- _Notes / hosts / exact steps: TBD (fill in during the build)._

## Phase 3 — CEF ingestion (third-party appliances)
Ingest non-agent gear (firewall, etc.) via **Common Event Format**.
- [ ] Stand up a **CEF/syslog forwarder** (Linux VM running the AMA with the CEF data source).
- [ ] Point an appliance (or a CEF generator) at the forwarder over syslog.
- [ ] Confirm events land in **`CommonSecurityLog`**.
- [ ] Detections on firewall/appliance events.
- _Forwarder host + config: TBD._

## Phase 2.5 — Exchange as a monitored log source
Turn the environment Exchange server into an audited, monitored, hardened SOC source.
- [ ] Enable mailbox audit + admin audit + message tracking (EMS).
- [ ] Collect IIS (OWA/ECP/Autodiscover) → `W3CIISLog`, plus message tracking + mailbox audit → Sentinel.
- [ ] Detections: OWA/ECP brute force, ProxyShell/ProxyLogon (T1190), malicious inbox forwarding rule (T1114), SendAs/delegate abuse, mass-mail relay, after-hours admin change.
- [ ] Harden: patch cadence, disable legacy auth, restrict ECP, TLS, lock mailbox export.

## Phase 2.6 — Intune / UEM + endpoint compliance
Add a UEM/MDM layer (Intune is cloud; endpoints enroll into it) and feed it to Sentinel.
- [ ] Enroll Windows endpoints (Entra join + MDM auto-enroll); optional Android via a Google-Play emulator (work-profile).
- [ ] Policies: compliance (BitLocker, Defender, min OS), configuration baseline, MDM security baseline, Conditional Access.
- [ ] Onboard endpoints to Microsoft Defender for Endpoint via Intune (EDR telemetry).
- [ ] Connect Entra + Intune audit/compliance logs to Sentinel; detections: non-compliant device access, compliance drift, rogue enrollment, MDE alert correlation.
- [ ] (optional) Configuration Manager (MECM) co-management.

## Phase 4 — richer telemetry + response
- [ ] **Sysmon** on Windows hosts → process/network/hash detail.
- [ ] **ASIM** normalized rules (one rule spanning Windows + Linux + cloud).
- [ ] **SOAR playbook** — automated response (disable user / isolate host / open ticket).
- [ ] Entra ID sign-in logs (`SigninLogs`) for cloud identity coverage.

---
*(Placeholders are intentional. Each phase gets its own steps, hosts, and KQL as it's built.)*
