# INC-001 — Failed Authentication Investigation

- **Case type:** Controlled lab detection validation
- **Endpoint:** `DC01`
- **Event:** Windows Security `4625`
- **Observed volume:** 3 matching events in selected 24-hour window
- **Disposition:** Detection validated; no compromise established

## Summary
AD SENTINEL identified three failed authentication events on the domain controller. Reviewed records showed loopback source addresses (`::1` and `127.0.0.1`), consistent with local host communication and controlled local authentication testing.

## Evidence
| Field | Observed value |
|---|---|
| Host | `DC01` |
| Target accounts | `Administrator`, `DC01` |
| Source addresses | `::1`, `127.0.0.1` |
| Status | `0xC000006D` |
| Substatus | `0xC000006A` |
| Visible logon type | `2` |

`0xC000006A` indicates an incorrect password. Logon type 2 represents an interactive logon. Confirm complete XML before relying on fields not displayed in the table.

## Investigation
1. Queried `XmlWinEventLog:Security` for Event ID 4625.
2. Extracted target account, source address, logon type, status and substatus.
3. Reviewed three records and observed loopback addresses.
4. Compared activity with the planned local lab validation.

## MITRE ATT&CK
`T1110 – Brute Force` is a candidate mapping for repeated failed-authentication patterns. Three local failures alone do not establish brute force; no remote source or compromise was demonstrated.

## Conclusion and follow-up
Failed-logon detection and Splunk ingestion worked. Evidence is consistent with authorized local testing. Correlate with 4624 and lockout events, define thresholds and exclusions, and retain raw XML with the exact search time range.
