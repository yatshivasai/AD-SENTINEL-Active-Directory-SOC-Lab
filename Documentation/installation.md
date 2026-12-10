# Installation and Reproduction Guide

Adapt addresses and paths to your own lab. Keep the domain controller isolated from the public internet.

## Lab network
The lab used an isolated libvirt NAT network `soc-lab`: `192.168.100.0/24`; Ubuntu host-side gateway/receiver `192.168.100.1`; DC01 static IP `192.168.100.10`; DHCP pool `192.168.100.100–192.168.100.200`.

## Domain controller
Install Windows Server 2022 Desktop Experience in a VM named `DC01`, configure static IP/DNS, install AD DS and promote to a new forest/domain `corp.local`. Create lab OUs, users and security groups with lab-only credentials.

## Windows auditing
Configure Advanced Audit Policy for Account Logon, Logon/Logoff, Account Management, Directory Service Changes (where applicable), Detailed Tracking/Process Creation and Policy Change. Enable the policy forcing advanced audit subcategories to override legacy categories. Apply GPO and verify using `gpresult` and `auditpol`.

## Sysmon
Install from the official [Microsoft Sysinternals Sysmon page](https://learn.microsoft.com/sysinternals/downloads/sysmon) and use a reviewed configuration. Event ID 1 was validated. Event ID 3 needs suitable configuration and separate validation.

## PowerShell Script Block Logging
Enable `Computer Configuration → Policies → Administrative Templates → Windows Components → Windows PowerShell → Turn on PowerShell Script Block Logging`. Verify `HKLM\Software\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging\EnableScriptBlockLogging = 1`. The lab confirmed Event ID 4104 using the marker `AD SENTINEL 4104 VALIDATION`.

## Splunk receiver and forwarder
Install Splunk Enterprise on Ubuntu and enable receiving on TCP 9997. Run Splunk as a dedicated non-root account. Install Splunk Universal Forwarder on DC01.

Example `outputs.conf`:
```ini
[tcpout]
defaultGroup = splunk_indexer
[tcpout:splunk_indexer]
server = 192.168.100.1:9997
```

Example `inputs.conf`:
```ini
[WinEventLog://Security]
disabled = 0
index = main
renderXml = 1
[WinEventLog://System]
disabled = 0
index = main
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = main
renderXml = 1
[WinEventLog://Microsoft-Windows-PowerShell/Operational]
disabled = 0
index = main
renderXml = 1
```

Restart the forwarder after changes. Verify actual channel names and permissions. Do not commit secrets.

## Validate and dashboard
Start with `index=main | stats count by host sourcetype | sort -count`, then run the searches in `Detection-Rules/`. Confirm raw XML and field extraction. Import only the Dashboard Studio JSON personally verified with your installed Splunk version.
