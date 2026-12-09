# Investigating Policy Changes and File Modifications

## Learning objectives
- Identify Windows events that can support policy and file investigations.
- Understand prerequisites for file-system auditing.
- Distinguish an access event from proof of content modification.

## Useful event context
- **4719:** system audit policy changed.
- **4739:** domain policy changed.
- **5136:** directory service object modified.
- **4656:** handle to an object requested.
- **4663:** attempt to access an audited object.

These events are context-dependent. Their availability depends on Windows role, audit policy, object auditing and the environment.

## File activity monitoring
To record selected file activity, an authorised administrator generally needs to configure the relevant audit policy and auditing entries on the target folder. Events can then help identify an account, object and access type. This must be planned and tested because broad auditing can generate substantial logs.

A file access event is not necessarily proof that file contents changed. Stronger conclusions require appropriate event details and, where necessary, comparison of trusted file hashes or version records.

## Evidence-preserving workflow
1. Confirm authorisation and scope.
2. Record the folder, host, account and time window.
3. Review existing audit policy before changing anything.
4. If configuration is required, document the approved change and baseline.
5. Generate only controlled, benign test activity in an authorised environment.
6. Review relevant events and correlate account and timestamps.
7. Preserve logs and record limitations.
8. Restore temporary settings only under the approved procedure.

## Knowledge check
1. What does 4719 indicate?
2. What does 5136 relate to?
3. What does 4663 indicate?
4. Why must auditing be configured before activity if you want to record it?
5. Does an access event always prove file content changed?

## Answer key
1. System audit policy changed.
2. Directory service object modified.
3. An attempt to access an audited object.
4. Windows does not automatically record every possible action; the required auditing must be enabled.
5. No.

## Completion record
- Enhancement knowledge check: 5/5.
