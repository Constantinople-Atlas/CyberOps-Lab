# SOC Tools and Technologies

**Week 1 — Day 2: Role of a SOC Analyst**

---

## 1. Lesson Overview

### Introduction

A Security Operations Center (SOC) uses different security technologies to monitor organizational systems, identify suspicious activities, investigate alerts, and support incident response.

These technologies help SOC analysts collect information, detect potential threats, examine suspicious behaviour, and coordinate security operations.

However, no single tool performs every security function. Different tools have different responsibilities, and they often work together to provide an organization with better security visibility.

This lesson covers five important technologies used in SOC operations:
1. **SIEM** — Security Information and Event Management.
2. **EDR** — Endpoint Detection and Response.
3. **IDS** — Intrusion Detection System.
4. **IPS** — Intrusion Prevention System.
5. **SOAR** — Security Orchestration, Automation and Response.

### Learning Objectives

By the end of this lesson, you should be able to:
* Explain why SOC teams use security tools.
* Understand logs and endpoints.
* Explain how SIEM collects and analyzes security information.
* Explain how EDR monitors and protects endpoint devices.
* Distinguish between IDS and IPS.
* Explain how SOAR automates and coordinates security workflows.
* Understand how the five technologies can work together.
* Identify examples of commonly used SOC tools.

---

## 2. Introduction to SOC Tools

### 2.1 What Are SOC Tools?
**SOC tools** are software applications and security technologies used to monitor systems, detect suspicious activity, investigate alerts, and support cybersecurity operations. They help security teams perform their responsibilities more effectively.

Examples of SOC tools include:
* SIEM platforms.
* Endpoint security platforms.
* Intrusion Detection Systems.
* Intrusion Prevention Systems.
* Security automation platforms.

*Each tool focuses on particular security activities.*

### 2.2 Why Does a SOC Need Different Tools?
Imagine an organization with:
* 100 employee laptops.
* 10 servers.
* An internal network.
* Several business applications.
* Hundreds of employee accounts.

Monitoring all these systems manually would be difficult. Security tools help collect information and identify activity that may require attention.

For example:
* An **EDR** platform monitors activity on employee laptops.
* An **IDS** monitors network or host activity for suspicious behaviour.
* An **IPS** can detect and block certain suspicious activity.
* A **SIEM** collects and analyzes security information from multiple sources.
* A **SOAR** platform coordinates tools and automates approved security workflows.

*Together, these technologies help the SOC maintain visibility and respond to potential security issues.*

### 2.3 Understanding Logs
A **log** is a record of an activity or event performed by a computer, application, network device, or user. Logs help analysts understand what happened within a system.

| Log Type | Information Recorded |
| :--- | :--- |
| **Login Logs** | Successful and failed login attempts. |
| **System Logs** | Operating system activities and events. |
| **Application Logs** | Activities performed within applications. |
| **Firewall Logs** | Network connections and traffic allowed or denied. |
| **Security Logs** | Security-related events and activities. |
| **Endpoint Logs** | Activities recorded on computers and other endpoint devices. |

*Example:* A computer records a user login attempt. A log entry may contain:
* Username.
* Date.
* Time.
* Login result.
* Device information.

If the login fails, the system may record that failure. A SOC analyst can review the record when investigating suspicious login activity.

### 2.4 Understanding Endpoints
An **endpoint** is a device connected to an organization's network or technology environment.

Examples include:
* Desktop computers.
* Laptops.
* Servers.
* Smartphones.
* Tablets.

Endpoints are important because users interact with organizational systems through these devices. If an endpoint becomes compromised, it may create security risks for the organization. This is why technologies such as EDR are used to monitor and protect endpoints.

---

## 3. SIEM — Security Information and Event Management

### 3.1 What Is SIEM?
**SIEM** stands for **Security Information and Event Management**.

A SIEM platform collects security-related logs and events from different sources, analyzes the information, identifies potentially suspicious patterns, and generates alerts for security teams. Its main purpose is to provide centralized visibility into security-related activity across an organization's technology environment.

Instead of examining logs separately on many different systems, analysts can use a SIEM platform to review information from multiple sources in one place.

### 3.2 Main Functions of SIEM

1. **Log Collection:** SIEM platforms collect logs and security events from different sources, including:
   * Servers.
   * Computers.
   * Firewalls.
   * Applications.
   * Network devices.
   * Authentication systems.
   * Endpoint security platforms.
