# Intrusion Prevention Systems (IPS)

## Introduction

An Intrusion Prevention System (IPS) monitors activity for suspicious behaviour and can take action to prevent or limit it. Depending on its configuration, an IPS may block traffic, drop packets, reset a connection, or generate an alert without blocking.

An IPS response is a security control action. It does not automatically establish that a device was compromised.

## Detection methods

IPS products may use several approaches:

- **Signature-based:** Matches activity against known patterns.
- **Anomaly-based:** Detects deviations from expected behaviour.
- **Policy-based:** Identifies activity that violates configured security policy.
- **Protocol-based:** Detects invalid or unexpected protocol behaviour.

Each approach has limitations. Signatures need updates; anomaly detection can produce false positives; policies need careful design; and protocol checks depend on visibility and implementation.

## How an IPS works

A simplified process is:
1. Observe traffic or host activity.
2. Inspect it using configured detection methods.
3. Compare it with signatures, baselines, policies, or protocol rules.
4. Determine whether a detection condition has been met.
5. Apply the configured response.
6. Record the event and response in logs.

Possible responses include alert-only, block, drop, or reset. The exact actions depend on the product and configuration.

## Deployment modes

### Inline deployment

Traffic passes through the IPS. Because the IPS is in the communication path, it can block or otherwise affect matching traffic.

### Passive monitoring

The system observes a copy of traffic and generally cannot directly stop the original communication. This is useful for monitoring but is not equivalent to inline prevention.

### NIPS and HIPS

- **Network IPS (NIPS):** Protects network traffic or segments.
- **Host IPS (HIPS):** Provides prevention capabilities on an individual endpoint or server.

## IPS alerts, logs, and responses

An IPS event may include:
- Alert or event ID.
- Timestamp.
- Source and destination addresses.
- Protocol and port.
- Detection method.
- Severity.
- Action taken.
- Status or disposition.

The action field matters. An alert marked `blocked` indicates the IPS reports taking a blocking action; it does not prove that no other path or activity existed. An `alert-only` event means the system reported the detection without applying that prevention action.

## IDS versus IPS

| Feature | IDS | IPS |
|---|---|---|
| Main role | Detect and alert | Detect and prevent |
| Typical deployment | Often passive/out-of-band | Commonly inline |
| Can block traffic directly | Traditional IDS generally does not | Yes, when configured and deployed to do so |
| Operational risk | May miss activity | False positives can interrupt legitimate traffic |

Products may combine IDS and IPS capabilities, so always check the actual deployment and configuration.

## Limitations and best practices

### False positives and false negatives

- **False positive:** Legitimate activity is incorrectly identified as malicious.
- **False negative:** Malicious activity is not detected.

### Fail-open and fail-closed

- **Fail-open:** If the IPS fails, traffic is allowed to continue. This supports availability but may reduce protection.
- **Fail-closed:** If the IPS fails, traffic is blocked. This may preserve a stricter security posture but can disrupt business operations.

### Encrypted traffic

HTTPS/TLS encrypts application content. Without authorised inspection or decryption, an IPS may have limited visibility into that content, although metadata and some connection information may remain available. Encryption by itself is not suspicious.

### Best practices

- Keep detection content and software maintained.
- Review and test rules before broad deployment.
- Monitor performance and false-positive rates.
- Plan for fail-open/fail-closed behaviour.
- Integrate IPS events with other security telemetry.
- Document configuration changes and approvals.

## SOC investigation of IPS alerts

A SOC analyst should read the alert, identify affected systems, examine the action taken, and correlate the event with firewall, endpoint, authentication, DNS, and application records. The analyst should distinguish confirmed facts from suspicions and unknowns, then document and escalate as appropriate.

The dedicated IPS alert investigation practical is scheduled for Week 6, Day 1. It has not yet been completed.

## Common mistakes

- Assuming an IPS alert means the attack succeeded.
- Assuming a blocked event means all risk is eliminated.
- Confusing alert-only with block.
- Ignoring business impact when rules are too aggressive.
- Assuming encrypted traffic is malicious.
- Forgetting that an IPS can have availability and performance consequences.

## Knowledge check

1. What distinguishes an IPS from a traditional IDS?
   - A. An IPS can take preventive action
   - B. An IPS only stores files
   - C. An IPS cannot generate alerts
   - D. An IPS replaces authentication

2. What does inline deployment mean?
   - A. Traffic passes through the IPS
   - B. The IPS is only a printed report
   - C. The IPS is disconnected from the network
   - D. Traffic is never inspected

3. What does `alert-only` mean?
   - A. The event was definitely harmless
   - B. The IPS detected and reported activity without applying a blocking response
   - C. The device was erased
   - D. The user authenticated successfully

4. What is a false negative?
   - A. Legitimate activity incorrectly flagged
   - B. Malicious activity that is missed
   - C. A blocked update
   - D. A certificate issuer

5. What should a SOC analyst do after receiving an IPS alert?
   - A. Assume compromise without checking
   - B. Correlate the alert with other evidence
   - C. Delete the logs
   - D. Disable every IPS rule

## Answer key

1. A
2. A
3. B
4. B
5. B

## Completion checklist

- [ ] I can explain how an IPS differs from an IDS.
- [ ] I understand detection methods and response actions.
- [ ] I can explain inline and passive monitoring.
- [ ] I understand false positives, false negatives, fail-open, and fail-closed.
- [ ] I know how to investigate an IPS alert without overstating the evidence.
