# Common Networking Protocols

## Week 3 — Day 1, Topic 6: Common Networking Protocols

## Introduction

A **network protocol** is a set of rules that devices and applications follow to communicate.

Protocols define matters such as message formats, addressing, connection behaviour, and how information is exchanged.

SOC Analysts need to recognize common protocols because network alerts and logs often identify communication by protocol and port.

## Learning objectives

- Define a network protocol and a port.
- Recognize common networking protocols and their purposes.
- Recall commonly used port numbers.
- Understand basic TCP and UDP differences.
- Avoid treating a port number alone as proof of malicious activity.

## 1. What is a port?

A **port** is a logical communication endpoint used by networked applications and services.

Port numbers help a device direct incoming transport-layer data to the appropriate application or service.

TCP and UDP port numbers range from 0 to 65535.

Common port ranges are:

| Range | Common name |
|---|---|
| 0–1023 | Well-known ports |
| 1024–49151 | Registered ports |
| 49152–65535 | Dynamic/private or ephemeral ports |

These ranges help organize port assignments. Actual application configurations can vary.

## 2. Common protocols

### HTTP — Hypertext Transfer Protocol

HTTP is used for communication between web clients and web servers.

- Common default port: TCP 80.
- HTTP does not provide built-in transport encryption by itself.

Because ordinary HTTP does not protect the communication with TLS, sensitive information should not be sent over an unprotected HTTP connection.

### HTTPS — HTTP Secure

HTTPS is HTTP protected using TLS.

- Common default port: TCP 443.
- TLS helps provide encryption, integrity protection, and server authentication when correctly configured.

HTTPS helps protect communication, but the presence of HTTPS does not automatically prove that a website or its operator is trustworthy.

### DNS — Domain Name System

DNS helps translate domain names into information such as IP addresses.

For example, a device may use DNS to find the IP address associated with a website's domain name.

- Common port: 53.
- DNS commonly uses UDP; TCP is also used in relevant circumstances.

SOC Analysts may investigate unusual DNS requests, unexpected domains, or patterns that differ from normal organizational activity.

### DHCP — Dynamic Host Configuration Protocol

DHCP automatically provides network configuration to devices.

This may include an IP address, default gateway, and DNS server information.

Common ports:

- UDP 67: DHCP server.
- UDP 68: DHCP client.

### FTP — File Transfer Protocol

FTP is used to transfer files.

Traditional FTP is not encrypted by default.

Common ports:

- TCP 21: control connection.
- TCP 20: traditionally used for data in active-mode FTP.

Secure alternatives include SFTP and FTPS. They are different technologies: SFTP operates over SSH, while FTPS adds TLS protection to FTP.

### SSH — Secure Shell

SSH provides secure remote access and command-line communication.

- Common default port: TCP 22.

Administrators may use SSH to manage remote systems. Repeated unexpected login failures may be relevant to a SOC investigation.

### SMTP — Simple Mail Transfer Protocol

SMTP is used to send or relay email.

Common ports include:

- TCP 25: mail transfer between servers.
- TCP 587: message submission, commonly using STARTTLS.
- TCP 465: message submission using implicit TLS.

The exact use depends on the mail service and configuration.

### TCP — Transmission Control Protocol

TCP is a transport-layer protocol that provides reliable, ordered delivery mechanisms.

It uses features such as sequencing, acknowledgements, and retransmissions.

TCP is connection-oriented.

### UDP — User Datagram Protocol

UDP is a transport-layer protocol that sends datagrams without TCP-style connection establishment and delivery/order guarantees.

It is commonly used where low overhead or application-managed timing and recovery are useful.

## 3. TCP compared with UDP

| Feature | TCP | UDP |
|---|---|---|
| Communication style | Connection-oriented | Connectionless |
| Built-in reliable, ordered delivery | Yes | No TCP-style guarantee |
| Acknowledgements and retransmission | Supported | Not provided as TCP does |
| Common examples | HTTP/HTTPS in traditional deployments, SSH, SMTP | DNS queries commonly, DHCP |

Some protocols can use different transports in particular versions or configurations. Always interpret protocol and port information in context.

## 4. Common ports summary

| Protocol/service | Common port(s) | Purpose |
|---|---:|---|
| HTTP | TCP 80 | Web communication |
| HTTPS | TCP 443 | Web communication protected by TLS |
| DNS | 53 (UDP and TCP) | Domain name resolution |
| DHCP | UDP 67 and 68 | Automatic network configuration |
| FTP | TCP 21; TCP 20 traditionally in active mode | File transfer |
| SSH | TCP 22 | Secure remote access |
| SMTP | TCP 25, 587, 465 | Sending or submitting email |

These are common defaults, not proof that a particular service is running. Services can be configured to use other ports.

## 5. SOC Analyst connection

Protocol and port information helps an analyst understand the kind of communication represented by an alert.

Examples:

- Unusual DNS requests may deserve investigation.
- Repeated SSH login failures may indicate attempted unauthorized access.
- Unexpected outbound connections may require review.
- A connection using TCP 443 is not automatically safe or malicious.

A port number alone does not establish what an application is doing or whether the activity is malicious. Analysts correlate it with destination, source, device, user, time, application, and other evidence.

## Key terms

| Term | Meaning |
|---|---|
| Protocol | Rules that govern communication. |
| Port | Logical endpoint used by an application or service. |
| HTTP | Protocol for web communication. |
| HTTPS | HTTP protected using TLS. |
| DNS | System that helps resolve domain names. |
| DHCP | Protocol for automatically providing network configuration. |
| FTP | Traditional file-transfer protocol. |
| SSH | Secure remote access protocol. |
| SMTP | Protocol used to send or relay email. |
| TCP | Transport protocol with reliable, ordered delivery mechanisms. |
| UDP | Connectionless transport protocol without TCP-style delivery guarantees. |
| TLS | Protocol that provides cryptographic protection for communication. |

## Review exercises

1. Explain what a network protocol is.
2. What is the purpose of a port?
3. What is the difference between HTTP and HTTPS?
4. What does DNS do?
5. Explain one important difference between TCP and UDP.
6. Why should a SOC Analyst not decide that traffic is malicious based only on a port number?

## Knowledge check

**1. Which protocol is used to resolve domain names?**

A. FTP.  
B. DNS.  
C. SMTP.  
D. SSH.

**2. What is the common default port for HTTPS?**

A. 21.  
B. 22.  
C. 443.  
D. 53.

**3. Which protocol provides reliable, ordered delivery mechanisms?**

A. TCP.  
B. UDP.  
C. DHCP.  
D. DNS.

**4. Which protocol is commonly used for secure remote access?**

A. HTTP.  
B. FTP.  
C. SMTP.  
D. SSH.

**5. Does seeing a particular port number prove that network activity is malicious?**

A. Yes, every non-standard port is malicious.  
B. No, the analyst must examine the communication and its context.  
C. Yes, every connection to port 443 is safe.  
D. No, port information is never useful.

## Completion checklist

- [ ] I can define a protocol and a port.
- [ ] I recognize HTTP, HTTPS, DNS, DHCP, FTP, SSH, and SMTP.
- [ ] I know the common ports covered in this lesson.
- [ ] I can explain the basic difference between TCP and UDP.
- [ ] I understand that port numbers must be interpreted in context.