2. **Log Aggregation:** Bringing together logs from multiple systems into a centralized location. For example, a SIEM may collect login records from an authentication system, firewall records from a firewall, endpoint alerts from an EDR platform, and application activity records so analysts can review information from different sources in one place.
3. **Event Correlation:** Examining related events together to identify patterns or relationships that may be significant. An individual event may appear normal, but several related events may indicate suspicious activity.
   * *Example:* An employee account experiences several failed login attempts, a successful login occurs shortly afterward, and the login comes from an unfamiliar location. Each event needs context, and when examined together they may indicate suspicious account activity. A SIEM can correlate these events and generate an alert based on configured rules.
   * > **Important:** Correlation identifies potentially meaningful relationships. It does not automatically prove that an attack occurred.
4. **Alert Generation:** When a SIEM identifies activity that meets a configured detection condition, it may generate an alert. The SOC analyst reviews the alert and determines whether further investigation is necessary.

### 3.3 How a SIEM Works
A simplified SIEM process:
1. Different systems generate logs.
2. The SIEM collects those logs.
3. The SIEM organizes and analyzes the information.
4. Detection rules identify potentially suspicious patterns.
5. Alerts are generated when configured conditions are met.
6. SOC analysts investigate the alerts.

### 3.4 Examples of SIEM Platforms
Common SIEM platforms include:
* Splunk Enterprise Security.
* Microsoft Sentinel.
* IBM QRadar.
* Elastic Security.

*These platforms provide different capabilities, interfaces, integrations, and licensing models.*

### 3.5 How SOC Analysts Use SIEM
SOC analysts may use SIEM platforms to:
* Review incoming alerts.
* Search security logs.
* Investigate failed login attempts.
* Identify unusual account activity.
* Correlate events from different systems.
* Examine suspicious activity over time.
* Document investigation findings.

### 3.6 Advantages of SIEM
* Centralized security visibility.
* Easier investigation across multiple systems.
* Identification of suspicious patterns.
* Faster access to relevant security information.
* Support for incident investigation and reporting.

### 3.7 Limitations of SIEM
A SIEM does not automatically detect every threat. Its effectiveness depends on:
* The quality of collected logs.
* Correct configuration.
* Detection rules.
* Data availability.
* Proper monitoring.
* Analyst interpretation.

*A poorly configured SIEM may miss suspicious activity or generate too many unnecessary alerts.*

> **Key Takeaway:** SIEM collects and analyzes security information from multiple sources to help analysts identify and investigate potential threats.

---

## 4. EDR — Endpoint Detection and Response

### 4.1 What Is EDR?
**EDR** stands for **Endpoint Detection and Response**.

EDR is a security technology that monitors endpoint devices, identifies suspicious activities, generates alerts, and supports investigation and response. It focuses primarily on what happens on individual devices such as laptops, desktops, and servers.

### 4.2 Main Functions of EDR

1. **Endpoint Monitoring:** Monitors activities occurring on endpoint devices, such as:
   * Application activity.
   * Process activity.
   * File activity.
   * System behaviour.
   * Certain security-related changes.
2. **Threat Detection:** Uses configured detection methods to identify potentially suspicious behaviour, such as:
   * Suspicious application activity.
   * Unexpected process behaviour.
   * Possible malware activity.
   * Unusual changes to files or system settings.
3. **Alert Generation:** When EDR identifies activity that meets a detection condition, it generates an alert giving the SOC information about the suspicious activity.
4. **Investigation Support:** Platforms may provide information that helps analysts understand what happened on an endpoint, including:
   * Device name.
   * Username.
   * Application or process involved.
   * Timestamp.
   * Alert description.
   * Related activity.
5. **Response Support:** Depending on the platform and organizational permissions, EDR may support actions such as isolating an affected endpoint or containing suspicious activity. *Sensitive actions should follow approved procedures and appropriate authorization.*

### 4.3 How EDR Works
A simplified EDR process:
1. An EDR agent or sensor monitors an endpoint.
2. It records relevant activity.
3. Detection mechanisms examine the activity.
4. Suspicious behaviour may generate an alert.
5. The SOC analyst reviews the alert.
6. The analyst investigates and follows approved response procedures.

### 4.4 Example of EDR in Action
Imagine an employee receives an unexpected attachment. After opening it, an application begins behaving unusually. The EDR platform detects suspicious activity on the employee's laptop and generates an alert.

