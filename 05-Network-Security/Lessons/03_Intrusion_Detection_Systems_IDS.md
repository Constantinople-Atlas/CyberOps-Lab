# Intrusion Detection Systems (IDS)

## Introduction

An Intrusion Detection System (IDS) monitors activity and identifies patterns that may indicate suspicious or unauthorised behaviour. It produces alerts for investigation. A traditional IDS detects and reports; it does not automatically block the activity it observes.

An alert is an investigative lead, not proof that an attack succeeded.

## How an IDS works

A simplified workflow is:

1. Collect or observe activity from a host or network.
2. Analyse the activity using configured detection methods.
3. Compare observations with signatures, baselines, policies, or protocol expectations.
4. Generate an alert when a detection condition is met.
5. Record supporting details in logs.
6. Send alerts to a monitoring platform or SOC workflow.

The exact process depends on the IDS product and deployment.

## HIDS and NIDS

### Host-based IDS (HIDS)

A HIDS monitors activity on an individual computer or server. It may monitor system logs, processes, configuration changes, file integrity, and other host events.

### Network-based IDS (NIDS)

A NIDS monitors network traffic at a selected point, such as a network segment or boundary. It can identify suspicious communication patterns visible at that point.

HIDS provides host-level context; NIDS provides network-level context. They complement one another.

## Detection methods

### Signature-based detection

Compares observed activity with known patterns or signatures. It can be effective for known threats, but may not identify new or modified activity that does not match a stored signature.

### Anomaly-based detection

Compares activity with an expected baseline and alerts on unusual deviations. It can identify unfamiliar patterns, but legitimate changes in behaviour may create false positives.

Both methods have strengths and limitations. Detection quality depends on configuration, visibility, updates, and context.

## Alerts and logs

An **alert** is an event that meets a detection condition and is presented for attention. A **log** is a recorded event or observation. Not every log is an alert.

Common alert fields include:
- Alert identifier.
- Timestamp.
- Source and destination.
- Protocol and port, where relevant.
- Detection method.
- Severity.
- Description or rule name.
- Status.

Severity indicates the priority assigned by the detection system or policy. It does not independently prove compromise.

## IDS compared with a firewall and IPS

- **Firewall:** Applies traffic-control rules, commonly allowing or blocking communication.
- **IDS:** Detects suspicious activity and alerts.
- **IPS:** Can detect and take preventive action, such as blocking matching traffic, depending on deployment and configuration.

An IDS may observe traffic without being inline. An IPS is commonly deployed so it can influence traffic, though designs vary.

## SOC investigation method

A SOC analyst should:
1. Read the alert and identify the affected systems.
2. Validate the source, destination, timestamp, protocol, and detection reason.
3. Check whether the activity was expected or authorised.
4. Review relevant firewall, endpoint, authentication, DNS, and system logs.
5. Determine whether the activity succeeded, failed, or remains uncertain.
6. Establish scope: one system or multiple systems?
7. Document evidence and limitations.
8. Escalate according to severity and procedure.

Avoid conclusions that go beyond the evidence. For example, a firewall allow event does not prove a successful login, and a failed authentication event does not prove that an account was compromised.

## Common mistakes

- Treating every IDS alert as a confirmed incident.
- Assuming a medium or high severity label proves compromise.
- Confusing HIDS with NIDS.
- Assuming signature-based detection finds every threat.
- Assuming anomaly-based detection always identifies attacks.
- Treating an IP address or port number as proof of a particular person or application.
- Ignoring asset inventory and business context.

## Knowledge check

1. What is the primary role of a traditional IDS?
   - A. Detect suspicious activity and alert
   - B. Replace the operating system
   - C. Guarantee that no attack can occur
   - D. Automatically approve every connection

2. Which IDS monitors an individual host?
   - A. NIDS
   - B. HIDS
   - C. Router
   - D. Proxy

3. Which detection method compares activity with known patterns?
   - A. Anomaly-based
   - B. Signature-based
   - C. Physical segmentation
   - D. Encryption

4. What is a false positive?
   - A. Malicious activity that is missed
   - B. A legitimate activity incorrectly identified as suspicious
   - C. A successful backup
   - D. An alert that has no timestamp

5. What does an IDS alert prove by itself?
   - A. That the attacker succeeded
   - B. That data was stolen
   - C. That a detection condition was triggered
   - D. That the destination account was accessed

## Answer key

1. A
2. B
3. B
4. B
5. C

## Completion checklist

- [ ] I can explain the purpose of an IDS.
- [ ] I can distinguish HIDS and NIDS.
- [ ] I understand signature-based and anomaly-based detection.
- [ ] I can distinguish an alert from a log.
- [ ] I can describe a basic SOC investigation and evidence-correlation process.
