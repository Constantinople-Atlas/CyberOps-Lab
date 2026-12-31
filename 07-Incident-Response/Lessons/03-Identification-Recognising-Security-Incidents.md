# Lesson 3: Identification — Recognising Security Incidents

## 1. Lesson overview
Identification is the process of recognising a possible security incident, validating the alert and gathering enough context to decide what should happen next.

The aim is not to jump to conclusions. Analysts distinguish observed facts from assumptions and determine whether the available evidence supports escalation.

## 2. Sources of identification
Possible indicators can come from:
- SIEM alerts and correlated events.
- Endpoint security alerts.
- Authentication and access logs.
- Network monitoring.
- User reports.
- System or application monitoring.
- Threat reports and security advisories.

A single source may provide only part of the picture. Correlation can help explain how separate events relate.

## 3. Alert validation
A disciplined initial review asks:
1. What triggered the alert?
2. Which account, device, application or service is involved?
3. When did the activity occur?
4. What source or origin is recorded?
5. Is there related activity before or after the alert?
6. Is the activity expected and authorised?
7. What is known, and what remains unconfirmed?

Record the alert identifier and preserve the original alert details where possible.

## 4. Authentication example
Repeated failed logins may indicate a user mistyping a password, a misconfigured service or suspicious activity. The count alone does not establish the cause.

Useful context includes the affected account, time window, source system, whether a successful login followed, whether the source is expected, and whether related endpoint or network alerts exist.

## 5. Correlation
Correlation means examining related records together to understand a possible sequence or relationship.

For example, repeated failed logins from a workstation become more concerning if that same workstation has a separate alert for unusual script activity shortly beforehand. This relationship raises the priority of investigation, but it should still be described accurately: the alerts are associated observations, not automatic proof of every suspected action.

## 6. Facts, hypotheses and unknowns
Keep these categories separate:

- **Fact:** directly supported by a log, alert or verified observation.
- **Hypothesis:** a possible explanation that needs testing.
- **Unknown:** information not yet established.

Example:
- Fact: the alert records repeated failed authentication attempts.
- Hypothesis: the source workstation may be compromised.
- Unknown: whether any sensitive files were accessed.

This distinction prevents reports from overstating what the evidence proves.

## 7. Triage and escalation
Triage is the initial prioritisation of an alert or incident. Consider:
- Importance of the affected account and asset.
- Sensitivity of the information involved.
- Number of systems potentially affected.
- Whether activity is ongoing.
- Whether there is evidence of successful access or further movement.
- Confidence and quality of the available evidence.

Escalate according to the organisation's severity criteria and response plan. Record the reason for the decision.

## 8. SOC relevance
Identification is central to SOC work. Analysts review alerts, query relevant records using approved tools, correlate events, document findings and pass incidents to the appropriate response team.

A clear handover includes the alert ID, timeline, affected assets and accounts, supporting observations, related alerts, current status, uncertainties and recommended next step.

## 9. Common misunderstandings
- **Failed logins prove account compromise:** they do not; check for successful access and context.
- **An alert proves malicious intent:** validate it against other information.
- **Correlation proves causation:** it can show a relationship, not necessarily the cause.
- **Unknown information can be filled in by assumption:** label it as unknown and investigate.
- **Only technical details matter:** asset importance and business impact affect priority.

## 10. Key takeaways
- Identify and validate before making conclusions.
- Correlate relevant records to build context.
- Separate facts, hypotheses and unknowns.
- Triage according to evidence, urgency and potential impact.
- Document and escalate through the approved process.
