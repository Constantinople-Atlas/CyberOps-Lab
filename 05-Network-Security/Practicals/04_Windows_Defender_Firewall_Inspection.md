# Practical: Windows Defender Firewall Inspection

## Exercise type

Authorised, read-only inspection of Windows Defender Firewall with Advanced Security. The exercise records observations and does not change firewall configuration.

## Objective

Navigate the firewall console, identify its main sections, inspect a rule, and explain why rule scope and approval matter to a SOC analyst.

## Environment and method

On the Windows computer, the firewall console was opened using:

```text
wf.msc
```

The following console areas were inspected:
- Inbound Rules
- Outbound Rules
- Connection Security Rules
- Monitoring

## Rule inspected

The AnyDesk rule displayed these properties:

| Property | Observation |
|---|---|
| Name | AnyDesk |
| Action | Allow |
| Protocol | UDP |
| Profile | Domain |
| Address scope | Any IP address |

## Interpretation

AnyDesk is remote-access software. The `Allow` action means the firewall permits traffic matching the rule's conditions. UDP is the configured protocol, Domain is the selected network profile, and Any IP address indicates that the address scope is not restricted to a specific IP address.

The broad address scope is a reason to verify whether the rule is approved and appropriately limited. It is not proof that the rule was abused or that a remote session occurred.

## Safety and change control

No firewall rules or settings were changed during this exercise. This was an inspection-only activity.

A real organisational investigation would verify:
- Whether AnyDesk is approved.
- The device owner and business purpose.
- The rule's direction, ports, application path, and complete scope.
- Whether a change request exists.
- Whether endpoint and firewall logs show relevant activity.

## Conclusion

The firewall console's four main areas were successfully inspected, and the AnyDesk rule was reviewed. The observed rule permits matching UDP traffic on the Domain profile without limiting the address scope to a particular IP address. Its legitimacy and business need would need to be verified against organisational policy. No configuration changes were made.

## Completion checklist

- [x] Opened `wf.msc`.
- [x] Inspected Inbound Rules.
- [x] Inspected Outbound Rules.
- [x] Inspected Connection Security Rules.
- [x] Inspected Monitoring.
- [x] Reviewed the AnyDesk rule.
- [x] Made no configuration changes.
