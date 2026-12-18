# Splunk Evidence Screenshots

These are the original screenshots captured during the simulated investigation for **INC-001 – Suspected Account Compromise** at fictional Northstar Solutions.

All screenshots are from the Splunk Search & Reporting training index `northstar`. The dataset contains 35 simulated Windows Security events.

## Annotated walkthrough

For the investigation narrative, SPL queries, screenshot previews and analyst explanations, see the [Splunk Evidence Walkthrough](../incident-investigation/evidence-walkthrough.md).

## Screenshot index

| Screenshot | Investigation purpose |
|---|---|
| `01-event-ingestion.webp` | Confirms 35 events are searchable in the training index. |
| `02-event-id-breakdown.webp` | Breaks down the 27 failed logons, six successful logons, one object-access event and one share-access event. |
| `03-failed-logons-by-account.webp` | Shows failed logons grouped by account and simulated source address. |
| `04-successful-logons-overview.webp` | Displays successful logons chronologically, including the unfamiliar source and workstation for `j.smith`. |
| `05-successful-logons-with-descriptions.webp` | Adds event descriptions to the successful-logon results. |
| `06-finance-share-and-file-access.webp` | Shows the Finance share and payroll spreadsheet object-access events. |
| `07-j-smith-timeline.webp` | Shows the account activity timeline. |
| `08-j-smith-timeline-detail.webp` | Additional view of the account timeline, including later events. |
| `09-successful-logons-by-device.webp` | Compares successful logons by account, source and workstation. |
| `10-j-smith-successful-logons.webp` | Isolates the successful logons for the account under investigation. |

## Interpretation and limitations

- The 27 failed logons are consistent with suspicious authentication activity. The event data does not reveal the passwords attempted, so it is not enough to confirm password spraying.
- Only `j.smith` has a successful logon from the simulated unfamiliar source in this dataset.
- The 5140 and 4663 events show Finance share access and an audited object-access event involving a payroll spreadsheet. They do not prove that the file was copied or exfiltrated.
- No later successful logon from the simulated source appears in this dataset. This does not prove that active sessions or tokens were terminated.
- `198.51.100.23` is in the TEST-NET-2 documentation range. It is not a real malicious IP and must not be treated as a live threat indicator or recommended for real-world blocking.

The ZIP archive is retained as a convenient copy of the screenshot set. The individual image files above are the versions embedded in the evidence walkthrough.
