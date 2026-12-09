# Windows User Accounts and Groups

## Learning objectives
- Distinguish common account types.
- Explain group-based permissions.
- Recognise why privileged group membership deserves review.

## Account and group concepts
Windows environments may contain local accounts, Microsoft-linked accounts, domain accounts and built-in system accounts. Groups simplify administration by assigning permissions to collections of accounts.

Common local groups include Administrators, Users and Guests. Membership and account state should be checked in context. A disabled built-in account is different from a deleted account.

## Privilege review
Administrators can perform high-impact system changes. Least privilege means everyday accounts should have only the access necessary. An administrator account is not proof of compromise; the analyst should establish whether the privilege is required and authorised.

## Relevant event context
Events such as 4720 (account created), 4726 (account deleted), 4732 (member added to local security group) and 4733 (member removed) can help investigate account and group changes when appropriate auditing is enabled.

## Practical evidence
- The personal account was shown as an Administrator.
- The account appeared in the Administrators group.
- Built-in Administrator and Guest accounts were shown as disabled.
- `netplwiz` displayed one account in that particular view; this does not prove there are no other built-in or system accounts.

## Knowledge check
1. Why are groups used?
2. What is the risk of unnecessary administrator membership?
3. Does administrator membership prove compromise?
4. What does Event ID 4732 indicate?
5. Does one account in `netplwiz` prove only one account exists?

## Answer key
1. To manage permissions for collections of accounts.
2. It increases the impact of mistakes or account compromise.
3. No.
4. A member was added to a security-enabled local group.
5. No.

## Completion record
- Enhancement knowledge check: 5/5.
