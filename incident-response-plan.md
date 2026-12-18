# Northstar Solutions – Incident Response Plan

**Document type:** Security incident response plan  
**Organisation:** Northstar Solutions (fictional)  
**Organisation profile:** Small technology company, approximately 50 employees  
**Status:** Portfolio exercise / draft for learning  
**Version:** 1.0

> **Document control:** This is a simulated plan created for a cybersecurity portfolio. It is not an approved operational policy. A real organisation must adapt it to its systems, contracts, regulatory obligations, personnel and decision-making authority.

## 1. Purpose

This plan establishes a consistent approach for identifying, reporting, assessing, containing, eradicating and recovering from information security incidents affecting Northstar Solutions. A documented response helps reduce disruption and potential harm, supports timely decisions, preserves useful evidence and clarifies who is responsible for each action.

The plan recognises that incident response is not simply a technical fix. Actions must also consider business continuity, staff and customer communications, evidence preservation, privacy and legal obligations.

## 2. Scope

This plan applies to suspected or confirmed incidents involving Northstar's:

- Employee accounts, privileged accounts and authentication services.
- Workstations, laptops, servers and network infrastructure.
- Business applications, cloud services, email and collaboration platforms.
- File shares, databases and information held or processed by the company.
- Remote access services, endpoints and removable media.
- Third-party suppliers where their systems or services affect Northstar's security.

All employees and contractors must report suspected incidents promptly. Technical response is coordinated by the designated incident lead and relevant IT/SOC personnel.

## 3. Objectives

1. Protect people, business operations and information.
2. Identify and assess incidents as early as possible.
3. Limit the scope and impact through authorised containment.
4. Preserve relevant evidence and maintain an accurate incident record.
5. Remove the cause of the incident and restore services safely.
6. Meet applicable contractual, legal and regulatory requirements.
7. Capture lessons learned and improve security controls.

## 4. Roles and responsibilities

| Role | Responsibilities |
|---|---|
| All employees and contractors | Report suspicious activity promptly; follow instructions; avoid investigating or altering affected systems themselves unless authorised. |
| SOC Analyst – Level 1 | Monitor alerts and logs, perform initial triage, validate indicators, record evidence, assign an initial severity and escalate promptly. |
| SOC Analyst – Level 2 / Security specialist | Lead deeper technical investigation, correlate evidence across systems, advise on containment and identify scope. |
| IT Administrator | Carry out authorised account, endpoint, server and network actions; support recovery and technical validation. |
| Incident Manager / Response Lead | Coordinate the response, assign tasks, maintain the incident log, approve or obtain approval for actions and manage escalation. |
| Senior Management | Make business-impact decisions, allocate resources and approve significant disruption or risk acceptance. |
| Data Protection Lead | Assess personal-data implications, advise on UK GDPR obligations and coordinate regulatory or individual notifications where required. |
| Communications / HR (as needed) | Coordinate approved internal, employee, customer or external communications. |

One person may hold more than one role in a small organisation. Responsibilities and approval authority must still be clear.

## 5. Incident severity and prioritisation

Severity should reflect the credible impact, scope, sensitivity of affected information, privilege of affected accounts, business criticality and whether malicious activity may still be active. The initial rating is provisional and must be reviewed as evidence changes.

| Severity | Typical indicators | Response |
|---|---|---|
| Critical | Widespread compromise, major service outage, privileged control-plane compromise, or confirmed significant exposure of highly sensitive data. | Immediate escalation to senior management and incident response leadership; prioritise coordinated containment and continuity. |
| High | Credible account or endpoint compromise, access to sensitive business data, multiple affected users, or active targeted activity. | Urgent escalation to Level 2 / incident lead; investigate and contain promptly. |
| Medium | Limited suspicious activity with no confirmed compromise or sensitive-data impact, but requiring investigation. | Assign an owner, investigate within agreed response targets and escalate if scope or impact increases. |
| Low | Isolated benign event, policy issue or low-risk alert with no evidence of compromise. | Record, validate and close with rationale or monitor as appropriate. |

Severity is not a substitute for incident classification or legal assessment. Any suspected personal-data breach must be referred to the Data Protection Lead.

## 6. Incident response lifecycle

### 6.1 Preparation

Maintain the capability to respond before an incident occurs:

