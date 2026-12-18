# Northstar Solutions – Incident Response Plan

A practical, portfolio-style incident response project for a fictional technology company of approximately 50 employees. It combines a written incident response plan with a simulated Level 1 Security Operations Centre (SOC) investigation using Splunk.

> **Important:** Northstar Solutions and incident INC-001 are fictional. All events and log data are simulated for learning purposes. No real organisation, user account, or security incident is represented.

## Project objectives

- Develop a structured incident response plan with clear roles, escalation and decision-making.
- Apply the incident response lifecycle to a realistic account-compromise scenario.
- Use Splunk Search Processing Language (SPL) to investigate authentication and file-access events.
- Build an evidence-led timeline and distinguish confirmed facts from assumptions.
- Document containment recommendations, investigation limitations and lessons learned.

## Repository contents

| File or folder | Purpose |
|---|---|
| [Incident Response Plan](incident-response-plan.md) | Main organisational response plan, including roles, severity, lifecycle and checklists |
| [Investigation overview](incident-investigation/investigation-overview.md) | Scenario, scope and investigation approach for INC-001 |
| [Incident timeline](incident-investigation/incident-timeline.md) | Chronological summary of the simulated activity |
| [Investigation findings](incident-investigation/investigation-findings.md) | Evidence, assessment, impact and limitations |
| [Splunk queries](incident-investigation/splunk-queries.md) | SPL searches used during the investigation |
| [Screenshots](screenshots/) | Evidence screenshots from the Splunk investigation (to be added) |

## Scenario summary – INC-001

The simulated logs show repeated failed authentication attempts against several accounts from the same source address. One account, `j.smith`, subsequently has a successful logon from that source using an unfamiliar workstation label. The same account then accesses a Finance network share and an object-access event references a payroll spreadsheet.

The evidence supports treating this as a **suspected account compromise with potential access to sensitive information**. It does not prove who operated the source, whether the spreadsheet was read or copied, or whether data was exfiltrated.

## Key investigation results

- **35** events ingested into the Splunk index.
- **27** failed logon events (Windows event ID 4625).
- **6** successful logon events (event ID 4624).
- **1** network-share access event (event ID 5140).
- **1** object-access event (event ID 4663).
- Four accounts had failed logons from the simulated source; only `j.smith` had a successful logon from it in this dataset.

## Important data limitation

The source address `198.51.100.23` belongs to the TEST-NET-2 range reserved for documentation and examples. It is used as a simulated suspicious source in this exercise. It is not a real attacker address and must not be presented as a verified malicious IP or recommended for real-world blocking.

## Skills demonstrated

- Splunk searching and event filtering
- Windows Security Event ID interpretation
- Authentication anomaly investigation
- Account and source-IP correlation
- Timeline construction
- Evidence-based incident assessment
- Incident response planning and documentation
- Clear communication of uncertainty and investigative gaps

## Disclaimer

This is an educational simulation, not an operational plan approved for use by a real organisation. Any real incident response actions must follow the organisation's policies, authority structure, legal obligations and change-control procedures.
