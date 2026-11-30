# Introduction to Network Security

## Week 3 — Day 1, Topic 7: Introduction to Network Security

## Introduction

**Network security** refers to the policies, technologies, processes, and practices used to protect computer networks and the information travelling through them from unauthorized access, misuse, modification, disruption, and other security threats.

Organizations rely on networks to connect users, devices, applications, and services. Those connections must be protected so that legitimate users can communicate while unauthorized or harmful activity is restricted and investigated.

## Learning objectives

- Define network security.
- Explain why organizations need it.
- Connect network security to the CIA Triad.
- Recognize common network threats at a high level.
- Identify basic defensive controls.
- Explain how a SOC Analyst contributes to network security.

## 1. What does network security protect?

Network security helps protect:

- Devices connected to a network.
- Information stored on or transmitted across networks.
- Applications and services.
- Network infrastructure, such as routers and switches.
- Communication between users, systems, and services.
- Access to organizational resources.

## 2. Why is network security important?

### Protecting sensitive information

Organizations may hold customer records, employee information, financial records, medical information, and business documents. Network security helps prevent unauthorized access to this information.

### Preventing unauthorized access

Only approved users and devices should access particular network resources.

### Reducing malware risks

Security controls can help detect or restrict suspicious communication and reduce opportunities for malware to affect connected systems.

### Maintaining availability

Organizations depend on network services. Network security helps protect services against disruption.

### Supporting organizational requirements

Organizations may have legal, regulatory, and internal requirements for protecting information and systems.

## 3. Network security and the CIA Triad

The CIA Triad consists of Confidentiality, Integrity, and Availability.

### Confidentiality

Confidentiality means information is accessible only to authorized individuals or systems.

Example: Encryption helps prevent unauthorized parties from reading intercepted network communication.

### Integrity

Integrity means information remains accurate and has not been improperly changed.

Example: Cryptographic integrity mechanisms can help detect unauthorized modification of transmitted data.

### Availability

Availability means authorized users can access systems and information when needed.

Example: Network protections and resilience measures can help keep important services available.

## 4. Common network security threats

### Unauthorized access

Someone accesses a network, account, or resource without permission.

Example: An individual uses an account they are not authorized to use to access an internal system.

### Malware

Malware is software designed to perform malicious or unauthorized activities.

Examples include viruses, worms, Trojans, spyware, and ransomware. Some malware communicates with external systems or attempts to spread through connected devices.

### Phishing

Phishing is a deceptive technique used to trick people into revealing sensitive information or performing actions that benefit an attacker.

Example: An employee receives a fake company login message designed to collect their password.

### Denial-of-Service (DoS)

A DoS attack attempts to make a system or service unavailable to legitimate users.

A Distributed Denial-of-Service (DDoS) attack involves multiple sources generating traffic or requests against a target.

### Man-in-the-Middle (MitM)

A MitM attack occurs when an attacker secretly intercepts or interferes with communication between two parties.

Properly authenticated encryption, such as correctly implemented HTTPS using TLS, helps protect against many forms of interception and tampering.

### Spoofing

Spoofing involves disguising the identity or origin of a communication or system.

Examples include IP spoofing, email spoofing, and DNS spoofing.

## 5. Common network security controls

### Firewalls

A firewall monitors and controls network traffic according to configured security rules. It can allow approved communication and block prohibited communication.

### Intrusion Detection Systems (IDS)

An IDS monitors network traffic or system activity to identify suspicious behaviour and generate alerts. It does not necessarily block the activity.

### Intrusion Prevention Systems (IPS)

An IPS monitors activity, detects potentially malicious behaviour, and can take action to block it according to its configuration.

### Encryption

Encryption transforms readable information into ciphertext using an algorithm and key. It helps protect information from unauthorized reading.

HTTPS uses TLS to protect communication between a browser and a website when correctly implemented.

### Access control

Access control determines who or what can access particular network resources.

Example: Only authorized employees should be able to access a restricted business system.