- Keep asset, account, system-owner and supplier inventories current.
- Maintain secure, tested backups and documented recovery procedures.
- Ensure relevant security logs are enabled, time-synchronised, retained and accessible to authorised responders.
- Maintain endpoint protection, identity controls, MFA and secure administrative access.
- Keep contact and escalation details available, including out-of-hours arrangements.
- Define approval authority for account disablement, endpoint isolation, network changes and service shutdown.
- Train employees to recognise and report suspicious activity.
- Exercise the plan and review it after material system or organisational changes.

### 6.2 Detection and analysis

1. Receive an alert, employee report, supplier notification or other indication.
2. Create an incident record with a unique reference, reporter/source, date/time and analyst.
3. Preserve the original alert and relevant logs; record time zone and any clock differences.
4. Validate the signal and distinguish expected activity, false positives and suspicious behaviour.
5. Identify affected users, devices, systems, IP addresses, applications and data.
6. Build a timeline and correlate identity, endpoint, network, cloud and application telemetry.
7. Assess business impact, data sensitivity, scope and whether activity may be ongoing.
8. Assign an initial severity and confidence level; document what is known, unknown and inferred.
9. Escalate according to severity and notify the Data Protection Lead where personal data may be involved.

A Level 1 analyst should not overstate conclusions. For example, a successful login after repeated failures may indicate compromise, but logs alone may not identify the person responsible.

### 6.3 Containment

Containment aims to limit harm while considering business impact and evidence preservation.

Possible actions, subject to authorisation and circumstances:

- Disable or temporarily restrict a compromised account.
- Reset credentials using a trusted process and review MFA methods.
- Revoke active sessions, refresh tokens and other relevant authentication tokens.
- Isolate an affected endpoint using approved endpoint tools.
- Restrict suspicious network paths, remote access or application permissions.
- Disable exposed keys, secrets or service credentials and rotate them safely.
- Apply temporary monitoring or access restrictions while scope is established.

Before disruptive actions, responders should consider volatile evidence, business continuity and whether an attacker may retain other access. If harm is ongoing, immediate containment may take priority; document the decision and actions taken. Blocking an IP address should be based on validated intelligence and context, not merely an address appearing in a training dataset.

### 6.4 Eradication

After containment and evidence capture:

- Identify and remove malware, unauthorised tools, persistence mechanisms or malicious configurations.
- Patch exploited vulnerabilities and correct insecure configurations.
- Reset affected credentials and rotate exposed secrets.
- Review account permissions, privileged roles, MFA registrations, forwarding rules, scheduled tasks and remote access configuration as relevant.
- Identify and address the root cause and any related weaknesses.
- Confirm eradication through appropriate endpoint, identity and system checks.

Do not assume that disabling one account or blocking one network address removes all attacker access.

### 6.5 Recovery

Restore affected services in a controlled manner:

1. Confirm systems are clean and required security controls are functioning.
2. Restore from known-good backups where necessary.
3. Validate system integrity, access permissions, logging and monitoring.
4. Re-enable accounts and services only when authorised and safe.
5. Monitor for recurring indicators or renewed suspicious activity.
6. Confirm business owners can use restored services and record any residual risks.
7. Maintain heightened monitoring for an agreed period based on incident severity.

### 6.6 Post-incident review

As soon as practical after stabilisation:

- Confirm the timeline, scope, impact, root cause and response decisions.
- Record what worked, what caused delay and what evidence was unavailable.
- Identify control improvements, owners and target completion dates.
- Review alerting, logging, access controls, training, backups and supplier arrangements.
- Update playbooks and this plan where necessary.
- Share an appropriate summary with relevant stakeholders.
- Track improvement actions through to completion.

## 7. Reporting and escalation

Employees and contractors must report suspected security incidents immediately through the approved internal reporting channel or designated IT/security contact. If normal channels are unavailable, use the documented out-of-hours escalation route.

The SOC Level 1 analyst should:

- Acknowledge and record the report.
- Capture the initial facts without delaying escalation.
- Preserve relevant alert identifiers and timestamps.
- Escalate High and Critical incidents immediately to the incident lead / Level 2.
- Escalate suspected personal-data breaches to the Data Protection Lead.
- Keep a record of who was notified, when, and what decisions were made.

