# Lesson 1: The Incident Response Lifecycle

## 1. Lesson overview
Incident response is the organised process an organisation uses to prepare for, identify, manage and recover from security incidents. Its purpose is to reduce harm, restore dependable operations and capture lessons that improve future security.

An alert is not automatically a confirmed incident. Analysts first validate what the alert indicates, gather supporting information and assess whether security policy or business systems may have been affected.

## 2. What is a security incident?
A security incident is an event, or series of events, that threatens or compromises the confidentiality, integrity or availability of information or systems, or violates an organisation's security policies.

Examples include:
- Suspicious authentication activity.
- Malware detected on a workstation.
- Unauthorised access to a business application.
- Unexpected changes to important files or system settings.
- Suspicious communication between internal systems.

A routine event may be harmless. An alert becomes more significant when evidence indicates unauthorised activity, compromise or a material risk to the organisation.

## 3. Why an incident response lifecycle is needed
A defined lifecycle helps teams:
- Respond consistently rather than improvising.
- Assign responsibilities and escalation paths.
- Prioritise systems and information according to risk.
- Preserve useful records and evidence.
- Coordinate technical work with business decisions.
- Restore services in a controlled way.
- Learn from incidents and improve controls.

## 4. Main lifecycle stages
The TechCrush Week Six outline identifies the following stages:

1. **Preparation** — establish the people, plans, procedures and resources needed to respond.
2. **Identification** — recognise and validate possible security incidents.
3. **Containment** — limit the incident's spread and reduce further impact.
4. **Eradication** — remove the threat and address the cause or persistence.
5. **Recovery** — restore systems to normal operation in a controlled manner.

Documentation, communication and review support the work throughout these stages. They are not activities to leave until the very end.

## 5. How the stages relate
The stages form a process, but real incidents do not always move in a perfectly straight line. New information may require the team to return to identification or reassess containment. Recovery should not begin merely because an alert disappears; the team needs reasonable assurance that the threat has been addressed.

## 6. Example: suspicious login activity
A monitoring system reports repeated failed logins against a finance account.

- Preparation means the organisation already has an escalation process and assigned responders.
- Identification means reviewing authentication records and related alerts.
- Containment means applying approved measures to limit further unauthorised activity.
- Eradication means addressing a confirmed malicious cause and any persistence.
- Recovery means returning affected systems to service after appropriate checks and approval.

The example illustrates the lifecycle; an alert alone does not prove that an account was compromised.

## 7. SOC relevance
SOC analysts commonly contribute to identification, initial assessment, evidence recording and escalation. Incident responders may coordinate containment, eradication and recovery with system owners and other technical teams.

A useful handover is factual: what was observed, when it occurred, which assets may be involved, what has and has not been confirmed, and what action is recommended under organisational procedure.

## 8. Common misunderstandings
- **Treating every alert as a confirmed incident:** validate it first.
- **Skipping preparation:** unclear roles and missing procedures slow response.
- **Confusing containment with eradication:** containment limits impact; eradication removes the threat.
- **Restoring too early:** recovery requires checks that the environment is safe to return to service.
- **Failing to document decisions:** responders need a reliable record of actions and reasoning.

## 9. Key takeaways
- Incident response is a coordinated process, not a single technical action.
- The Week Six lifecycle stages are preparation, identification, containment, eradication and recovery.
- Evidence, communication and documentation support every stage.
- The response should be proportionate to verified facts and assessed risk.
