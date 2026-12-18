# Splunk Evidence Screenshots

These screenshots document the simulated investigation for **INC-001 – Suspected Account Compromise** at fictional Northstar Solutions.

The screenshots were captured in Splunk Search & Reporting against the training index `northstar`. All timestamps and events belong to the fictional dataset. The source address `198.51.100.23` is in the TEST-NET-2 documentation range and is not a real attacker IP.

## Evidence index

| Filename to use | Search purpose / explanation | What the result supports |
|---|---|---|
| `01-event-ingestion.webp` | `index=northstar | stats count` | Confirms 35 events were returned from the training index. |
| `02-event-id-breakdown.webp` | `index=northstar | stats count by event_id | sort - count` | Shows 27 failed logons (4625), six successful logons (4624), one object-access event (4663) and one share-access event (5140). |
| `03-failed-logons-by-account.webp` | `index=northstar event_id=4625 | stats count by username source_ip | sort - count` | Shows 18 failures for j.smith and three each for a.chen, m.patel and r.jones, all from the same simulated source. |
| `04-successful-logons-overview.webp` | `index=northstar event_id=4624 | table timestamp_utc username source_ip workstation host | sort 0 timestamp_utc` | Displays six successful logons in chronological order, including j.smith's unfamiliar source and UNKNOWN-DEVICE workstation. |
| `05-successful-logons-with-descriptions.webp` | Successful-logon search with event ID and description fields included. | Provides more context for the six successful logon records. |
| `06-finance-share-and-file-access.webp` | `index=northstar (event_id=5140 OR event_id=4663) | table timestamp_utc event_id username source_ip host description object_name | sort 0 timestamp_utc` | Correlates access to `\\NS-FS01\Finance` with an object-access event for `D:\Shares\Finance\Payroll-Q4.xlsx`. This does not, by itself, prove the file was copied or exfiltrated. |
| `07-j-smith-timeline.webp` | `index=northstar username="j.smith" | sort 0 timestamp_utc | table timestamp_utc event_id source_ip workstation description object_name` | Shows the sequence of j.smith's failed logons, successful logon and subsequent resource-access events. |
| `08-j-smith-timeline-detail.webp` | Scrolled view of the same j.smith timeline search. | Makes the later events in the sequence visible, including the successful logon and Finance resource access. |
| `09-successful-logons-by-device.webp` | `index=northstar event_id=4624 | stats count by username source_ip workstation | sort - count` | Compares successful logons by account, source address and workstation. |
| `10-j-smith-successful-logons.webp` | `index=northstar username="j.smith" event_id=4624 | table timestamp_utc username source_ip workstation host | sort 0 timestamp_utc` | Isolates j.smith's three successful logons: one from the unfamiliar source/device and two from the usual internal address and workstation. |

## Interpretation and limitations

- The 27 failed logons are consistent with an authentication attack pattern. The event data does not reveal the passwords attempted, so it is not enough to confirm password spraying.
- Only j.smith has a successful logon from the simulated unfamiliar source in this dataset.
- The 5140 and 4663 events show a Finance share access and an audited object-access attempt involving a payroll spreadsheet. The supplied fields do not establish that the file was downloaded, copied or exfiltrated.
- No later successful logon from the simulated source appears in this dataset. That does not prove that any active session or token was terminated, or that access could not continue by another method.
- `198.51.100.23` is a reserved documentation address (TEST-NET-2), not a real malicious IP. Do not treat it as a live threat indicator or recommend blocking it in a real environment.

## Adding the image files

Upload the ten original screenshot files into this folder using the filenames in the table above. Keep the original screenshots unaltered where possible; redact only genuine sensitive information if any is present. GitHub will display each image inline when linked from this README.