The SOC analyst reviews:
* The affected device.
* The logged-in user.
* The application involved.
* The alert description.
* The time of detection.
* Related endpoint activity.

The analyst uses this information to determine whether further investigation or response is necessary. *The alert alone does not prove that the laptop is infected.*

### 4.5 Examples of EDR Platforms
Common endpoint security platforms include:
* Microsoft Defender for Endpoint.
* CrowdStrike Falcon.
* SentinelOne Singularity.
* VMware Carbon Black.

### 4.6 How SOC Analysts Use EDR
SOC analysts use EDR platforms to:
* Review endpoint alerts.
* Identify affected devices.
* Identify associated users.
* Examine suspicious application activity.
* Investigate possible malware detections.
* Review related endpoint events.
* Support approved response actions.

### 4.7 Advantages of EDR
* Visibility into endpoint activity.
* Detection of suspicious device behaviour.
* Investigation support.
* Information about affected users and devices.
* Response capabilities, depending on the platform.

### 4.8 Limitations of EDR
EDR primarily focuses on endpoint devices. It does not replace the need to monitor networks, user accounts, applications, and other organizational systems. Its effectiveness also depends on deployment, configuration, available telemetry, and detection capabilities.

> **Key Takeaway:** EDR focuses on monitoring, detecting, investigating, and supporting responses to suspicious activity on endpoint devices.

---

## 5. IDS — Intrusion Detection System

### 5.1 What Is IDS?
**IDS** stands for **Intrusion Detection System**.

An IDS monitors network traffic or system activities to identify suspicious behaviour, possible attacks, or security policy violations. Its primary purpose is to detect potentially suspicious activity and generate alerts. A traditional IDS is designed mainly for detection and notification rather than automatically blocking the activity.

### 5.2 Main Functions of IDS
1. **Monitoring:** Observes network traffic or activities on a host (depending on deployment).
2. **Traffic or Activity Analysis:** Examines observed traffic or system activity for known suspicious patterns or unusual behaviour.
3. **Threat Detection:** Compares observed activity against configured rules, signatures, or behavioural patterns.
4. **Alert Generation:** When suspicious activity is identified, generates an alert for security personnel to review and determine further action.

### 5.3 Detection Approaches
Two common IDS detection approaches are **signature-based detection** and **anomaly-based detection**.

#### Signature-Based Detection
Compares observed activity against known threat patterns or signatures (a recognizable pattern associated with known suspicious or malicious activity). If observed activity matches a configured signature, the IDS may generate an alert.
* *Example:* An IDS recognizes a network traffic pattern that matches a known suspicious signature and generates an alert.
* *Limitation:* May not identify previously unknown threats unless suitable signatures or rules are available.

#### Anomaly-Based Detection
Looks for activity that differs significantly from an established **baseline** of normal behaviour (what is considered normal activity within a monitored environment).
* *Example:* A server normally receives a small amount of network traffic during a particular period, but suddenly receives an unusually large amount of traffic. An anomaly-based detection system may identify this as unusual and generate an alert.
* *Limitation:* Unusual activity is not necessarily malicious; legitimate changes in behaviour can also generate alerts.

### 5.4 Types of IDS
Two commonly discussed IDS categories are **NIDS** and **HIDS**.

* **NIDS — Network-Based Intrusion Detection System:** Monitors network traffic to identify potentially suspicious communication, positioned to observe traffic moving through a network segment. Helps identify suspicious network connections, unusual traffic patterns, known malicious traffic signatures, and potential network attacks.
* **HIDS — Host-Based Intrusion Detection System:** Monitors activity on an individual computer or server, examining elements such as system logs, file changes, user activity, system behaviour, and security-related configuration changes.

| Type | Monitoring Focus | Example |
| :--- | :--- | :--- |
| **NIDS** | Network traffic | Suspicious communication between devices. |
| **HIDS** | Activity on an individual host | Unexpected changes to important system files. |

*The important difference is where the monitoring takes place: NIDS focuses on network activity, while HIDS focuses on activity within an individual host.*

### 5.5 Examples of IDS Tools
Commonly used tools include:
* **Snort:** An open-source network intrusion detection and prevention system.
* **Suricata:** Supports network IDS and IPS functions.
* **Zeek:** A network security monitoring platform that produces detailed information about network activity.
* **OSSEC:** A host-based intrusion detection system.

