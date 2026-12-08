# Windows Defender Firewall with Advanced Security

## Introduction

Windows Defender Firewall is the built-in Windows firewall. The **Windows Defender Firewall with Advanced Security** console provides a more detailed view of firewall rules and connection-security settings.

The console can be opened on a Windows computer by using the Windows Run dialog and entering `wf.msc`. Inspection is different from changing settings: reviewing a rule does not require modifying it.

## Main console areas

### Inbound Rules

Inbound rules control network traffic attempting to reach the Windows device. A rule may allow or block traffic based on an application, service, port, protocol, address scope, and network profile.

### Outbound Rules

Outbound rules control traffic initiated from the Windows device toward other systems. Depending on the organisation's policy and firewall configuration, outbound traffic may be broadly permitted or restricted.

### Connection Security Rules

These rules configure connection-security requirements, commonly using IPsec. They are distinct from ordinary inbound and outbound traffic rules.

### Monitoring

Monitoring provides a view of active firewall settings and rule information. It helps an administrator or analyst inspect the current configuration.

## Network profiles

Windows commonly uses three network profiles:

- **Domain:** Used when the device is connected to an organisation's domain network and Windows recognises that domain environment.
- **Private:** Used for networks the user considers trusted, such as a trusted home network.
- **Public:** Used for less-trusted networks, such as public Wi-Fi.

The profile matters because different firewall rules may apply to different network environments. A rule enabled for one profile may not be enabled for another.

## Understanding rule properties

When reviewing a rule, examine:
- Name and description.
- Enabled/disabled status.
- Action: allow or block.
- Direction: inbound or outbound.
- Program or service.
- Protocol and local/remote ports.
- Local and remote address scope.
- Profile: Domain, Private, or Public.

A rule's name alone is not enough to establish that it is legitimate. Verify the application, owner, business purpose, scope, and approval where possible.

## Training inspection: AnyDesk rule

During the practical inspection, the following properties were observed:

| Property | Observed value |
|---|---|
| Rule name | AnyDesk |
| Action | Allow |
| Protocol | UDP |
| Profile | Domain |
| Remote address scope | Any IP address |

AnyDesk is remote-access software. The observed rule indicates that matching traffic is allowed under the specified conditions. The broad address scope is a reason to verify whether the rule is approved and whether its scope is appropriate. It is not, by itself, proof of misuse.

The inspection did not change the firewall configuration.

## SOC investigation approach

If a remote-access rule is unexpected:
1. Confirm the device and its owner.
2. Check whether the remote-access application is approved.
3. Review the rule's direction, protocol, ports, profile, and address scope.
4. Compare the rule with the organisation's approved configuration or change record.
5. Correlate with endpoint alerts, account activity, and firewall logs.
6. Record what is confirmed, what is suspicious, and what remains unknown.
7. Escalate according to organisational procedure when the evidence warrants it.

## Common mistakes

- Assuming an application name proves a rule is approved.
- Assuming `Any IP address` means every connection succeeded.
- Confusing inbound and outbound rules.
- Treating Domain, Private, and Public as user account types.
- Changing a rule during an inspection when the task is only to observe.
- Disabling a rule without approval or understanding its business impact.

## Knowledge check

1. Which console is opened by running `wf.msc`?
   - A. Task Scheduler
   - B. Windows Defender Firewall with Advanced Security
   - C. Registry Editor
   - D. Device Manager

2. Which rule category controls traffic attempting to reach the computer?
   - A. Inbound Rules
   - B. Outbound Rules
   - C. Connection Security Rules only
   - D. Startup Apps

3. Which profile is intended for less-trusted networks such as public Wi-Fi?
   - A. Domain
   - B. Private
   - C. Public
   - D. Administrator

4. What does `Any IP address` in a rule's scope indicate?
   - A. Only one named IP can connect
   - B. The rule's address scope is not limited to a specific IP address
   - C. The device has no IP address
   - D. The firewall is disabled

5. What should an analyst do before deciding an unexpected remote-access rule is malicious?
   - A. Assume the application name is enough
   - B. Delete the rule immediately
   - C. Verify approval and correlate relevant evidence
   - D. Ignore the rule

## Answer key

1. B
2. A
3. C
4. B
5. C

## Completion checklist

- [ ] I can open and navigate the firewall console.
- [ ] I can distinguish inbound, outbound, connection-security, and monitoring areas.
- [ ] I understand Domain, Private, and Public profiles.
- [ ] I can inspect a rule without changing it.
- [ ] I can explain why unexpected remote-access rules need verification.
