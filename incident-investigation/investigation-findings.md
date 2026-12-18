# INC-001 – Investigation Findings

## Executive summary

A review of 35 simulated Windows Security events identified repeated failed authentication attempts against four accounts from one simulated source address. The `j.smith` account had the highest number of failures and was subsequently recorded as successfully logging on from that same source using an unfamiliar workstation label. Shortly afterwards, events under that account referenced the Finance network share and a payroll spreadsheet.

The evidence supports treating the activity as a **suspected account compromise with potential access to sensitive information**. It does not prove data theft or identify an attacker.

## Confirmed observations in the dataset

| Observation | Evidence | Result |
|---|---|---|
| Events ingested | `index=northstar | stats count` | 35 events |
| Event type breakdown | `stats count by event_id` | 27 × 4625; 6 × 4624; 1 × 4663; 1 × 5140 |
| Failed authentication | `stats count by username source_ip` | 18 for `j.smith`; 3 each for `a.chen`, `m.patel`, `r.jones` |
| Unusual successful logon | Event 4624 | `j.smith` from `198.51.100.23` and `UNKNOWN-DEVICE` at 02:43 UTC |
| Finance share access | Event 5140 | `\\NS-FS01\Finance` at 02:46 UTC |
| Payroll object access | Event 4663 | `D:\Shares\Finance\Payroll-Q4.xlsx` at 02:48 UTC |
| Subsequent successful logons | Event 4624 | Only `j.smith` has a successful logon from the simulated source; later successful logons shown are from internal address `10.20.4.18` and workstation `NS-WS014`. |

## Assessment

### Authentication activity

The volume and distribution of failed logons are suspicious. Eighteen failures against `j.smith` and three failures against each of three other accounts from one source may be consistent with credential guessing or another multi-account authentication attack. The available fields do not show the passwords attempted, so the precise technique (including password spraying) cannot be confirmed.

The successful `j.smith` logon from the same source after repeated failures, with a workstation label of `UNKNOWN-DEVICE`, is the strongest indicator of possible account compromise in this dataset.

### Potential access to sensitive information

The 5140 event records access to the Finance network share. The 4663 event records an audited object-access action involving `Payroll-Q4.xlsx`. This makes potential exposure of payroll information a concern.

However, these records do not establish that the spreadsheet was downloaded, copied, read in full, transferred externally or exfiltrated. Further evidence is required before making those claims.

## Provisional severity

**High – provisional.** The combination of a suspected compromised account and recorded access to a potentially sensitive payroll resource warrants urgent escalation and investigation. Severity should be reassessed if additional evidence changes the scope or impact.

## Recommended response in a real environment

1. Escalate to Level 2 / the incident lead and preserve relevant identity, endpoint and file-server evidence.
2. Validate the unusual sign-in with the account owner and identity-provider telemetry.
3. If compromise is credible, disable or restrict the account through an authorised process, reset credentials and review MFA methods.
4. Revoke active sessions and refresh tokens; disabling an account alone may not terminate existing sessions.
5. Review group membership, privileged access, MFA registration changes, mailbox rules and other identity changes.
6. Investigate the endpoint associated with the unfamiliar sign-in and correlate EDR, firewall, VPN, proxy and cloud audit logs.
7. Review detailed file-server auditing and network telemetry to establish whether the payroll file was read, copied or transferred.
8. Preserve evidence, document decisions and refer any potential personal-data breach to the Data Protection Lead.

The address `198.51.100.23` is TEST-NET-2, reserved for documentation. It is a simulated indicator in this dataset and must not be treated as a real malicious address or blocked in a real environment based on this exercise.

## Evidence gaps / questions for follow-up

- Was the sign-in genuinely unauthorised? Can the user and identity provider corroborate it?
- Were MFA challenges, authentication methods or recovery details changed?
- Were active sessions or tokens created and are any still valid?
- What endpoint activity occurred on the unfamiliar device?
- What exact file operations were performed on the payroll spreadsheet?
- Was data copied to removable media, cloud storage or an external destination?
- Were other sensitive files accessed?
- Were there changes to permissions, persistence mechanisms or other accounts?
- Are there relevant events missing because of logging configuration or retention?

## Conclusion

The analyst should report a suspected account compromise and potential sensitive-data access, not confirmed data theft. The investigation demonstrates correlation of authentication and file-access events, timeline development, provisional severity assessment and clear documentation of uncertainty.
