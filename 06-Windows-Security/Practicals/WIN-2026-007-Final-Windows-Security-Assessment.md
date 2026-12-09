# WIN-2026-007 — Final Windows Security Assessment

## Assessment type
Evidence-based consolidation of previously completed read-only Windows security inspections.

## Scope
This assessment consolidates evidence from WIN-2026-001 through WIN-2026-006, the previously completed Windows Defender Firewall inspection, and the user's final assessment classifications. It does not repeat those inspections.

## Executive summary
Several security protections appeared active during inspection. However, patch compliance and some configuration choices require follow-up. The available evidence does not confirm malware infection, unauthorised access or a successful attack.

**Overall assessment:** Further verification and configuration review are recommended. This is not a confirmed compromise finding.

## Evidence and findings

### 1. Accounts and privileges
Evidence:
- Personal account displayed as Administrator and appeared in the Administrators group.
- Built-in Administrator and Guest accounts were disabled.
- `netplwiz` displayed one account in that view.

Assessment:
- Administrator membership warrants least-privilege review.
- The view does not establish that no other local, built-in or system accounts exist.
- No compromise is inferred.

### 2. User Account Control
Evidence:
- Default notification level observed.
- "Never notify" was not selected.

Assessment:
- The observed setting is a normal baseline indicator.
- This limited inspection does not establish the state of every UAC-related policy.

### 3. Endpoint protection
Evidence:
- 360 Total Security appeared as the active antivirus provider and On.
- Microsoft Defender Antivirus appeared turned off.
- Windows Security displayed "No actions needed".
- 360 Total Security dashboard displayed Enabled.
- The computer was offline; current security intelligence freshness was not verified.

Assessment:
- Protection appeared active at the time of inspection.
- Offline status leaves update freshness unverified.
- Defender being off alongside a third-party provider is not, by itself, evidence of compromise.

### 4. Firewall
Evidence from the earlier Windows Defender Firewall inspection:
- AnyDesk rule: Action Allow.
- Protocol: UDP.
- Profile: Domain.
- Remote address scope: Any IP address.

Assessment:
- The rule has a broad remote-address scope and should be checked against the intended use and organisational policy.
- The rule does not prove that an AnyDesk session occurred or that the rule was abused.

### 5. Windows Update and servicing
Evidence:
- Windows 10 version 22H2 displayed.
- Windows Update displayed "You're up to date".
- The device was offline during inspection.
- Most recent successfully installed Quality Update date displayed as 22/01/2024.
- A previous feature-update attempt was shown as failed.

Assessment:
- Potential patch-compliance concern requiring verification.
- Windows 10 version 22H2 reached ordinary end of support on 14 October 2025. For this December 2026 assessment, verify ESU enrolment/coverage or migration to another supported servicing arrangement.
- The evidence does not identify a specific missing patch or prove a specific vulnerability.

### 6. Event logs
Evidence:
- Application, Security, Setup, System and Forwarded Events logs were located.
- Security log contained 4624 and 4647.
- Event ID 4625 was not confirmed.
- System log contained DistributedCOM Event ID 10001: "Unable to start a DCOM server."

Assessment:
- The observed DistributedCOM event is a system/application error requiring context, not automatically a security incident.
- No unauthorised access is established by the recorded events.

### 7. File system
Evidence:
- Common Windows, user, application and AppData directories were inspected.
- No suspicious file was reported during this directory exploration.

Assessment:
- Directory exploration is not a malware scan or complete file inventory.

## Risk and priority summary
1. **High-priority verification:** Establish whether Windows 10 22H2 has ESU coverage or has been migrated to a supported servicing arrangement; verify current update status online.
2. **Configuration review:** Confirm whether the AnyDesk UDP allow rule and Any remote-address scope are required and approved.
3. **Least-privilege review:** Determine whether the personal account needs administrator membership for everyday use.
4. **Protection-health verification:** When online, verify third-party antivirus update freshness and health.
5. **Monitoring improvement:** Confirm audit policy and log retention meet the monitoring requirements.

These are follow-up priorities, not proof that an incident occurred.

## Limitations and unknowns
- Device was offline during endpoint protection and update checks.
- ESU enrolment/coverage was not verified.
- No full endpoint scan result or security-provider log export was collected.
- Firewall rule configuration does not establish actual network sessions.
- Event Viewer inspection was limited; absence of an observed event does not prove that activity never occurred.
- No full account inventory or domain review was performed.
- No evidence collected in this assessment confirms compromise.

## Final SOC conclusion
The evidence supports a finding of **security controls observed with outstanding verification and configuration-review items**. The most significant unresolved issue is whether the Windows 10 22H2 device has a supported security servicing arrangement in December 2026. The AnyDesk firewall rule's broad remote-address scope and the personal account's administrator membership also warrant review. No confirmed malware infection or unauthorised access is established by the collected evidence.

## Recommended next steps
- Verify Windows edition/build, current updates and ESU coverage or supported migration.
- Review AnyDesk business need, rule scope and approval with the device owner or administrator.
- Assess whether a standard everyday account is practical.
- Verify endpoint protection update freshness when online.
- Review audit policy and retention before any future file/account monitoring exercise.

## Assessment knowledge check record
- Antivirus classification: B, correct.
- Firewall classification: B, correct.
- Windows Update classification: B, correct.
- DistributedCOM classification: B, correct.
- Administrator privilege classification: B, correct.
- Overall assessment: C, correct.

## Completion status
- [x] Existing practical evidence consolidated
- [x] Findings classified
- [x] Limitations recorded
- [x] No unsupported compromise claim
- [x] Follow-up recommendations documented
