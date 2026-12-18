# INC-001 – Splunk Investigation Queries

The following SPL searches were used against the simulated `northstar` index. Each query includes its purpose and the interpretation of the result.

## 1. Confirm event ingestion

```spl
index=northstar
| stats count
```

**Purpose:** Check that the dataset is searchable and establish the event count.  
**Observed result:** 35 events.

## 2. Event ID breakdown

```spl
index=northstar
| stats count by event_id
| sort - count
```

**Purpose:** Understand which Windows Security event types are present.  
**Observed result:** 27 failed logons (4625), six successful logons (4624), one object-access event (4663) and one network-share access event (5140).

## 3. Failed logons grouped by account and source

```spl
index=northstar event_id=4625
| stats count by username source_ip
| sort - count
```

**Purpose:** Identify accounts receiving failed authentication attempts and correlate them with source addresses.  
**Observed result:** 18 failures for `j.smith` and three each for `a.chen`, `m.patel` and `r.jones`, all from the same simulated source.

## 4. Review all successful logons

```spl
index=northstar event_id=4624
| table timestamp_utc username source_ip workstation host
| sort 0 timestamp_utc
```

**Purpose:** Compare successful sign-ins by time, account, source and workstation.  
**Observed result:** A successful `j.smith` sign-in from `198.51.100.23` using `UNKNOWN-DEVICE` at 02:43 UTC, followed later by internal sign-ins.

## 5. Include event descriptions

```spl
index=northstar event_id=4624
| table timestamp_utc event_id username source_ip workstation host description
| sort 0 timestamp_utc
```

**Purpose:** Add event descriptions to the successful-logon review to aid interpretation.

## 6. Correlate network-share and object-access events

```spl
index=northstar (event_id=5140 OR event_id=4663)
| table timestamp_utc event_id username source_ip host description object_name
| sort 0 timestamp_utc
```

**Purpose:** Identify recorded network-share and object-access activity.  
**Observed result:** Finance share access at 02:46 UTC and an object-access event involving `D:\Shares\Finance\Payroll-Q4.xlsx` at 02:48 UTC.

## 7. Build a timeline for j.smith

```spl
index=northstar username="j.smith"
| sort 0 timestamp_utc
| table timestamp_utc event_id source_ip workstation description object_name
```

**Purpose:** Review the sequence of failed logons, successful logon and resource-access events for the account of interest.

## 8. Compare successful logons by account, source and workstation

```spl
index=northstar event_id=4624
| stats count by username source_ip workstation
| sort - count
```

**Purpose:** Identify unusual source/workstation combinations among successful logons.

## 9. Focus on successful logons for j.smith

```spl
index=northstar username="j.smith" event_id=4624
| table timestamp_utc username source_ip workstation host
| sort 0 timestamp_utc
```

**Purpose:** Check the successful sign-in history for the account under investigation and compare the unfamiliar device with the later internal workstation.

## Analyst notes

- The dataset contains 35 simulated events; results should not be interpreted as live telemetry.
- `198.51.100.23` is a TEST-NET-2 documentation address, not a real malicious IP.
- A 4663 event does not by itself prove a file was downloaded or exfiltrated.
- The absence of later successful logons from the simulated source does not prove active sessions or tokens were terminated.
- For a real investigation, correlate SIEM results with identity-provider, EDR, file-server, firewall, proxy, VPN and cloud audit records.
