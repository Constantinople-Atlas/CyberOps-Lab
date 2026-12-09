# WIN-2026-006 — Windows Event Log Investigation

## Type
Read-only event log investigation.

## Objectives
Locate main Windows logs, identify selected authentication events and review a system error.

## Tools
Event Viewer.

## Evidence recorded
- Located Application, Security, Setup, System and Forwarded Events logs.
- Security log contained Event ID 4624 (successful logon).
- Security log contained Event ID 4647 (user-initiated logoff).
- Event ID 4625 (failed logon) was not confirmed during the inspection.
- A 4624 event with Logon Type 2 represented a local interactive sign-in.
- System log contained Error, Warning and Information event levels.
- DistributedCOM Event ID 10001 displayed: "Unable to start a DCOM server."

## Analysis
The 4624 and 4647 records show that successful logon and user-initiated logoff events were present. No failed-logon finding is claimed because 4625 was not confirmed. DistributedCOM 10001 is a system/application component error requiring context; it is not automatically a security incident.

## Findings
Windows event logs were accessible and contained authentication and system events. The available evidence does not establish unauthorised access or compromise.

## Recommendations
For a specific incident, preserve the relevant event details and correlate host, account, timestamps, logon type, process and related events. Verify audit policy and retention before drawing conclusions.

## Limitations
This was a limited manual review, not a complete export or timeline analysis. No claim is made that every relevant event was present.

## Final report
The main Windows logs were located and selected events were interpreted. No settings were changed.

## Lessons learned
Event IDs require context. A system error is not automatically an attack, and absence of an observed event is not proof that activity never occurred.

## Completion checklist
- [x] Main log categories located
- [x] 4624 and 4647 recorded
- [x] 4625 not claimed
- [x] DistributedCOM 10001 contextualised
