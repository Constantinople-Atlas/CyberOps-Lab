# Windows Operating System Security Fundamentals

## Learning objectives
- Explain the purpose of operating-system security.
- Distinguish threats, vulnerabilities, risks and security controls.
- Apply confidentiality, integrity and availability (CIA) to Windows systems.
- Describe the SOC analyst's role when reviewing Windows security evidence.

## Core concepts
Windows security combines account controls, permissions, authentication, security configuration, endpoint protection, updates, logging and monitoring. No single control makes a computer completely secure.

- **Threat:** something capable of causing harm, such as malware or an unauthorised account.
- **Vulnerability:** a weakness that could be exploited, such as an unpatched component or excessive permissions.
- **Risk:** the likelihood and impact of a threat taking advantage of a vulnerability.
- **Security control:** a safeguard that reduces likelihood or impact. Examples include access controls, antivirus, firewall rules, updates and auditing.

## CIA triad
- **Confidentiality:** information is accessible only to authorised people.
- **Integrity:** information and system settings remain accurate and are changed only in authorised ways.
- **Availability:** systems and information remain accessible when needed.

Examples: file permissions support confidentiality; change monitoring supports integrity; reliable patching and recovery planning support availability.

## Windows security layers
1. Identity and authentication establish which account is signing in.
2. Groups and permissions determine what that account can do.
3. User Account Control (UAC) helps manage elevation.
4. Microsoft Defender or a compatible third-party security provider can provide endpoint protection.
5. Windows Firewall controls network traffic according to configured rules.
6. Windows Update supplies supported servicing and security fixes.
7. Windows Event Logs record selected system and security events.

## SOC relevance
A SOC analyst collects evidence, validates context, determines what is known and unknown, assesses risk, and recommends proportionate next steps. An alert or error is not automatically proof of compromise.

## Common mistakes
- Treating every warning or error as an attack.
- Treating a green security dashboard as proof that every control is effective.
- Confusing a vulnerability with a confirmed incident.
- Reporting assumptions as observed facts.

## Knowledge check
1. Which CIA principle concerns preventing unauthorised disclosure?
2. What is a vulnerability?
3. Does one system error prove malware infection?
4. Name two Windows security controls.
5. What should an analyst do when evidence is incomplete?

## Answer key
1. Confidentiality.
2. A weakness that could be exploited.
3. No. It requires context and corroborating evidence.
4. Examples: access controls, UAC, endpoint protection, firewall, updates, auditing.
5. State the limitation and identify what needs verification.

## Completion record
- Recorded score: 4/5 (80%).
- One knowledge-check correction: Q2's correct concept was Confidentiality.
