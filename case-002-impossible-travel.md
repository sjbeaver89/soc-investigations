# Case 002: Impossible Travel Login

*Simulated case for practice. All names and logs are made up.*

**Verdict:** False positive

**Severity:** Low

## Summary
An alert showed kpatel logging in from Virginia at 09:00 and from Germany at 09:20. Nobody can travel that far in 20 minutes, so it was either a VPN or a stolen account. The German IP address belonged to the company VPN, and kpatel confirmed both logins.

## Evidence
- 09:00: Successful login from Virginia on KPATEL-LAPTOP, MFA passed
- 09:20: Successful login from Germany on KPATEL-LAPTOP, MFA passed
- Both logins came from the same device, which pointed toward a VPN

## What I considered
- **VPN:** the company VPN can make a login appear to come from another country
- **Stolen account:** someone could have taken the login and changed the MFA. Passing MFA doesn't always mean it's safe.

## How to confirm it
1. Check whether the German IP belongs to the company VPN
2. Look for recent changes to the MFA settings
3. Call the user at a known number instead of emailing
4. Review what the account did after 09:20

## If it had been real
End all sessions, reset the password and MFA, and investigate what the account accessed.
