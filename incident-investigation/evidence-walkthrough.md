# INC-001 – Splunk Evidence Walkthrough

**Environment:** Splunk Search & Reporting  
**Index:** `northstar`  
**Dataset:** 35 simulated Windows Security events  
**Incident:** INC-001 – Suspected Account Compromise  
**Time zone:** UTC

> All screenshots and records in this walkthrough are part of a fictional training exercise. They are not evidence of a real cyber incident. The source address `198.51.100.23` is reserved TEST-NET-2 documentation space.

This page follows the investigation from ingestion validation through authentication analysis and resource-access review. Each screenshot is paired with the question the analyst was trying to answer, the SPL used, and a cautious interpretation.

## 1. Validate the data source

**Question:** Did the training dataset ingest successfully, and how many events are searchable?

```spl
index=northstar
| stats count
```

**Result:** 35 events.

![Splunk event ingestion count](../screenshots/01-event-ingestion.webp)

**Analyst note:** This is an initial data-quality check. It confirms that the expected training index returns events; it does not establish that the dataset is complete or representative of a live environment.

## 2. Understand the event mix

**Question:** Which Windows Security event types are present, and how frequently do they occur?

```spl
index=northstar
| stats count by event_id
| sort - count
```

**Result:** 27 event ID 4625 records, six event ID 4624 records, one event ID 4663 record and one event ID 5140 record.

![Splunk event ID breakdown](../screenshots/02-event-id-breakdown.webp)

**Analyst note:** The dataset is dominated by failed logons. The smaller number of successful logons and the two resource-access events provide useful pivots for further investigation.

## 3. Identify accounts receiving failed logons

**Question:** Are failed logons concentrated against one account, or distributed across several accounts?

```spl
index=northstar event_id=4625
| stats count by username source_ip
| sort - count
```

**Result:** 18 failures for `j.smith`; three each for `a.chen`, `m.patel` and `r.jones`. All are associated with the same simulated source address.

![Failed logons grouped by account and source](../screenshots/03-failed-logons-by-account.webp)

**Analyst note:** This pattern is suspicious and may be consistent with credential guessing or a multi-account authentication attack. The logs do not include the passwords attempted, so the exact technique—such as password spraying—cannot be confirmed.

## 4. Review successful authentication events

**Question:** Did any account successfully authenticate from the source associated with the failures?

```spl
index=northstar event_id=4624
| table timestamp_utc username source_ip workstation host
| sort 0 timestamp_utc
```

**Result:** Six successful logons are present. One is a `j.smith` logon from `198.51.100.23` using `UNKNOWN-DEVICE` at 02:43 UTC. Later successful logons use internal source addresses and named workstations.

![Successful logons overview](../screenshots/04-successful-logons-overview.webp)

**Analyst note:** A successful logon following repeated failures from an unfamiliar source/device is a significant anomaly. It supports investigating a suspected account compromise, but does not independently identify the person behind the activity.

## 5. Add event descriptions for context

**Question:** Do the event descriptions add useful context to the successful logons?

```spl
index=northstar event_id=4624
| table timestamp_utc event_id username source_ip workstation host description
| sort 0 timestamp_utc
```

![Successful logons with event descriptions](../screenshots/05-successful-logons-with-descriptions.webp)

**Analyst note:** The description field helps distinguish the simulated unfamiliar successful logon from ordinary internal interactive logons. It should be interpreted alongside the other fields, not in isolation.

## 6. Investigate Finance resource access

**Question:** Did the account access a network share or a specific object after the unusual sign-in?

```spl
index=northstar (event_id=5140 OR event_id=4663)
| table timestamp_utc event_id username source_ip host description object_name
| sort 0 timestamp_utc
```

**Result:** At 02:46 UTC, event 5140 records access to `\\NS-FS01\Finance`. At 02:48 UTC, event 4663 references `D:\Shares\Finance\Payroll-Q4.xlsx`.

![Finance share and payroll object access](../screenshots/06-finance-share-and-file-access.webp)

**Analyst note:** These records raise concern about potential access to sensitive payroll information. They do not prove the spreadsheet was downloaded, copied, read in full or sent outside the organisation. Further file-server and network evidence would be needed.

## 7. Build an account activity timeline

**Question:** How do the failed logons, successful logon and resource-access events fit together chronologically?

```spl
index=northstar username="j.smith"
| sort 0 timestamp_utc
| table timestamp_utc event_id source_ip workstation description object_name
```

![j.smith activity timeline](../screenshots/07-j-smith-timeline.webp)

![j.smith activity timeline – later events](../screenshots/08-j-smith-timeline-detail.webp)

**Analyst note:** The sequence shows repeated failed logons, a successful logon from the unfamiliar source/device and then Finance resource-access events. The later internal sign-ins are also visible in the account history.

## 8. Compare successful logons by account and device

**Question:** Which source and workstation combinations appear in the successful logon records?

```spl
index=northstar event_id=4624
| stats count by username source_ip workstation
| sort - count
```

![Successful logons grouped by account and device](../screenshots/09-successful-logons-by-device.webp)

**Analyst note:** This comparison makes the unfamiliar `UNKNOWN-DEVICE` combination stand out against the internal workstation records.

## 9. Focus on j.smith successful logons

**Question:** Is the unfamiliar sign-in the only successful logon for this account, or are there later successful logons from the same source?

```spl
index=northstar username="j.smith" event_id=4624
| table timestamp_utc username source_ip workstation host
| sort 0 timestamp_utc
```

![j.smith successful logons](../screenshots/10-j-smith-successful-logons.webp)

**Result:** Three successful logons for `j.smith` are shown: one from `198.51.100.23` / `UNKNOWN-DEVICE` at 02:43 UTC, followed by two from `10.20.4.18` / `NS-WS014`.

**Analyst note:** No later successful logon from the simulated source appears in this dataset. This does not prove that active sessions or tokens were revoked, or that access could not continue through another route.

## Overall assessment

The investigation supports a **High provisional severity** for suspected account compromise and potential access to sensitive Finance information. The appropriate next step in a real environment would be escalation to the incident lead / Level 2, preservation of relevant evidence, validation of the sign-in with the account owner and identity-provider records, and authorised containment if compromise is credible.

### What this dataset does not establish

- The identity of the person or system behind the activity.
- The passwords attempted or the precise authentication attack technique.
- Whether MFA was bypassed or authentication methods were changed.
- Whether the payroll spreadsheet was copied, downloaded or exfiltrated.
- Whether active sessions or tokens remained valid after the recorded events.
- Whether other logs or activity exist outside this 35-event dataset.

### Important simulated indicator note

`198.51.100.23` is an address in TEST-NET-2, reserved for documentation and examples. It is used as a simulated suspicious source in this exercise. It is not a real malicious IP and must not be used as a real-world block recommendation.

## Further evidence to request in a real investigation

- Identity-provider sign-in logs, MFA events, session and token activity.
- Endpoint detection and response telemetry from the unfamiliar device.
- Detailed file-server auditing for the Finance share and payroll spreadsheet.
- Firewall, VPN, proxy, DNS and network-flow records.
- Cloud audit logs, email activity and removable-media telemetry where relevant.
- Account permissions, group membership and security-setting changes.

For the written assessment and timeline, see [Investigation Findings](investigation-findings.md) and [Incident Timeline](incident-timeline.md). The full SPL reference is in [Splunk Queries](splunk-queries.md).
