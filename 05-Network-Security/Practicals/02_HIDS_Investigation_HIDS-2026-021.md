# Practical: HIDS Investigation — HIDS-2026-021

## Exercise type

Simulated host-based intrusion detection investigation. All system names, accounts, and events are training data.

## Objective

Investigate an unexpected change to a sensitive Linux configuration file, assess the account and process context, and prepare an evidence-based escalation summary.

## Scenario

A HIDS generated high-severity alert `HIDS-2026-021` for `Linux-Server-02`. The alert reported an unexpected modification to:

```text
/etc/ssh/sshd_config
```

The file permissions remained `600`. The reviewed configuration showed:
- `PermitRootLogin` changed from `no` to `yes`.
- `PasswordAuthentication` changed from `no` to `yes`.

No approved change request or maintenance activity was recorded.

## Investigation and evidence

### 1. Assess the configuration change

The changes weakened SSH access restrictions by enabling root login and password authentication in the reviewed configuration.

### 2. Check change-management context

No approved change request or maintenance window was identified.

### 3. Review audit information

The audit record associated the modification with the `service-backup` account and an unknown maintenance process.

### 4. Check account purpose

The account inventory described `service-backup` as an account intended for automated backup operations. SSH configuration changes were not part of its normal documented responsibility.

## Analyst assessment

The configuration change was unexpected and security-relevant. The account and process context require further investigation. The available evidence does not conclusively identify who initiated the change or establish whether the server was compromised.

## Final report

**Alert:** HIDS-2026-021  
**Asset:** Linux-Server-02  
**Assessment:** Suspicious modification of SSH security settings.

The HIDS reported an unexpected modification to `/etc/ssh/sshd_config`. The reviewed settings changed `PermitRootLogin` from `no` to `yes` and `PasswordAuthentication` from `no` to `yes`. No approved change request or maintenance activity was identified. Audit information associated the modification with the `service-backup` account and an unknown maintenance process, although the account's documented purpose is automated backup operations. The evidence establishes an unexpected security-relevant configuration change, but does not conclusively identify the person or process responsible or prove compromise. The event was documented and escalated for further investigation.

## Lessons learned

- File-integrity alerts can identify important configuration changes.
- A file's permissions do not establish whether its contents are secure.
- Account purpose and process context are important parts of an investigation.
- An unexpected change is a finding; the actor and cause may remain unknown.
- Preserve logs and follow authorised incident procedures.

## Completion checklist

- [x] Reviewed the HIDS alert.
- [x] Identified the changed configuration settings.
- [x] Checked change-management records.
- [x] Reviewed audit and account context.
- [x] Separated confirmed findings from unknowns.
- [x] Prepared an escalation summary.
