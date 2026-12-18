# INC-001 – Investigation Overview

## Scenario

Northstar Solutions is a fictional technology company of approximately 50 employees. This exercise simulates a suspected account compromise investigated by a Level 1 SOC analyst using Splunk.

**Incident reference:** INC-001  
**Working classification:** Suspected account compromise / suspicious authentication activity  
**Provisional severity:** High  
**Data source:** Simulated Windows Security events  
**Splunk index:** `northstar`  
**Event count:** 35

## Investigation objectives

- Confirm the dataset was ingested successfully.
- Identify authentication failures and determine which accounts were targeted.
- Review successful logons for unusual source addresses or devices.
- Correlate authentication activity with network-share and object-access events.
- Construct a timeline for the account of interest.
- Assess potential impact and identify evidence gaps.
- Recommend proportionate escalation and containment actions.

## Initial observations

The dataset contains 27 failed logons (4625), six successful logons (4624), one network-share access event (5140) and one object-access event (4663). All 27 failed logons originate from the same simulated source address and involve four user accounts. The account `j.smith` accounts for 18 failures; `a.chen`, `m.patel` and `r.jones` each account for three.

A successful logon for `j.smith` is then recorded from the same simulated source address using the workstation label `UNKNOWN-DEVICE`. Subsequent events under that account reference the Finance share and a payroll spreadsheet.

## Important interpretation limits

- The dataset is synthetic and is not evidence of a real-world attack.
- `198.51.100.23` is a reserved TEST-NET-2 documentation address, not a verified malicious IP.
- The event pattern is consistent with suspicious credential activity, but the exact technique and passwords used are unknown.
- A successful logon does not identify the person operating the account.
- The share and object-access events indicate recorded access activity; they do not establish that data was copied or exfiltrated.
- No evidence in this dataset establishes MFA bypass, persistence, token theft or the status of active sessions.
- The absence of further successful logons from the simulated source in this dataset does not prove that access ended.

## Analyst approach

The investigation follows a cautious evidence-led process: validate the event volume, group failures by account and source, inspect successful logons, correlate file-access events, then document the timeline and limitations. Findings should be escalated to Level 2 for deeper identity, endpoint, network and file-server investigation in a real environment.
