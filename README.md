# Northstar Solutions – Incident Response Plan Portfolio

This repository contains **two separate portfolio deliverables** for a fictional organisation, Northstar Solutions:

1. **An organisational Incident Response Plan** – a standalone document that could be submitted as an example of my ability to develop an IR plan.
2. **A practical incident investigation case study** – a separate body of work showing how I would investigate a suspected incident using Splunk, document evidence and communicate findings.

The plan is not dependent on the case study. The investigation is a separate practical demonstration of applying incident response principles to a simulated event.

> **Training project:** Northstar Solutions and incident INC-001 are fictional. All log data and events are simulated. No real organisation, user account or security incident is represented.

## Deliverable 1 – Organisational Incident Response Plan

**[Read the standalone Incident Response Plan](incident-response-plan.md)**

The plan covers:
- Purpose, scope and objectives.
- Roles and responsibilities.
- Incident severity and prioritisation.
- Preparation, detection and analysis, containment, eradication, recovery and post-incident review.
- Reporting and escalation.
- Evidence handling and documentation.
- Communications, privacy and regulatory considerations.
- Business continuity, closure and plan maintenance.

This document is intended to demonstrate the ability to design a structured organisational response process. It does not contain the detailed evidence or screenshots from the simulated investigation.

## Deliverable 2 – Practical Incident Investigation

**[Open the INC-001 investigation case study](incident-investigation/README.md)**

This separate case study demonstrates how a Level 1 SOC analyst could investigate a suspected account compromise using Splunk. It includes:
- Investigation overview and scope.
- Annotated Splunk evidence walkthrough with screenshots.
- SPL queries and explanations.
- Incident timeline.
- Investigation findings and provisional severity.
- Evidence gaps, limitations and recommended escalation.

### Scenario summary

The simulated logs show repeated failed authentication attempts against four accounts from one source address. One account, `j.smith`, subsequently has a successful logon from that source using an unfamiliar workstation label. The same account then accesses a Finance network share and an object-access event references a payroll spreadsheet.

The evidence supports treating this as a **suspected account compromise with potential access to sensitive information**. It does not prove who operated the source, whether the spreadsheet was read or copied, or whether data was exfiltrated.

## Important data limitation

The source address `198.51.100.23` belongs to the TEST-NET-2 range reserved for documentation and examples. It is used as a simulated suspicious source in this exercise. It is not a real attacker address and must not be presented as a verified malicious IP or recommended for real-world blocking.

## Skills demonstrated across the two deliverables

- Incident response planning and lifecycle design.
- SOC alert triage and investigation using Splunk.
- SPL searching, filtering, grouping and correlation.
- Windows Security event interpretation.
- Authentication anomaly investigation.
- Timeline construction and evidence documentation.
- Provisional severity assessment and escalation.
- Clear reporting of confirmed facts, assumptions and unknowns.

## Disclaimer

This is an educational portfolio exercise. The IR plan is an illustrative draft, not an operational policy approved for use by a real organisation. Any real incident response actions must follow the organisation's policies, authority structure, legal obligations and change-control procedures.
