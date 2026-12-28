# Case 001: Malicious Invoice Attachment

*Simulated case for practice. All names, IPs, and logs are made up.*

**Verdict:** True positive

**Severity:** High

## Summary
On Friday, rgomez opened an email attachment that looked like an invoice. Excel then started PowerShell, which downloaded a program called `svchelper.exe`. A scheduled task was created to run it every day at 03:00. On Monday at 03:00, the program ran and PC-14 began contacting an outside address every 60 seconds.

## Evidence
- Fri 16:42: rgomez opened `Invoice_8841.xlsm` from an email
- Fri 16:43: Excel started PowerShell, which downloaded `svchelper.exe` from 203.0.113.99
- Fri 16:44: Scheduled task created to run it daily at 03:00
- Mon 03:00: Program ran, and PC-14 began contacting 203.0.113.99 every 60 seconds while the office was empty

## MITRE ATT&CK
| What happened | Technique | ID |
|---|---|---|
| Fake invoice sent by email | Spearphishing Attachment | T1566.001 |
| rgomez opened the file | Malicious File | T1204.002 |
| Excel started PowerShell | PowerShell | T1059.001 |
| PowerShell downloaded the program | Ingress Tool Transfer | T1105 |
| Set to run daily at 03:00 | Scheduled Task | T1053.005 |

## Response
1. Isolate PC-14, but leave it powered on
2. Save evidence
3. Block 203.0.113.99 and look for other computers contacting it
4. Remove the same email from other inboxes
5. Reset rgomez's password from a clean computer
6. Wipe and rebuild PC-14

## Open Questions
- Why is there no activity on Saturday or Sunday?
- Did anyone else receive or open the same email?
