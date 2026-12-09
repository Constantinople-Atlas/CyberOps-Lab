# Windows Security Best Practices

## Learning objectives
- Describe layered Windows protection.
- Explain least privilege, updates, endpoint protection and firewall controls.
- Identify evidence gaps that require follow-up.

## Core practices
1. Use least privilege: everyday accounts should not have administrative rights unless needed.
2. Keep Windows and applications on a supported, appropriately updated servicing path.
3. Maintain endpoint protection and verify its health and update status.
4. Use host firewall rules that are limited to required applications, protocols, profiles and remote endpoints.
5. Enable appropriate auditing and retain logs according to policy.
6. Protect accounts with strong authentication and appropriate account policies.
7. Review configuration changes and remove unnecessary access.
8. Maintain backups and a tested recovery process.

## Windows support lifecycle
A device should be on a supported Windows release and servicing arrangement. Windows 10 version 22H2 reached ordinary end of support on 14 October 2025. Eligible devices may use the Extended Security Updates programme, subject to its requirements and applicable dates. Analysts must verify actual ESU enrolment or another supported arrangement rather than assume coverage.

## Interpreting protection status
A security dashboard saying "No actions needed" is useful evidence of the displayed state at that time. It does not prove all security intelligence is current, that every threat is detected, or that the device is fully compliant.

## Practical evidence
- Windows Security showed 360 Total Security as the active antivirus provider and On.
- Microsoft Defender Antivirus was shown as turned off.
- The 360 Total Security dashboard displayed protection as Enabled.
- The computer was offline during inspection; update/security intelligence freshness was not verified.
- Windows Update displayed "You're up to date", but the machine was offline.
- The most recent successfully installed Quality Update date displayed was 22/01/2024.
- Windows 10 version 22H2 was displayed.

## Common mistakes
- Declaring a device secure based only on one dashboard.
- Assuming third-party antivirus being active means Microsoft Defender must also be active.
- Assuming an offline update screen confirms current patch compliance.
- Assuming an old update date proves a specific vulnerability is present.

## Knowledge check
1. What does least privilege mean?
2. Why should firewall rules be narrowly scoped?
3. Does "No actions needed" prove complete security?
4. Why must Windows support and ESU status be verified?
5. What should an analyst report when a device is offline?

## Answer key
1. Give accounts only the access required for their tasks.
2. To reduce unnecessary network exposure.
3. No.
4. To establish whether the operating system receives supported security servicing.
5. State that current update/protection freshness could not be verified.

## Completion record
- Recorded knowledge check: 5/5.
