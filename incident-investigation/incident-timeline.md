# INC-001 – Incident Timeline

**All times below are UTC and all events are simulated.**

| Date/time (UTC) | Event | Account / source | Analyst interpretation |
|---|---|---|---|
| 17 Dec 2026, 02:10–02:27 | 18 failed logons (4625) | `j.smith` / `198.51.100.23` | Repeated authentication failures against one account. |
| 17 Dec 2026, 02:10–02:27 | 3 failed logons per account (4625) | `a.chen`, `m.patel`, `r.jones` / same source | Additional accounts targeted from the same simulated source. |
| 17 Dec 2026, 02:43 | Successful logon (4624) | `j.smith` / `198.51.100.23`, `UNKNOWN-DEVICE` | Significant anomaly following the failures; supports suspected account compromise. |
| 17 Dec 2026, 02:46 | Network-share access (5140) | `j.smith` / same source; `\\NS-FS01\Finance` | Finance share access recorded after the unusual logon. |
| 17 Dec 2026, 02:48 | Object-access event (4663) | `j.smith` / same source; `D:\Shares\Finance\Payroll-Q4.xlsx` | Audited object access attempt/action recorded for a payroll spreadsheet. |
| 17 Dec 2026, 08:51 | Successful logon (4624) | `j.smith` / `10.20.4.18`, `NS-WS014` | Subsequent internal logon from the usual workstation in the dataset. |
| 17 Dec 2026, 09:03 | Successful logon (4624) | `j.smith` / `10.20.4.18`, `NS-WS014` | Another internal successful logon recorded. |

## Timeline assessment

The sequence of repeated failures, an unfamiliar successful logon and later Finance resource access creates a credible suspected account-compromise scenario. The dataset contains no further successful logon from `198.51.100.23` after the 02:43 event. This is only an observation about the available records; it does not demonstrate that sessions or tokens were revoked or that the account was no longer accessible.

The dataset records no file download, transfer or exfiltration evidence. Additional file-server, endpoint, network, identity and cloud telemetry would be required to determine what happened to the payroll spreadsheet.
