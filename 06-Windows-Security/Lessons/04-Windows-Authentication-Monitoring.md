# Windows Authentication Monitoring

## Learning objectives
- Explain Windows sign-in monitoring.
- Recognise selected Security log event IDs.
- Interpret logon context without overclaiming.

## Selected event IDs
- **4624:** successful logon.
- **4625:** failed logon.
- **4647:** user-initiated logoff.
- **4720:** user account created.
- **4726:** user account deleted.
- **4732:** member added to a security-enabled local group.
- **4733:** member removed from a security-enabled local group.

Event meanings and availability depend on the event source and environment. Review full event details rather than relying only on the ID.

## Logon type
A 4624 event includes a logon type. Type 2 generally indicates an interactive sign-in at the local computer. Other types describe different logon contexts. Interpret them with account, host, source and time information.

## Correlation
A single successful logon may be normal. A sequence involving failed logons, a successful logon, new privilege membership and unexpected file activity may deserve closer review. Correlation strengthens context but does not automatically prove malicious intent.

## Practical record
WIN-2026-006:
- Security log showed Event ID 4624 (successful logon).
- Security log showed Event ID 4647 (user-initiated logoff).
- Event ID 4625 was not confirmed during the inspection.
- A 4624 event with Logon Type 2 was interpreted as a local interactive sign-in.
- No unobserved failed-logon activity is claimed in this report.

## Common mistakes
- Reporting failed logons when 4625 was not actually observed.
- Treating every successful logon as suspicious.
- Ignoring the account, host, logon type and timestamp.

## Knowledge check
1. What does 4624 indicate?
2. What does 4625 indicate?
3. What does 4647 indicate?
4. What does Logon Type 2 generally represent?
5. Why should authentication events be correlated?

## Answer key
1. Successful logon.
2. Failed logon.
3. User-initiated logoff.
4. Local interactive sign-in.
5. To understand sequence and context rather than judging an isolated event.

## Completion record
- Recorded knowledge check: 5/5.
