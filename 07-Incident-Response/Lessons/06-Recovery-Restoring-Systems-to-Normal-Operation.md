# Lesson 6: Recovery — Restoring Systems to Normal Operation

## 1. Lesson overview
Recovery is the process of returning affected systems and services to normal operation after the threat has been addressed and the organisation is satisfied that restoration can proceed.

Recovery is more than switching a system back on. It includes checks, controlled restoration, monitoring and approval.

## 2. Recovery objectives
Recovery aims to:
- Restore required business services.
- Protect the confidentiality, integrity and availability of systems and information.
- Confirm that remediation has been completed.
- Reduce the chance of the incident recurring.
- Monitor restored systems for signs of continuing problems.
- Communicate service status to relevant stakeholders.

## 3. Readiness checks
Before returning a system to service, the responsible team should establish that:
- The threat has been addressed.
- Known persistence has been investigated and handled.
- System integrity has been checked appropriately.
- Required security updates and controls are in place.
- Accounts and access have been reviewed where necessary.
- Data restoration, if required, is appropriate and validated.
- The authorised owner or incident lead has approved restoration.

The precise checks depend on the incident and the organisation's recovery plan.

## 4. Controlled restoration
A controlled recovery process may include:
1. Confirming the system is ready for restoration.
2. Obtaining the required approval.
3. Restoring from a trusted source or validated backup where needed.
4. Reconnecting or enabling services in a planned manner.
5. Checking that expected functions work.
6. Monitoring for renewed suspicious activity.
7. Recording the restoration and any outstanding concerns.

The sequence and responsibilities should follow the organisation's documented procedures.

## 5. Monitoring after recovery
A system that has returned to service should receive appropriate monitoring. Responders may watch for repeated alerts, unusual authentication activity, unexpected processes or other indicators relevant to the original incident.

If suspicious activity returns, the team should reassess the incident rather than assuming recovery remains successful.

## 6. Recovery in the IR-001 scenario
The simulation required the team to:
- Confirm system integrity.
- Check that updates and security controls were in place.
- Obtain recovery approval before reconnecting the workstation.
- Ensure that the environment had been checked after malware and persistence remediation.

This was a guided scenario, not an actual restoration of a finance workstation.

## 7. Business communication
Recovery affects system users and service owners. Communication should explain what service is available, whether any restrictions remain, what users should report and who owns follow-up actions. Avoid declaring that all risk has disappeared if monitoring or investigation remains ongoing.

## 8. SOC relevance
SOC analysts can monitor restored assets, compare new activity with the incident timeline, validate whether alerts recur and escalate concerns. They should record recovery-related observations and follow the incident lead's instructions.

## 9. Common misunderstandings
- **Recovery begins as soon as containment succeeds:** eradication and readiness checks may still be needed.
- **A system is safe because it starts normally:** operational availability does not prove security.
- **Backups are automatically trustworthy:** restoration sources need appropriate validation.
- **Monitoring can stop immediately after restoration:** post-recovery monitoring helps identify recurrence.
- **Recovery is only a technical task:** business owners and authorised decision-makers may need to approve service restoration.

## 10. Key takeaways
- Recovery restores systems in a controlled and approved manner.
- Verify integrity, controls and remediation before restoration.
- Monitor after systems return to service.
- Record approvals, checks, service status and outstanding risks.
