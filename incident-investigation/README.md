# INC-001 – Practical Incident Investigation Case Study

**Organisation:** Northstar Solutions (fictional)  
**Incident reference:** INC-001 – Suspected Account Compromise  
**Role perspective:** SOC Analyst – Level 1  
**Tool:** Splunk Search & Reporting  
**Dataset:** 35 simulated Windows Security events  
**Provisional severity:** High

This folder is a **separate practical case study**. It demonstrates how I would investigate a suspected security incident, analyse available evidence, document findings and escalate to the appropriate team.

It is separate from the organisational Incident Response Plan, which is available at the repository root: [Northstar Incident Response Plan](../incident-response-plan.md).

## Investigation workflow

1. [Investigation Overview](investigation-overview.md) – scenario, objectives, scope and limitations.
2. [Splunk Evidence Walkthrough](evidence-walkthrough.md) – the searches performed, screenshots, results and analyst explanations.
3. [Incident Timeline](incident-timeline.md) – chronological sequence of the simulated events.
4. [Investigation Findings](investigation-findings.md) – evidence assessment, provisional severity, recommendations and evidence gaps.
5. [Splunk Queries](splunk-queries.md) – consolidated SPL query reference.
6. [Screenshots](../screenshots/) – original screenshots captured during the Splunk exercise.

## Summary of findings

The dataset contains 27 failed logons (4625), six successful logons (4624), one share-access event (5140) and one object-access event (4663). Four accounts received failed logons from the same simulated source. Only `j.smith` has a successful logon from that source in this dataset, using the workstation label `UNKNOWN-DEVICE`.

Subsequent events under `j.smith` reference the Finance share `\\NS-FS01\Finance` and `D:\Shares\Finance\Payroll-Q4.xlsx`.

The evidence supports **suspected account compromise and potential access to sensitive Finance information**. It does not prove data theft, exfiltration, MFA bypass or continued access.

## Important simulation note

The address `198.51.100.23` is in the TEST-NET-2 range reserved for documentation and examples. It is used only as a simulated source in this training dataset. It is not a real malicious IP.

## Relationship to the Incident Response Plan

The standalone IR Plan describes the organisation-wide process, responsibilities and lifecycle. This investigation case study shows how an analyst might apply that process to one simulated incident. It is not part of the IR Plan document itself.
