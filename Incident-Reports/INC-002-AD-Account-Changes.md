# INC-002 — Active Directory Account and Group Changes

- **Case type:** Controlled lab detection validation
- **Endpoint:** `DC01`
- **Events:** `4720` (user account created), `4728` (member added to security-enabled global group)
- **Observed volume:** 15 matching events in selected 24-hour window
- **Disposition:** Auditing validated; authorization review required

## Summary
AD SENTINEL recorded account creation and group membership changes. Visible created accounts included `employee1`, `analyst1`, `adam`, `bob` and `alice`; `Administrator` was shown as initiating account for those visible records. Event 4728 records showed members added to `SOC-Analysts`.

## Evidence
**4720:** Visible accounts: `employee1`, `analyst1`, `adam`, `bob`, `alice`. Initiating account shown: `Administrator`; target domain: `CORP`.

**4728:** Visible target group: `SOC-Analysts`. Member distinguished names corresponded to Alice Johnson, Bob Smith, SOC analyst and Test Employee. Initiating account shown: `Administrator`.

Older records also included `ANONYMOUS LOGON` and `WDAGUtilityAccount`; these need separate context and should not automatically be called malicious.

## MITRE ATT&CK
- `T1136.002 – Domain Account` is a candidate mapping for domain account creation.
- `T1098 – Account Manipulation` is a candidate mapping for group membership changes. Do not assume a sub-technique from the event ID alone.

## Conclusion and follow-up
The lab successfully audited account and group changes. Visible activity was consistent with lab configuration. Logs identify the initiating account but do not prove approval. Verify against a lab test plan/change record, review target-group privileges and alert on unexpected privileged changes.
