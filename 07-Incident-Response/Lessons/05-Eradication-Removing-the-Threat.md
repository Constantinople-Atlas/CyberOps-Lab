# Lesson 5: Eradication — Removing the Threat

## 1. Lesson overview
Eradication is the stage in which the organisation removes the threat responsible for an incident and addresses the conditions that allowed it to remain or return.

Containment reduces immediate impact. Eradication works toward removing the underlying threat so that recovery can take place with reduced risk.

## 2. Eradication objectives
Depending on the incident, eradication may involve:
- Removing confirmed malicious software.
- Addressing unauthorised persistence.
- Correcting exploited weaknesses.
- Removing unauthorised access.
- Reviewing affected accounts and credentials.
- Checking related systems for evidence of the same threat.
- Verifying that remediation has been effective.

The exact work depends on the incident findings and must be performed by authorised personnel using approved procedures.

## 3. Understand the cause before remediation
Responders should establish what is known about:
- The affected assets and accounts.
- The activity that triggered the response.
- The threat or unauthorised change identified.
- How the threat may remain active.
- Whether other systems may be affected.
- What weakness or control gap needs correction.

If the cause is not understood, removing one visible symptom may leave the organisation exposed to recurrence.

## 4. Persistence
Persistence refers to a mechanism that allows unwanted activity or a threat to continue or return after a restart, logoff or other interruption.

The IR-001 simulation included an unauthorised scheduled task capable of re-executing a malicious script. The learning point is that responders must consider whether a threat has a mechanism that could cause it to return, rather than assuming that removing one visible file or process is sufficient.

## 5. Eradication in the IR-001 scenario
The guided simulation stated that:
- Malware was confirmed as the cause of suspicious PowerShell activity.
- An unauthorised scheduled task was identified.
- The task could re-execute the malicious script.
- The response needed to address the malware and investigate persistence.
- The team needed to verify that the environment was clean before recovery.

These details belong to the simulated scenario. No real malware was executed or analysed, and no real scheduled task was examined.

## 6. Verification
After remediation, authorised responders should verify that:
- The identified threat has been addressed.
- Known persistence has been removed or neutralised.
- Relevant security checks do not show the same unresolved activity.
- Related systems have been considered.
- Required weaknesses or configuration issues have been corrected.
- The incident lead has enough information to approve the next stage.

Verification should be based on documented checks, not an assumption that the problem is solved.

## 7. SOC relevance
SOC analysts can support eradication by maintaining the incident timeline, correlating related alerts, identifying other potentially affected assets and monitoring for recurrence. Remediation itself may be assigned to endpoint, infrastructure or specialist response teams.

## 8. Common misunderstandings
- **Deleting one suspicious item completes eradication:** persistence and related weaknesses may remain.
- **Containment and eradication are interchangeable:** they have different objectives.
- **One affected device means only one device matters:** check for related activity.
- **A system is clean because an alert stopped:** verify using appropriate checks.
- **Remediation needs no record:** document actions, approvals and verification.

## 9. Key takeaways
- Eradication removes the threat and addresses how it could remain or return.
- Investigate persistence and related systems.
- Verify remediation before recovery.
- Keep the difference between simulated findings and real observations clear.
