# Practical: IDS Alert Investigation — IDS-2026-014

## Exercise type

Simulated SOC Tier 1 investigation. All systems, addresses, and events in this exercise are training data.

## Objective

Practise triaging an IDS alert, checking authorisation, correlating firewall, Linux authentication, and endpoint evidence, and escalating when the available evidence warrants further investigation.

## Scenario

An IDS generated alert `IDS-2026-014` involving unusual connection attempts from an employee workstation to a company Linux server.

Initial alert information:
- Source IP: `192.168.1.45`
- Destination IP: `192.168.1.100`
- Protocol: TCP
- Destination port: 22 (commonly associated with SSH)
- Activity: Multiple unusual connection attempts
- Detection method: Anomaly-based
- Severity: Medium

The source was identified as an employee workstation and the destination as a company Linux server.

## Investigation and evidence

### 1. Check whether the activity was authorised

The analyst checked whether the workstation was approved for SSH administration and whether maintenance was scheduled.

Finding: The workstation was not approved for SSH administration, and no maintenance activity was recorded.

### 2. Review firewall evidence

Firewall logs showed four `Allow` events for the relevant traffic.

Interpretation: The firewall permitted matching traffic. This does not prove that SSH authentication succeeded.

### 3. Review Linux authentication logs

The Linux authentication records showed failed login attempts for administrative accounts, including `admin` and `root`. No successful authentication was established in the records reviewed.

Interpretation: The records support that authentication attempts failed. They do not prove that no other access path existed.

### 4. Review endpoint evidence

EDR on the source workstation recorded unusual script execution and suspicious command-line activity.

Interpretation: This increases concern about the source endpoint and warrants further investigation. The available information does not identify the full cause or prove compromise.

## Analyst decision

The appropriate decision was to document the evidence and escalate to Tier 2 for further investigation.

## Final report

**Alert:** IDS-2026-014  
**Assessment:** Suspicious SSH-related activity requiring further investigation.

The IDS detected unusual SSH connection attempts from an employee workstation to a company Linux server. The workstation was not approved for SSH administration, and no maintenance activity was recorded. Firewall logs showed four allowed connection events, while Linux authentication records showed failed administrative login attempts with no successful authentication established. EDR also recorded unusual script execution and suspicious command-line activity on the source workstation. No confirmed compromise was established from the evidence reviewed. The activity was documented and escalated to Tier 2 for further investigation.

## Lessons learned

- A firewall allow event does not prove successful authentication.
- Failed login attempts do not prove that compromise occurred.
- Endpoint evidence can add important context to network alerts.
- A good report separates confirmed observations from uncertain conclusions.
- Escalation is appropriate when multiple evidence sources raise concern.

## Completion checklist

- [x] Reviewed the IDS alert.
- [x] Checked authorisation and maintenance context.
- [x] Correlated firewall logs.
- [x] Correlated Linux authentication logs.
- [x] Correlated endpoint evidence.
- [x] Documented findings and escalated.
