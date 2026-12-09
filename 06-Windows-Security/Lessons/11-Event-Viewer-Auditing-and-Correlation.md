# Event Viewer, Auditing and Event Correlation

## Learning objectives
- Navigate the main Windows Event Viewer logs.
- Recognise selected event IDs.
- Explain auditing prerequisites and correlation limits.

## Main Windows logs
- Application
- Security
- Setup
- System
- Forwarded Events

Event Viewer displays events from Windows and applications. Event severity labels such as Error, Warning and Information describe event level, not necessarily security severity.

## Selected event IDs
- 4624: successful logon.
- 4625: failed logon.
- 4647: user-initiated logoff.
- 4719: system audit policy changed.
- 4720: user account created.
- 4726: user account deleted.
- 4732 / 4733: member added to / removed from a security-enabled local group.
- 4739: domain policy changed.
- 4656: handle to an object requested (when object auditing applies).
- 4663: an attempt to access an audited object.
- 5136: directory service object modified in relevant environments.

## Auditing prerequisites and limits
Not all activity is automatically logged. Relevant audit policy must be enabled, and object-level auditing may need to be configured on the target resource. Log retention, permissions, platform role and configuration affect what is available. Event 4663 indicates access to an audited object; it does not, by itself, prove that file contents changed.

## Practical record
WIN-2026-006:
- Main log categories were located.
- Security log showed 4624 and 4647.
- 4625 was not confirmed.
- A 4624 event with Logon Type 2 represented local interactive logon.
- System log contained DistributedCOM Event ID 10001, description "Unable to start a DCOM server."
- No changes were made.

## Correlation
Correlate host, account, event ID, timestamp, object path and surrounding events. Use time synchronisation and note time zone. A single event rarely establishes a complete incident narrative.

## Knowledge check
1. Name three main Windows logs.
2. What does 4719 record?
3. What does 4663 indicate?
4. Does 4663 prove file contents changed?
5. Why might a file change not appear in the Security log?

## Answer key
1. Examples: Application, Security, System, Setup, Forwarded Events.
2. System audit policy changed.
3. An attempt to access an audited object.
4. No.
5. Required audit policy or object auditing may not have been enabled, or logs may be unavailable/overwritten.

## Completion record
- Enhancement knowledge check: 5/5.
