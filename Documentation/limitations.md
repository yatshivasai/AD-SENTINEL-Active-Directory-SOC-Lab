# Limitations and Future Work

## Limitations
1. The validated environment primarily uses one domain controller; add a domain-joined Windows client for broader coverage.
2. All documented activity was intentionally generated for lab validation; no real compromise is claimed.
3. Event counts are time-window dependent and were captured on 2026-12-10.
4. Failed-logon thresholds are heuristics, not proof of brute force.
5. Event IDs do not uniquely prove MITRE techniques; review behavior and context.
6. Dashboard Studio JSON must be validated against the target Splunk version.
7. Sourcetypes and XML field extraction can vary; SPL uses this lab's observed structure.
8. Sysmon Event ID 3 network telemetry was not validated in this test sequence.
9. The dashboard triage table is read-only, not persistent case management.
10. Last-event time is not a true forwarder heartbeat.

## Future improvements
- Add a Windows 10/11 domain-joined workstation.
- Validate Sysmon Event ID 3 and enrich network events.
- Add saved searches, alert actions, allowlists and severity thresholds.
- Normalize fields with CIM where appropriate.
- Add persistent incident tracking and analyst disposition.
- Add scheduled detection regression tests and response playbooks.
