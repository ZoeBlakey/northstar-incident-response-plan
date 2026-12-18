# Northstar Solutions – Incident Response Plan

A practical, portfolio-style incident response project for a fictional technology company of approximately 50 employees. This repository combines an organisational incident response plan with a simulated Level 1 Security Operations Centre (SOC) investigation using Splunk.

> **Training project:** Northstar Solutions and incident INC-001 are fictional. All log data and events are simulated. No real organisation, user account or security incident is represented.

## Project at a glance

**Scenario:** INC-001 – Suspected Account Compromise  
**Tool:** Splunk Enterprise – Search & Reporting  
**Dataset:** 35 simulated Windows Security events  
**Assessment:** High provisional severity – suspected account compromise and potential access to sensitive Finance information.

## Project objectives

- Develop a structured incident response plan with clear roles, escalation and decision-making.
- Apply an incident response lifecycle to a realistic account-compromise scenario.
- Use Splunk Search Processing Language (SPL) to investigate authentication and file-access events.
- Correlate Windows Security events and build an evidence-led timeline.
- Distinguish confirmed observations from assumptions and document investigation gaps.
- Recommend proportionate response actions and further evidence collection.

## Start here

1. Read the [Incident Response Plan](incident-response-plan.md) to understand the organisation's response process.
2. Read the [Investigation Overview](incident-investigation/investigation-overview.md) for the fictional scenario and scope.
3. Follow the [Splunk Evidence Walkthrough](incident-investigation/evidence-walkthrough.md) to see each search, screenshot, result and analyst interpretation.
4. Review the [Incident Timeline](incident-investigation/incident-timeline.md) and [Investigation Findings](incident-investigation/investigation-findings.md).
5. Use the [Splunk Queries](incident-investigation/splunk-queries.md) page to reproduce the searches.

## Repository structure

| File or folder | Purpose |
|---|---|
| [Incident Response Plan](incident-response-plan.md) | Organisational response plan, roles, severity, lifecycle and checklists |
| [Investigation Overview](incident-investigation/investigation-overview.md) | Scenario, scope and investigation approach |
| [Evidence Walkthrough](incident-investigation/evidence-walkthrough.md) | Annotated Splunk screenshots, SPL searches and explanations |
| [Incident Timeline](incident-investigation/incident-timeline.md) | Chronological summary of simulated activity |
| [Investigation Findings](incident-investigation/investigation-findings.md) | Evidence, assessment, impact, response recommendations and limitations |
| [Splunk Queries](incident-investigation/splunk-queries.md) | SPL searches used during the investigation |
| [Screenshots](screenshots/) | Original Splunk evidence screenshots and screenshot index |

## Scenario summary – INC-001

The simulated logs show repeated failed authentication attempts against four accounts from one source address. One account, `j.smith`, subsequently has a successful logon from that source using an unfamiliar workstation label. The same account then accesses a Finance network share and an object-access event references a payroll spreadsheet.

The evidence supports treating this as a **suspected account compromise with potential access to sensitive information**. It does not prove who operated the source, whether the spreadsheet was read or copied, or whether data was exfiltrated.

## Key investigation results

- **35** events returned from the Splunk training index.
- **27** failed logon events (Windows event ID 4625).
- **6** successful logon events (event ID 4624).
- **1** network-share access event (event ID 5140).
- **1** object-access event (event ID 4663).
- Four accounts had failed logons from the simulated source; only `j.smith` had a successful logon from it in this dataset.
- The account's subsequent resource-access events reference `\\NS-FS01\Finance` and `D:\Shares\Finance\Payroll-Q4.xlsx`.

## Important data limitation

The source address `198.51.100.23` belongs to the TEST-NET-2 range reserved for documentation and examples. It is used as a simulated suspicious source in this exercise. It is not a real attacker address and must not be presented as a verified malicious IP or recommended for real-world blocking.

## Skills demonstrated

- Splunk searching and SPL
- Windows Security event interpretation
- Authentication anomaly investigation
- Account, source-IP and workstation correlation
- Timeline construction
- Evidence-based incident assessment
- Provisional severity and escalation decisions
- Incident response planning and documentation
- Clear communication of uncertainty and investigative gaps

## Disclaimer

This is an educational simulation, not an operational plan approved for use by a real organisation. Any real incident response actions must follow the organisation's policies, authority structure, legal obligations and change-control procedures.