*Their capabilities differ, and not every network security monitoring tool operates in exactly the same way as a traditional signature-based IDS.*

### 5.6 Advantages of IDS
* Monitors network or host activity.
* Identifies potentially suspicious patterns.
* Generates alerts for SOC analysts.
* Supports investigation and security monitoring.
* Can help identify activity that requires further attention.

### 5.7 Limitations of IDS
* A traditional IDS primarily detects and alerts rather than blocking activity.
* It may generate false positives.
* Detection depends on rules, signatures, configuration, and visibility.
* It may not identify every new or previously unknown threat.

> **Key Takeaway:** IDS monitors network or host activity to detect potentially suspicious behaviour and alert security teams.

---

## 6. IPS — Intrusion Prevention System

### 6.1 What Is IPS?
**IPS** stands for **Intrusion Prevention System**.

An IPS monitors network traffic or system activity, identifies potentially malicious behaviour, and can automatically take action to prevent or block detected threats. Its main purpose is not only to detect suspicious activity but also to help prevent it from affecting protected systems.

### 6.2 Main Functions of IPS
1. **Monitoring:** Observes network traffic or system activity.
2. **Inspection:** Examines observed activity to identify potentially suspicious patterns.
3. **Threat Detection:** Compares activity against configured rules, signatures, or behavioural conditions.
4. **Prevention:** When configured to do so, takes action against traffic identified as malicious—such as dropping suspicious packets, blocking certain connections, or preventing traffic that matches configured threat conditions.
5. **Logging and Alert Generation:** Records relevant events and may generate alerts so analysts can review what happened.

### 6.3 How IPS Works
A simplified IPS process:
1. Network traffic reaches the IPS.
2. The IPS inspects the traffic.
3. It checks for activity that matches detection rules.
4. If suspicious activity is identified, it applies its configured prevention policy.
5. It records the event and may generate an alert.

*The exact behaviour depends on the product, deployment, and configuration.*

### 6.4 Understanding False Positives in IPS
False positives are particularly important when discussing IPS. A false positive occurs when legitimate activity is incorrectly identified as suspicious. If an IPS blocks that legitimate activity, users may lose access to a service they need.

* *Example:* An organization's IPS identifies a legitimate application connection as suspicious and blocks it based on a configured rule. The application becomes temporarily unavailable to users until investigation determines the connection was legitimate. This demonstrates why IPS rules must be carefully configured and monitored.

### 6.5 Types of IPS
Common categories include:
* **NIPS — Network-Based Intrusion Prevention System:** Monitors network traffic and can take action to block suspicious traffic.
* **HIPS — Host-Based Intrusion Prevention System:** Operates on an individual computer or server and helps prevent suspicious activity on that host.
* **WIPS — Wireless Intrusion Prevention System:** Monitors wireless environments and can help identify and prevent certain wireless security threats.

### 6.6 Examples of IPS Technologies
Examples include:
* Snort configured for prevention.
* Suricata configured for prevention.
* Cisco Secure Firewall.
* Palo Alto Networks Next-Generation Firewalls.

*Some products combine multiple security capabilities, so the same platform may provide both detection and prevention features.*

### 6.7 Advantages of IPS
* Can block certain suspicious traffic automatically.
* Helps prevent known threats from reaching protected systems.
* Supports network security enforcement.
* Generates records for investigation.
* Can work alongside other security technologies.

### 6.8 Limitations of IPS
* False positives may disrupt legitimate activity.
* Poor configuration can reduce effectiveness.
* Detection depends on rules, signatures, and available information.
* Not every threat can be detected or blocked.
* Prevention actions must be carefully managed.

> **Key Takeaway:** IPS detects potentially malicious activity and can take configured actions to prevent or block it.

---

## 7. Understanding the Difference Between IDS and IPS

IDS and IPS are closely related, but their main responsibilities differ.

| Feature | IDS | IPS |
| :--- | :--- | :--- |
| **Full Name** | Intrusion Detection System | Intrusion Prevention System |
| **Main Purpose** | Detect suspicious activity | Detect and help prevent suspicious activity |
| **Typical Action** | Generate alerts | Generate alerts and potentially block activity |
| **Traffic Handling** | Commonly monitors observed traffic | Commonly positioned to inspect traffic inline |
| **Main Role** | Detection and notification | Detection and prevention |

