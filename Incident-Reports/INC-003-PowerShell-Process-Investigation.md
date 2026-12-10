# INC-003 — PowerShell and Process Execution Investigation

- **Case type:** Controlled lab detection validation
- **Endpoint:** `DC01`
- **Events:** PowerShell `4104`; Sysmon `1`
- **Disposition:** Script-block and process-creation telemetry validated

## Summary
AD SENTINEL ingested a PowerShell Script Block Logging event containing `AD SENTINEL 4104 VALIDATION` from `C:\SOC-Validation.ps1`. Sysmon Event ID 1 recorded six matching `notepad.exe` process-creation events with `powershell.exe` as parent.

A broad process search returned 1,516 events and included `splunk-regmon.exe` launched by `splunkd.exe`, consistent with Splunk Universal Forwarder activity. The focused Notepad search isolated the intended test process.

## Evidence
| Source | Event | Observed evidence |
|---|---:|---|
| PowerShell Operational | 4104 | Validation marker and script path `C:\SOC-Validation.ps1` |
| Sysmon Operational | 1 | `C:\Windows\System32\notepad.exe` |
| Parent image | — | `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` |
| Host | — | `DC01` |

## MITRE ATT&CK
`T1059.001 – PowerShell` is a candidate mapping for PowerShell execution; 4104 alone does not make a script malicious. Sysmon Event ID 1 is process telemetry and does not independently establish a malicious technique.

## Conclusion and follow-up
PowerShell Script Block Logging and Sysmon process creation were validated end-to-end through Splunk. The script and Notepad launch were intentional benign lab actions. Review script content, command line, signer, hashes, parent process and surrounding events. Validate Sysmon Event ID 3 separately if network telemetry is needed.