### Network segmentation

Network segmentation divides a network into smaller sections. It can limit unnecessary communication between sections and help reduce the impact of an incident.

### Other important protections

Organizations may also use secure authentication, software updates, network monitoring, secure Wi-Fi configuration, backups, and documented security policies.

No single control provides complete protection. Organizations use multiple controls together.

## 6. SOC Analyst responsibilities in network security

A SOC Analyst helps monitor, investigate, and respond to suspicious network activity.

Typical responsibilities include:

1. Monitoring network-related alerts and security information.
2. Reviewing source and destination IP addresses, ports, protocols, and timestamps.
3. Identifying affected devices and accounts.
4. Comparing observed activity with expected organizational behaviour.
5. Correlating network evidence with endpoint and identity information.
6. Documenting findings and actions.
7. Escalating serious or complex cases according to procedure.

### Example investigation scenario

A monitoring system generates an alert indicating that an internal computer is communicating with an unfamiliar external server.

A SOC Analyst may:

1. Identify the affected computer.
2. Review the destination IP address.
3. Examine the time and protocol involved.
4. Check related endpoint and network alerts.
5. Determine whether the activity is expected or suspicious.
6. Document the evidence and findings.
7. Escalate the alert if further investigation is required.

The analyst should not immediately conclude that the computer is infected. The conclusion must be supported by evidence.

## Key terms

| Term | Meaning |
|---|---|
| Network security | Protecting networks and their information from security threats. |
| Unauthorized access | Accessing a system or resource without permission. |
| Malware | Software designed to perform malicious activities. |
| Phishing | Deceptive technique used to obtain information or influence actions. |
| DoS | Attack that attempts to make a service unavailable. |
| DDoS | DoS attack involving multiple sources. |
| MitM | Interception or interference with communication between parties. |
| Spoofing | Disguising the identity or origin of communication. |
| Firewall | Control that manages network traffic using rules. |
| IDS | System that detects suspicious activity and generates alerts. |
| IPS | System that detects suspicious activity and can block it. |
| Network segmentation | Dividing a network into smaller sections. |

## Review exercises

1. Define network security.
2. Explain how network security supports each part of the CIA Triad.
3. Describe two network security threats.
4. Explain the difference between IDS and IPS.
5. Why can network segmentation reduce the impact of an incident?
6. What evidence might a SOC Analyst examine after an alert about an unfamiliar external connection?

## Knowledge check

**1. What is the primary purpose of network security?**

A. To increase the number of computers in a network.  
B. To protect networks and information from unauthorized access and other security threats.  
C. To eliminate the need for network administrators.  
D. To ensure every network device uses the same password.

**2. Which principle of the CIA Triad ensures that information is accessible only to authorized individuals?**

A. Availability.  
B. Integrity.  
C. Confidentiality.  
D. Accountability.

**3. Which security system detects suspicious network activity and generates alerts without necessarily blocking it?**

A. IDS.  
B. IPS.  
C. Modem.  
D. Switch.

**4. What is network segmentation?**

A. Connecting every network device to the internet.  
B. Removing all firewalls from a network.  
C. Giving every employee unrestricted network access.  
D. Dividing a network into smaller sections to improve control and limit unnecessary communication.

**5. A SOC Analyst receives an alert indicating that an internal computer is communicating with an unfamiliar external server. What should the analyst do first?**

A. Immediately conclude that the computer is infected.  
B. Ignore the alert because external communication is always normal.  
C. Investigate the alert by examining the affected device, destination IP, protocol, timestamps, and related evidence.  
D. Delete the computer's network records.

## Completion checklist

- [ ] I can define network security.
- [ ] I can explain why organizations need network security.
- [ ] I can connect network security to confidentiality, integrity, and availability.
- [ ] I can recognize the threats covered in this lesson.
- [ ] I can distinguish the roles of firewalls, IDS, and IPS.
- [ ] I can explain network segmentation.
- [ ] I can describe how a SOC Analyst investigates network alerts.
