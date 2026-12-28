Case 004: Business Email Compromise
## Simulated case for practice. All names, IPs, and logs are made up.

## Verdict: True positive

## Severity: High

## Summary
- An alert came at 1042. There was a spam email (company spelled wrong) with a link to verify the account at 851. 
- dwalsh clicked the link, which presumably granted the 904 access from the unknow device 198.51.100.140 ip address. 
- The attacker is suspected to have successfully accessed dwalsh's account and sent the emails to the finance manager asking them to send payments to a new bank account. 
- At 933 tbrooks clicked the same link. 
- The hacker also made a new rule to move any emails with the words "payment" or "bank" to a special folder they created.

## Evidence
- 8:51 phishing email from support@c0mpany-help.example recieved
- 8:58 dwalsh clicked link in email
- 9:04 successful access from unknown device 198.51.100.140 ip address
- 9:11 new rule added to mailbox by 198.51.100.140 to move specific messages to RSS Feeds folder
- 9:26 email sent to kortiz to send payment to new account created by 198.51.100.140
- 10:05 kortiz responded that they will send payment at noon

## Response
- Call kortiz to cancel payment
- Reset the login and sign out of all sessions for dwalsh and tbrooks
- Remove new email rule but leave the RSS Feeds folder for evidence
- Remove phishing emails from inboxes
- Escalate

## Open Questions
- Did anyone else receive or open the same email?
- Did tbrooks clicking the link cause any other emails to be sent out