Do not promise that an incident is contained or that data is safe until evidence supports that conclusion.

## 8. Evidence handling and documentation

Evidence may include SIEM searches and exports, authentication logs, endpoint telemetry, firewall and proxy records, cloud audit logs, file-server auditing, email records and relevant system images.

Responders should:

- Record the source, collector, date/time, time zone and method of collection.
- Preserve original evidence where possible and work from copies.
- Restrict access to evidence and store it securely.
- Record transfers, access and analysis to maintain an appropriate chain of custody.
- Avoid unnecessary changes to affected systems.
- Document commands, queries, filters and interpretation.
- Record any gaps, retention limits, clock differences or collection failures.
- Follow company retention, privacy and legal-hold requirements.

A screenshot can support an investigation record, but should not replace the underlying log export where that is available.

## 9. Communications, privacy and regulatory considerations

Only authorised personnel should issue internal or external statements. Communications should be accurate, timely, proportionate and coordinated with management and relevant specialists.

Where personal data may have been affected, the Data Protection Lead should assess the facts under UK GDPR and the Data Protection Act 2018. Where a personal-data breach is reportable to the Information Commissioner's Office, notification is generally required without undue delay and, where feasible, within 72 hours of becoming aware. If the breach is likely to result in a high risk to individuals' rights and freedoms, affected individuals may also need to be informed without undue delay. These decisions depend on the circumstances and should be made by the responsible privacy/legal personnel.

Also consider contractual, sector-specific, law-enforcement and supplier notification requirements where applicable. This plan does not replace legal advice.

## 10. Business continuity

Incident response must consider the availability of critical services and the safety of business operations. Before isolating systems, disabling accounts or shutting down services, responders should assess operational dependencies and obtain the required approval where practicable.

Where immediate containment is necessary to prevent ongoing harm, the incident lead should coordinate the action, record the rationale and inform affected business owners as soon as possible. Continuity arrangements may include alternative processes, prioritised service restoration and approved workarounds.

## 11. Incident closure criteria

An incident may be closed when:

- The incident lead agrees that response objectives have been met.
- The known scope and impact have been documented, including unresolved uncertainty.
- Containment and eradication actions are complete or formally risk-accepted.
- Services have been restored and validated, or a recovery plan is agreed.
- Required notifications and stakeholder communications have been addressed.
- Evidence is stored and the incident record is complete.
- Lessons learned and follow-up actions have named owners.

Closure does not mean every uncertainty has been eliminated. Outstanding risks and actions must remain visible and tracked.

## 12. Plan maintenance and testing

The Incident Manager should review this plan at least annually and after significant incidents, exercises, organisational changes or major technology changes. Tabletop exercises should test reporting, escalation, decision authority, evidence handling, communications and recovery. Findings should be recorded and assigned to owners.

---

## Appendix A – Initial response checklist

- [ ] Record incident reference, reporter, time and initial description.
- [ ] Preserve the original alert and relevant evidence.
- [ ] Validate the activity and identify affected accounts, devices and systems.
- [ ] Build an initial timeline and record time zones.
- [ ] Assess sensitivity, business impact, scope and ongoing risk.
- [ ] Assign provisional severity and confidence; document unknowns.
- [ ] Escalate to the incident lead / Level 2 as required.
- [ ] Refer possible personal-data impact to the Data Protection Lead.
- [ ] Obtain authorisation for disruptive containment where practicable.
- [ ] Record all decisions, actions, owners and timestamps.
- [ ] Confirm eradication and recovery checks.
- [ ] Complete a post-incident review and track improvements.

## Appendix B – Practical case study: INC-001

This repository includes a fictional Splunk investigation involving repeated failed logons, a subsequent successful logon for one account from an unfamiliar device, and events referencing a Finance share and payroll spreadsheet.

The simulated evidence supports a **High provisional severity** because of suspected account compromise and potential access to sensitive payroll information. The dataset does not prove data theft, exfiltration, the identity of an attacker, MFA bypass or continued access.

The address `198.51.100.23` is in the TEST-NET-2 documentation range and is used only as a simulated source in this exercise. It must not be represented as a real malicious IP or blocked in a real environment on the basis of this exercise.

See the `incident-investigation/` folder for the scenario, timeline, findings and SPL searches.
