# Windows Security Policies

## Learning objectives
- Understand the purpose of local and domain security policies.
- Explain how policies can affect accounts, passwords, auditing and system behaviour.
- Recognise why unauthorised policy changes matter.

## Policy overview
Windows policies define configuration requirements. Local policies apply to an individual computer; domain policies can be centrally managed in an organisation. Depending on configuration, policies may govern password requirements, account lockout, user rights, security options and audit settings.

## Policy changes as evidence
A policy change can be legitimate maintenance or an unauthorised attempt to weaken security. Analysts should establish:
- What setting changed?
- When did it change?
- Which account or management process performed the change?
- Was the change approved?
- Did related events or system behaviour occur?

Potentially relevant events include:
- **4719:** system audit policy changed.
- **4739:** domain policy changed.
- **5136:** directory service object modified (in relevant directory environments).

Event availability depends on Windows version, role, audit configuration and log retention.

## SOC workflow
1. Confirm the affected host and time window.
2. Identify the exact policy and before/after values where available.
3. Review the event details and account context.
4. Compare with change records or administrator activity.
5. Correlate related events.
6. Escalate unexplained or unauthorised changes.

## Common mistakes
- Treating every policy change as malicious.
- Assuming Windows logs every setting change by default.
- Confusing an event indicating a policy change with proof of the actor's intent.

## Knowledge check
1. What is the purpose of a security policy?
2. How does a local policy differ from a domain policy?
3. What does Event ID 4719 relate to?
4. Does a policy change automatically mean compromise?
5. Why should a policy change be checked against an approved change record?

## Answer key
1. To define and enforce security configuration requirements.
2. Local policy applies to one computer; domain policy can be centrally managed.
3. System audit policy changed.
4. No.
5. To distinguish authorised administration from unexplained or unauthorised change.

## Completion record
- Recorded knowledge check: 5/5.
