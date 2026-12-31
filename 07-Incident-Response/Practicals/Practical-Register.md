# Week 6 Day 1 Practical Register

## Programme details
- Programme: CyberOps-Lab
- Phase: Phase 3 — Incident Response and Investigation
- Curriculum week: Week 6 — Incident Response and Management
- Day: Day 1 — Incident Response

## Practical register

| Practical ID | Practical | Status | Result |
|---|---|---|---|
| IR-001 | Suspicious Login Activity | Completed — guided simulation | 20/20 (100%) |

## IR-001: Suspicious Login Activity

### Objective
Practise the incident response process using a simulated SIEM alert involving repeated failed login attempts against a finance department account.

### Scenario information
- Alert ID: IR-001
- Alert type: Repeated failed login attempts
- Affected account: `finance.user`
- System: Finance workstation
- Source: Internal security monitoring
- Initial status: Under investigation

### Guided scenario findings
The simulation presented the following information:
- 18 failed login attempts occurred within three minutes.
- The attempts came from the same internal IP address.
- No successful login was recorded during that period.
- The source IP belonged to another finance department workstation.
- The source workstation had an alert for suspicious PowerShell activity.
- An unusual script had executed shortly before the login failures.
- The finance workstation was considered likely compromised and might communicate with other internal systems.
- An attempted access to a financial server involved an account that normally had no access.
- There was no confirmed evidence that financial documents had been accessed or stolen.
- The simulation later stated that malware caused the suspicious PowerShell activity and that an unauthorised scheduled task could re-execute the script.

### Response stages practised
1. Identification — validate the alert, review related records and document findings.
2. Initial assessment — consider affected assets, sensitive information and possible impact without presenting unconfirmed exposure as a confirmed breach.
3. Containment — consider approved isolation and account-protection measures while preserving relevant information.
4. Eradication — address the simulated malware and investigate the scheduled task and other possible persistence.
5. Recovery — verify integrity and controls, obtain approval and monitor after restoration.
6. Documentation and reporting — record the timeline, assets, evidence, actions, findings and recommendations.

### Result
- Knowledge check: 20 questions
- Correct answers: 20
- Score: 100%
- Status: Passed

### Evidence and limitations
This was a guided simulation. The scenario findings were supplied as part of the exercise. No real workstation was investigated, no real malware was analysed, and no real forensic evidence was collected. Do not describe the simulated findings as observations from a live environment.

## Practical work still to be scheduled
The next agreed activity after the completed IR-001 scenario is NET-006 — IPS Alert Investigation. It is a separate activity and is not recorded as completed in this register.