### 7.1 Understanding Passive Monitoring
A traditional IDS often uses **passive monitoring**, meaning it observes a copy of network traffic without directly controlling the original traffic flow. It can identify suspicious activity and notify the SOC.

### 7.2 Understanding Inline Deployment
An IPS is commonly deployed **inline**, meaning network traffic passes through the IPS as part of its normal route. Because it is positioned in the traffic path, it can inspect traffic and apply prevention actions according to its configuration.

*These are common deployment patterns, not absolute rules for every product.*

### 7.3 Can IDS and IPS Work Together?
Yes. An organization may use both technologies:
* An **IPS** monitors traffic and blocks activity that matches a configured prevention rule.
* An **IDS** independently monitors network traffic and generates alerts about suspicious patterns.
* The **SOC analyst** reviews the records and investigates the activity.

*This provides both prevention capabilities and additional monitoring visibility.*

---

## 8. SOAR — Security Orchestration, Automation and Response

### 8.1 What Is SOAR?
**SOAR** stands for **Security Orchestration, Automation and Response**.

SOAR platforms help SOC teams coordinate security tools, automate repetitive tasks, and manage incident response workflows. The purpose is to improve efficiency and consistency during security operations.

A SOC may receive many alerts from different security tools. Manually collecting information and performing the same administrative tasks for every alert can consume significant time. SOAR helps coordinate these activities through predefined workflows.

### 8.2 Understanding the Three Components of SOAR

1. **Security Orchestration:** Coordinating different security tools and systems so they can work together. For example, a SOAR platform may connect to a SIEM platform, an EDR platform, a ticketing system, an email notification system, and threat intelligence services so relevant information can move between systems in an organized way.
2. **Security Automation:** Using predefined instructions to perform tasks automatically—such as collecting information about an account, retrieving related alert details, creating an incident record, assigning a case to an analyst, sending notifications, or gathering relevant information from connected security tools. Automation can reduce repetitive manual work.
3. **Security Response:** Coordinating actions taken to address potential or confirmed security incidents. A SOAR platform may support approved response procedures and, depending on the platform, permissions, and organizational policy, initiate certain response actions automatically. *Sensitive actions should have appropriate safeguards and authorization.*

### 8.3 What Is a SOAR Playbook?
A **playbook** is a predefined sequence of steps designed to handle a particular alert or security situation. It helps ensure that common tasks are performed consistently.

#### Example: Suspicious Login Playbook
Imagine a SIEM generates an alert about suspicious login activity. A SOAR playbook may:
1. Receive the alert.
2. Collect the affected account information.
3. Retrieve related login records.
4. Check for associated alerts.
5. Create an incident record.
6. Notify the SOC team.
7. Assign the case to an analyst.
8. Request appropriate approval before a sensitive response action.

*The playbook helps organize the workflow. The analyst still reviews the evidence and makes decisions that require human judgment.*

### 8.4 How SOAR Works With Other Tools
Consider this simplified workflow:
1. A SIEM generates a security alert.
2. SOAR receives the alert.
3. SOAR retrieves related information from connected tools.
4. SOAR organizes the information.
5. SOAR creates an incident record.
6. SOAR notifies the SOC analyst.
7. The analyst investigates and determines the appropriate next step.

*This process can reduce the time spent gathering information manually.*

### 8.5 Examples of SOAR Platforms
Examples include:
* Splunk SOAR.
* IBM Security QRadar SOAR.
* Palo Alto Cortex XSOAR.
* Microsoft Sentinel automation capabilities using playbooks and Azure Logic Apps.

*Note: Microsoft Sentinel is primarily a SIEM and security analytics platform that also provides automation and orchestration capabilities.*

### 8.6 Advantages of SOAR
* Reduces repetitive manual tasks.
* Improves workflow consistency.
* Helps coordinate different security tools.
* Can speed up information gathering.
* Supports incident documentation.
* Helps analysts manage large numbers of alerts.

### 8.7 Limitations of SOAR
* Poorly configured playbooks may perform inappropriate actions.
* Automation depends on correct rules and integrations.
* Some response actions require human approval.
* Integration problems may affect workflows.
* Automation does not replace investigation and judgment.

> **Key Takeaway:** SOAR coordinates security tools and automates approved workflows to help SOC teams handle security operations more efficiently.

---

## 9. Understanding the Difference Between SIEM and SOAR

SIEM and SOAR are sometimes confused because they can work together, but they have different primary responsibilities.

