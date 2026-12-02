# Hybrid SOC Detection — Microsoft Sentinel

A build of a **hybrid SOC pipeline**: on-prem Windows servers ship security
telemetry to **Microsoft Sentinel** (cloud SIEM), where scheduled **KQL analytics rules** detect
simulated attacks and raise incidents mapped to **MITRE ATT&CK**.

Built end-to-end on free tooling: two VirtualBox Windows servers (a domain controller + a member
server), onboarded to Azure with **Azure Arc**, streaming Windows Security Events through the
**Azure Monitor Agent** into a **Log Analytics workspace** with Sentinel enabled.

> The environment exercises the full detection engineering loop — collect → detect → alert → investigate →
> map to ATT&CK — end to end on self-hosted infrastructure, against the core telemetry primitives:
> logons, privilege changes, process creation, and log tampering.

---

## Architecture

```
  On-prem (VirtualBox)                         Azure (cloud)
 ┌─────────────────────┐                 ┌──────────────────────────────┐
 │  DC01  (Domain Ctrl)│──Arc + AMA──┐   │  Log Analytics workspace     │
 │  Member1 (member)   │──Arc + AMA──┼──▶│   └─ Microsoft Sentinel      │
 └─────────────────────┘  Windows    │   │       ├─ Analytics rules (KQL)│
        Security Events (4624/4688…) │   │       ├─ Incidents            │
                                     │   │       └─ Investigation graph  │
                                     └──▶│  Data Collection Rule (DCR)   │
                                         └──────────────────────────────┘
```

- **Log sources:** on-prem Windows servers (DC + member). No Azure VMs — the servers are the source, Sentinel is the brain.
- **Transport:** Azure Arc onboards each server into Azure; a Data Collection Rule provisions the Azure Monitor Agent (AMA) and forwards the Windows **Security** event log.
- **Detection:** scheduled KQL queries in Sentinel Analytics create alerts → grouped into Incidents → triaged in the investigation graph.

See [`docs/architecture.md`](docs/architecture.md), [`docs/environment-setup.md`](docs/environment-setup.md), and the full
[`docs/commands-run.md`](docs/commands-run.md) (every command, end to end) for the build.

---

## Detections (KQL → MITRE ATT&CK)

| Detection | Event ID(s) | ATT&CK | File |
|---|---|---|---|
| Brute force / password spray | 4625 | T1110 | [`detections/bruteforce.kql`](detections/bruteforce.kql) |
| Privilege escalation (added to Domain Admins) | 4728 / 4732 / 4756 | T1098, T1078 | [`detections/privilege-escalation.kql`](detections/privilege-escalation.kql) |
| New account created | 4720 | T1136.001 | [`detections/new-account.kql`](detections/new-account.kql) |
| Security log cleared | 1102 | T1070.001 | [`detections/log-cleared.kql`](detections/log-cleared.kql) |
| Account lockout | 4740 | T1110 (impact) | [`detections/account-lockout.kql`](detections/account-lockout.kql) |
| Suspicious recon via command line | 4688 | T1059, T1087 | [`detections/recon-cmdline.kql`](detections/recon-cmdline.kql) |

---

## Attack simulation

All detections are validated by **safe, self-inflicted attacks on the test hosts only** — creating a
rogue account, adding it to Domain Admins, brute-forcing logons, clearing the Security log, running
recon, and an EICAR malware test. See [`attack-sim/attack-simulation.md`](attack-sim/attack-simulation.md).

> ⚠️ **Test environment only.** Never run the simulation against anything but an isolated environment you own.

---

## Windows Security event IDs worth knowing

| ID | Meaning | ID | Meaning |
|---|---|---|---|
| 4624 | logon success | 4720 | user created |
| 4625 | logon failure | 4728/4732/4756 | added to group |
| 4740 | account lockout | 4724 | password reset |
| 4688 | process created (+ cmdline if audited) | 4672 | special privileges assigned |
| 1102 | **Security log cleared** (attacker cleanup) | 4769 | Kerberos ticket |

## Cross-platform note (Windows ↔ Linux)

The same primitives exist on Linux and onboard the same way (Arc + AMA → `Syslog` / auditd):
logon 4624/4625 ≈ sshd Accepted/Failed; privilege use 4672 ≈ sudo/su; process 4688 ≈ auditd execve;
account create 4720 ≈ useradd. **ASIM** normalizes all sources so one rule can span Windows + Linux + cloud.

---

## Roadmap — in progress / planned
> Living section. This environment is being extended; items below are next up. See [`docs/roadmap.md`](docs/roadmap.md) for detail.

- [ ] **Onboard local Ubuntu servers** (self-hosted, "free" VMs) as Linux log sources — Arc + AMA (Linux) → `Syslog` (auth/authpriv) + auditd.
- [ ] **CEF ingestion** — stand up a CEF/syslog forwarder to pull in third-party appliance logs (firewall, etc.) via **Common Event Format** → Sentinel `CommonSecurityLog`.
- [ ] Linux detections (failed SSH, sudo abuse, new user, auditd execve) — mirroring the Windows rules.
- [ ] Cross-platform rules using **ASIM** (one rule spanning Windows + Linux).
- [ ] Sysmon on the Windows hosts for richer process/network telemetry.
- [ ] SOAR playbook (automated response: disable user / isolate host).

*(Placeholders above are intentional — this section and `docs/roadmap.md` get filled in as each phase lands.)*

---

## Stack
Microsoft Sentinel · KQL · Azure Arc · Azure Monitor Agent / Data Collection Rules · Windows Security auditing · MITRE ATT&CK.
