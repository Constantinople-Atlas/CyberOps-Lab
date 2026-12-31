# Lesson 4: Containment — Limiting the Impact of Incidents

## 1. Lesson overview
Containment aims to limit the impact of an incident while the organisation continues investigating. It is concerned with reducing further harm and preventing an incident from spreading or continuing.

Containment is not the same as removing the threat permanently. Eradication follows when the organisation has enough understanding to address the cause.

## 2. Objectives of containment
Containment may aim to:
- Limit unauthorised access.
- Reduce communication between affected and other systems.
- Protect sensitive information and important services.
- Prevent additional systems from being affected.
- Preserve information needed for investigation.
- Create a safer condition for eradication and recovery.

The right response depends on the incident, the evidence, business impact and the organisation's procedures.

## 3. Containment decisions
Before action, responders should consider:
- Which assets and accounts are affected or at risk?
- Is the activity ongoing?
- What is the likely impact if no action is taken?
- Could the proposed action interrupt an important service?
- Who has authority to approve it?
- What evidence or operational information should be preserved?
- How will the action and its outcome be recorded?

Urgent action may be necessary, but it should still follow the organisation's incident procedures and approval requirements.

## 4. Examples of containment measures
Depending on the incident and approved procedures, measures may include:
- Isolating an affected endpoint from a network.
- Restricting a suspicious account or active session.
- Limiting suspicious communication.
- Applying temporary access restrictions.
- Increasing monitoring of related systems.
- Protecting other potentially affected assets.

These are examples of response categories, not instructions to make changes on systems without authorisation.

## 5. Containment in the IR-001 scenario
In the guided Suspicious Login Activity simulation:
- The finance workstation was assessed as likely compromised.
- It might communicate with other internal systems.
- The response considered isolating the affected workstation while preserving evidence and following procedures.
- The potentially affected account was to be secured and authentication activity reviewed.
- Internal destinations and suspicious communication were to be investigated.
- Other workstations were to be investigated, with further containment based on supporting evidence.

These are scenario findings and decisions supplied during the simulation. They are not observations from a real workstation.

## 6. Containment and evidence
Containment should not unnecessarily destroy information that may be important to the investigation. Record what action was taken, who authorised it, when it occurred, which asset was affected and what changed afterward.

Evidence preservation requirements depend on the organisation's procedures and the nature of the incident. Responders should involve the appropriate forensic or incident lead when needed.

## 7. SOC relevance
SOC analysts may identify the need for containment and provide supporting evidence. Depending on their permissions and the response plan, they may recommend action, initiate an approved workflow or escalate to an authorised responder.

Clear communication is essential when an action could interrupt business operations.

## 8. Common misunderstandings
- **Containment removes malware:** it limits impact; eradication addresses the threat.
- **Disconnect everything immediately:** actions should be proportionate, authorised and informed by the situation.
- **Containment means the incident is over:** investigation and remediation may still be required.
- **Evidence can be ignored during urgent response:** preserve and document information as required by procedure.
- **A suspected system is automatically confirmed compromised:** communicate the confidence level accurately.

## 9. Key takeaways
- Containment limits further impact.
- Actions depend on evidence, risk, business context and authority.
- Record approvals, timestamps, affected assets and outcomes.
- Preserve relevant information while reducing risk.
- Containment is followed by eradication and recovery.