| Feature | SIEM | SOAR |
| :--- | :--- | :--- |
| **Full Name** | Security Information and Event Management | Security Orchestration, Automation and Response |
| **Main Purpose** | Collect and analyze security information | Coordinate tools and automate workflows |
| **Main Activities** | Log collection, correlation, analysis, alert generation | Automation, orchestration, playbook execution, response coordination |
| **Typical Output** | Security alerts and centralized visibility | Coordinated workflows and automated tasks |
| **Human Role** | Analysts investigate alerts | Analysts oversee workflows and make necessary decisions |

> **Easy Way to Remember:**
> * **SIEM:** Collects and analyzes security information.
> * **SOAR:** Coordinates tools and automates security workflows.
>
> A SIEM can identify suspicious activity and generate an alert. A SOAR platform can receive that alert and automate approved follow-up tasks.

---

## 10. How the Five SOC Technologies Work Together

The five technologies are most useful when their roles are understood as parts of a wider security operation.

Consider this fictional organization: **BluePeak Technologies** has employee laptops, internal servers, a business network, user accounts, and security monitoring systems, and uses **SIEM**, **EDR**, **IDS**, **IPS**, and **SOAR**.

### 10.1 Example Scenario
An employee's laptop begins showing unusual application activity:

1. **Step 1: EDR Detects Endpoint Activity** — Monitors the laptop, identifies suspicious behaviour, and generates an alert containing information about the device and activity.
2. **Step 2: IDS Monitors Network Activity** — Monitors network traffic, identifies a potentially suspicious communication pattern, and generates an alert for the SOC.
3. **Step 3: IPS Applies Prevention Rules** — Identifies traffic matching a configured prevention rule, blocks the traffic according to its policy, and records the event.
4. **Step 4: SIEM Collects and Correlates Information** — Receives relevant information from EDR, IDS, IPS, and other systems/security devices, correlates related events, and provides centralized visibility.
5. **Step 5: SOAR Coordinates the Workflow** — Receives the relevant alert or incident information, gathers additional information, creates an incident record, notifies the SOC team, assigns the case, and organizes the investigation workflow.
6. **Step 6: SOC Analyst Investigates** — Reviews the available information, evaluates the evidence, and determines the appropriate next steps. Any sensitive response actions follow organizational policy and authorization requirements.

### 10.2 Summary of Each Technology's Role

| Technology | Main Focus | Primary Responsibility |
| :--- | :--- | :--- |
| **SIEM** | Security information from multiple sources | Collect, analyze, correlate, and generate alerts. |
| **EDR** | Endpoint devices | Monitor, detect, investigate, and support endpoint response. |
| **IDS** | Network or host activity | Detect suspicious activity and generate alerts. |
| **IPS** | Network or host activity | Detect and potentially prevent suspicious activity. |
| **SOAR** | Security workflows and connected tools | Coordinate tools and automate approved tasks. |

> **Important Observation:**
> These technologies do not replace one another; they provide different capabilities that can complement each other:
> * A **SIEM** does not replace **EDR**.
> * **EDR** does not replace network monitoring.
> * **IDS** does not perform the same prevention role as an **IPS**.
> * **SOAR** does not replace the need for analysts to investigate and make decisions.

---

## 11. Important Terminology

| Term | Definition |
| :--- | :--- |
| **SOC Tool** | A technology used to support security monitoring, detection, investigation, or response. |
| **Log** | A record of activity or an event. |
| **Log Collection** | Gathering records from different systems. |
| **Log Aggregation** | Bringing logs together in a centralized location. |
| **Event Correlation** | Examining related events to identify meaningful patterns or relationships. |
| **Endpoint** | A device connected to an organization's technology environment. |
| **SIEM** | Security Information and Event Management. |
| **EDR** | Endpoint Detection and Response. |
| **IDS** | Intrusion Detection System. |
| **IPS** | Intrusion Prevention System. |
| **SOAR** | Security Orchestration, Automation and Response. |
| **NIDS** | Network-Based Intrusion Detection System. |
| **HIDS** | Host-Based Intrusion Detection System. |
| **NIPS** | Network-Based Intrusion Prevention System. |
| **HIPS** | Host-Based Intrusion Prevention System. |
| **WIPS** | Wireless Intrusion Prevention System. |
| **Signature-Based Detection** | Detection based on matching known threat patterns or signatures. |
| **Anomaly-Based Detection** | Detection based on identifying deviations from established normal behaviour. |
| **Playbook** | A predefined sequence of steps for handling a particular security situation. |
| **Automation** | Using predefined instructions to perform tasks automatically. |
| **Orchestration** | Coordinating multiple tools or systems to work together. |
| **Packet** | A formatted unit of data transmitted across a network. |

