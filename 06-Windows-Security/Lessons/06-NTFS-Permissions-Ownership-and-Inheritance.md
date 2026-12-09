# NTFS Permissions, Ownership and Inheritance

## Learning objectives
- Explain NTFS access permissions and ownership.
- Distinguish permissions from auditing.
- Understand inheritance and access-control entries.

## Core terms
- **NTFS:** Windows file system supporting detailed access control.
- **ACL:** access control list attached to an object.
- **DACL:** discretionary ACL describing which principals are allowed or denied access.
- **ACE:** an individual access-control entry within an ACL.
- **Owner:** security principal associated with control of an object's permissions.
- **Inheritance:** permissions passed from a parent folder to child objects.

Common permissions include Read, Write, Modify and Full control. Effective access can depend on the account, group memberships, explicit and inherited entries, deny entries and other security context.

## Permissions versus auditing
Permissions define what an account is allowed to do. Auditing records selected activity when the relevant audit policy and object auditing are configured. Having permission does not mean the action occurred; an audit event does not necessarily prove content was changed.

## Investigation approach
Record the path, owner, ACL entries, inheritance state and relevant account/group context. Compare with the intended access policy. Avoid changing permissions during evidence collection unless authorised.

## Knowledge check
1. What does an NTFS DACL describe?
2. What is an ACE?
3. What is permission inheritance?
4. Do permissions prove an action occurred?
5. How does auditing differ from access permission?

## Answer key
1. Allow/deny access rules for principals.
2. One entry in an access-control list.
3. Parent-folder permissions flowing to child objects.
4. No.
5. Permissions govern access; auditing records selected activity.

## Completion record
- Enhancement knowledge check: 5/5.
