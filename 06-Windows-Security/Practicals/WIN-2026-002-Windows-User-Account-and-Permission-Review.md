# WIN-2026-002 — Windows User Account and Permission Review

## Type
Read-only account and group inspection.

## Objectives
Review visible account type, local groups and selected built-in account states.

## Tools
Windows Settings, `netplwiz`, Local Users and Groups (`lusrmgr.msc`).

## Evidence recorded
- Windows account type displayed as Administrator.
- `netplwiz` displayed one user account in that view.
- Local groups Administrators, Users and Guests were visible.
- The personal account appeared in Administrators and was not listed in Users.
- Guests group contained the built-in Guest account; Guest was disabled.
- Built-in Administrator was listed and disabled.

## Analysis
Administrator membership provides broad privileges and is a least-privilege consideration. It is not proof of compromise. The `netplwiz` view is not a complete inventory of all built-in or system identities.

## Findings
The personal account had administrator privileges. The built-in Administrator and Guest accounts were disabled in the inspected view.

## Recommendations
Confirm whether administrative privileges are necessary for everyday use. Review all relevant accounts and group membership using approved administrative inventory procedures.

## Limitations
The inspection was limited to the visible local account and group interfaces. No domain identity or complete system-account inventory is claimed.

## Final report
Account and group configuration was inspected without changes. Administrator membership warrants a least-privilege review.

## Lessons learned
A privileged account is a risk consideration, not evidence of an incident.

## Completion checklist
- [x] Account type reviewed
- [x] Local groups inspected
- [x] Built-in account states recorded
- [x] No settings changed