---

## 12. Review Exercises

Use these exercises to test your understanding:

1. Explain why a SOC needs different security tools.
2. What is a log, and why is it useful to a SOC analyst?
3. Explain the main purpose of a SIEM platform.
4. Describe the four major SIEM activities covered in this lesson.
5. What is event correlation?
6. Explain the main purpose of EDR.
7. What is the difference between EDR and SIEM?
8. Explain the difference between NIDS and HIDS.
9. What is the difference between signature-based and anomaly-based detection?
10. Explain the difference between IDS and IPS.
11. What is the purpose of inline deployment for an IPS?
12. Explain the three components of SOAR.
13. What is a SOAR playbook?
14. Explain the difference between SIEM and SOAR.
15. Describe how SIEM, EDR, IDS, IPS, and SOAR can work together.

---

## 13. Completion Checklist

### Introduction to SOC Tools
* [ ] I understand why SOC teams use different security tools.
* [ ] I can explain what logs are.
* [ ] I can explain what endpoints are.
* [ ] I can identify the main security tool categories covered in this lesson.

### SIEM
* [ ] I can explain what SIEM means.
* [ ] I understand log collection.
* [ ] I understand log aggregation.
* [ ] I understand event correlation.
* [ ] I can explain how SIEM generates alerts.
* [ ] I understand that SIEM supports but does not replace analyst judgment.

### EDR
* [ ] I can explain what EDR means.
* [ ] I understand how EDR monitors endpoints.
* [ ] I can identify examples of endpoint activity EDR may detect.
* [ ] I understand how EDR supports investigation and response.
* [ ] I can distinguish EDR from SIEM.

### IDS
* [ ] I can explain what IDS means.
* [ ] I understand the purpose of IDS.
* [ ] I can explain signature-based detection.
* [ ] I can explain anomaly-based detection.
* [ ] I can distinguish NIDS from HIDS.

### IPS
* [ ] I can explain what IPS means.
* [ ] I understand how IPS can prevent suspicious activity.
* [ ] I can distinguish IDS from IPS.
* [ ] I understand the basic idea of passive monitoring and inline deployment.
* [ ] I understand why false positives matter in IPS.

### SOAR
* [ ] I can explain what SOAR means.
* [ ] I understand orchestration.
* [ ] I understand automation.
* [ ] I understand response coordination.
* [ ] I can explain what a playbook is.
* [ ] I understand why human oversight remains important.

### Integration
* [ ] I can explain how SIEM and SOAR work together.
* [ ] I can explain how EDR and SIEM can work together.
* [ ] I can describe how all five technologies can contribute to SOC operations.

---

## 14. Lesson Summary

SOC teams use different security technologies to monitor organizational systems, detect suspicious activity, investigate potential threats, and coordinate responses.

The five technologies covered in this lesson are:
* **SIEM — Security Information and Event Management:** Collects and analyzes security information from multiple sources, correlates events, and generates alerts.
* **EDR — Endpoint Detection and Response:** Monitors endpoint devices, detects suspicious activity, and supports investigation and response.
* **IDS — Intrusion Detection System:** Monitors network or host activity to identify suspicious behaviour and generate alerts.
* **IPS — Intrusion Prevention System:** Monitors activity, identifies potentially malicious behaviour, and can take configured actions to block or prevent it.
* **SOAR — Security Orchestration, Automation and Response:** Coordinates security tools, automates repetitive tasks, and manages approved security workflows.

These technologies have different responsibilities but can work together. The SIEM provides centralized security visibility, EDR focuses on endpoints, IDS detects suspicious activity, IPS can prevent certain threats, and SOAR coordinates workflows.

SOC analysts remain important because tools require proper configuration, monitoring, investigation, and human judgment.

> **Overall Takeaway:** Understanding what each security tool does, what it does not do, and how it works with other tools is essential for anyone preparing to work in a Security Operations Center.

---

* **Lesson:** Week 1 — Day 2, Topic 3
* **Title:** SOC Tools and Technologies
* **Status:** Completed
