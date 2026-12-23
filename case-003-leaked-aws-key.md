# Case 003: Leaked AWS Access Key

*Simulated case for practice. All names, IPs, and logs are made up.*

**Verdict:** True positive

**Severity:** High

## Summary
At 13:02, Tony uploaded code to a public GitHub repository. Tony's access key was likely leaked when he uploaded the code, because at 13:06 it was used from an IP address he does not use (203.0.113.77).

The access key was used to get into the AWS account. The attacker listed the storage buckets, made a backup admin user account, and launched 20 servers in an unused region.

## Evidence
- 13:02: Code uploaded to a public repo
- 13:06: Tony's key used from 203.0.113.77, an IP he has never used
- 13:07: Storage buckets listed
- 13:08: New user `support-admin` created
- 13:10: 20 large servers launched in an unused region

## Suspected Motive
I suspect the 20 servers could be used for crypto mining. The unused region may have been chosen to keep them hidden.

## Response
1. Disable Tony's access key
2. Disable `support-admin`
3. Isolate the 20 servers
4. Check whether any files were opened, downloaded, or changed
5. Give Tony a new key
6. Talk with Tony about what happened and how to prevent it

## Open Questions
- Were any company files opened or downloaded? This log does not show it either way.
- Was anyone else's access affected?
