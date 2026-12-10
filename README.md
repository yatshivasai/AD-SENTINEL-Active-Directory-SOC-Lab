# AD SENTINEL 3.0 — Active Directory Threat Detection & Monitoring Lab

> A hands-on SOC/SIEM lab collecting Windows security, PowerShell and Sysmon telemetry from a Windows Server Active Directory domain controller and analyzing it in Splunk Enterprise.

![Architecture](Architecture/architecture.png)

## Overview
AD SENTINEL is a home-lab project for Windows security monitoring, event-log collection, SIEM searches, detection validation and incident investigation. The lab uses Windows Server 2022 (`DC01`, domain `corp.local`), Sysmon, Splunk Universal Forwarder and Splunk Enterprise on Ubuntu. Activities in the reports were intentionally generated in an isolated lab; they are not evidence of a real compromise.

## Architecture
| Component | Role |
|---|---|
| Ubuntu host | Splunk Enterprise and KVM/QEMU virtualization |
| Windows Server 2022 VM (`DC01`) | Active Directory domain controller and event source |
| Sysmon | Process telemetry; Event ID 1 validated |
| Splunk Universal Forwarder | Collects and forwards Windows event logs |
| Splunk Enterprise | Indexes telemetry and provides searches/dashboards |
| Forwarding | DC01 → receiver over TCP 9997 |

Lab network values: `192.168.100.0/24`; Ubuntu host-side gateway/receiver `192.168.100.1`; DC01 `192.168.100.10`. These are lab-specific; change them for your setup. Keep the domain controller isolated from the public internet.

## Technologies
Windows Server 2022, Active Directory, Ubuntu, KVM/QEMU, Splunk Enterprise 10.6.2.5, Splunk Universal Forwarder, Sysmon, Windows Advanced Audit Policy, PowerShell Script Block Logging, SPL, MITRE ATT&CK.

## Validated telemetry
| Activity | Event ID | Observed lab result |
|---|---:|---|
| Failed logon | 4625 | 3 events; loopback sources `::1` and `127.0.0.1` observed |
| Successful logon | 4624 | 346 events in selected 24-hour window |
| AD user creation | 4720 | 8 events in selected 24-hour window |
| Group membership change | 4728 | 7 events; `SOC-Analysts` visible |
| PowerShell Script Block Logging | 4104 | Marker `AD SENTINEL 4104 VALIDATION` indexed |
| Sysmon process creation | 1 | `notepad.exe` with `powershell.exe` parent observed; 6 matching events |

Counts are from the selected 24-hour search window on 2026-12-10 and may include prior lab activity. Re-run the SPL to reproduce current results.

## Dashboard
The Splunk Dashboard Studio dashboard is **AD SENTINEL 3.0 – Professional SOC Command Center**. It includes KPI cards, timeline, event distribution, endpoint/telemetry filters, failed-logon analysis, account/group activity, Sysmon and PowerShell panels, candidate MITRE mappings and investigation tables.

Add your own sanitized screenshots to `Dashboard/screenshots/`. Place the exact JSON source that successfully imported into your Splunk instance at `Dashboard/AD_SENTINEL_3.0.json`. The generated source discussed during development needed a visualization compatibility correction; publish only the final source personally verified in Splunk.

## Detection use cases
1. Failed authentication — 4625.
2. Successful authentication visibility — 4624.
3. Domain account creation — 4720.
4. Security-enabled global group membership changes — 4728.
5. PowerShell script block visibility — 4104.
6. Process creation — Sysmon 1.

SPL examples are in `Detection-Rules/`. Field extraction and sourcetype names vary by deployment; validate against raw events.

## MITRE ATT&CK candidate mappings
| Observed behavior | Candidate technique | Qualification |
|---|---|---|
| Failed logons | [T1110 – Brute Force](https://attack.mitre.org/techniques/T1110/) | A few failures alone do not establish brute force. |
| Domain account creation | [T1136.002 – Domain Account](https://attack.mitre.org/techniques/T1136/002/) | Confirm context and authorization. |
| Group membership modification | [T1098 – Account Manipulation](https://attack.mitre.org/techniques/T1098/) | Group changes may be routine administration. |
| PowerShell execution | [T1059.001 – PowerShell](https://attack.mitre.org/techniques/T1059/001/) | Script content/context determines relevance. |
| Sysmon Event ID 1 | No mapping from event alone | Process creation is telemetry, not inherently malicious. |

## Incident reports
- [INC-001 — Failed Authentication](Incident-Reports/INC-001-Failed-Authentication.md)
- [INC-002 — AD Account and Group Changes](Incident-Reports/INC-002-AD-Account-Changes.md)
- [INC-003 — PowerShell and Process Investigation](Incident-Reports/INC-003-PowerShell-Process-Investigation.md)

These are controlled lab investigation reports, not confirmed real-world incidents.

## Setup and reproduction
See [installation](Documentation/installation.md), [testing results](Documentation/testing-results.md) and [limitations](Documentation/limitations.md). High-level workflow: build an isolated libvirt network and Windows Server VM; configure AD DS and audit policies; install Sysmon and enable PowerShell Script Block Logging; install/configure the Universal Forwarder; enable Splunk receiving on TCP 9997; validate ingestion; run SPL; import and validate Dashboard Studio JSON.

## Safety and privacy
Never commit passwords, authentication tokens, private keys, API keys, real user data or unredacted logs. Use lab-only credentials. Only test systems you own or are authorized to administer.

## Author
**Shiva Sai** — B.Tech ECE | Cybersecurity / SOC Analyst learning portfolio. Add preferred professional contact links before publishing.

---

## ☕ Support This Project

If you find AD SENTINEL useful, consider supporting my work.
Your support helps me develop more open-source cybersecurity tools and projects.

<p align="center">
  <a href="https://buymeacoffee.com/mokagan">
    <img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support_My_Work-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me a Coffee">
  </a>
</p>
