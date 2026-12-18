# Splunk Evidence Screenshots

This folder is intended to contain the screenshots captured during the INC-001 investigation in Splunk.

Add the original screenshot files here and use descriptive filenames. The captions below describe the evidence to look for; only include a screenshot where the actual image supports that caption.

| Suggested filename | Caption / explanation |
|---|---|
| `01-event-ingestion.png` | Confirms that 35 events were successfully returned from the `northstar` index. |
| `02-event-id-breakdown.png` | Shows the event distribution: 27 failed logons, six successful logons, one object-access event and one share-access event. |
| `03-failed-logons-by-account.png` | Groups failed logons by username and source IP, identifying four accounts targeted from the same simulated source. |
| `04-successful-logons-overview.png` | Displays successful logons in chronological order, including the unfamiliar source and workstation for `j.smith`. |
| `05-successful-logons-with-descriptions.png` | Adds event descriptions to help distinguish the successful logon records. |
| `06-finance-share-and-file-access.png` | Correlates the Finance share event (5140) with the payroll spreadsheet object-access event (4663). |
| `07-j-smith-timeline.png` | Shows the account's sequence of authentication and resource-access events. |
| `08-successful-logons-by-device.png` | Compares successful logons by account, source address and workstation. |
| `09-j-smith-successful-logons.png` | Focuses on successful logons for the account under investigation. |

All screenshots are evidence from a fictional training scenario. Remove or redact any real personal information, access tokens, credentials or unrelated sensitive details before publishing.
