# OSI and TCP/IP Models

## Week 3 — Day 1, Topic 5: OSI and TCP/IP Models

## Introduction

Network communication involves several tasks: transmitting signals, moving data across local networks, routing it between networks, delivering it to the correct application, and interpreting the information.

The OSI and TCP/IP models organize these networking functions into layers. They help learners and professionals understand how communication works and where a problem may occur.

## Learning objectives

- Explain the purpose of the OSI model.
- Identify its seven layers in order.
- Explain the four layers of the TCP/IP model.
- Understand the broad relationship between the two models.
- Connect the models to SOC investigations.

## 1. The OSI model

OSI stands for **Open Systems Interconnection**. It is a conceptual framework containing seven layers.

From lowest to highest:

### Layer 1 — Physical

The Physical layer concerns the transmission of raw bits over a physical or wireless medium.

Examples of concerns include cables, connectors, radio signals, and electrical or optical transmission.

A physical cable or signal problem can affect communication at this layer.

### Layer 2 — Data Link

The Data Link layer supports communication across a local network link.

It deals with frames and MAC addresses. Ethernet and Wi-Fi include data-link functions.

A local network communication issue may involve this layer.

### Layer 3 — Network

The Network layer handles logical addressing and routing between networks.

IP operates at this layer.

Routers use network-layer information to forward packets toward their destinations.

### Layer 4 — Transport

The Transport layer supports communication between endpoints and applications.

TCP and UDP operate at this layer. Port numbers help identify the relevant application or service endpoint.

TCP provides ordered, reliable delivery mechanisms. UDP does not provide TCP-style delivery and ordering guarantees.

### Layer 5 — Session

The Session layer concerns establishing, managing, and ending communication sessions.

It is a conceptual layer in the OSI model. In practical network stacks, session-related functions may be handled across different protocols and application components.

### Layer 6 — Presentation

The Presentation layer concerns how data is represented, formatted, translated, compressed, or protected through encryption.

These functions help ensure that communicating systems can interpret data appropriately.

### Layer 7 — Application

The Application layer provides network services used by applications.

Examples of application-layer protocols include HTTP, HTTPS, DNS, SMTP, and FTP.

It does not simply mean the visible application itself; it refers to network services and protocols used by applications.

## 2. OSI layers in order

| Layer | Name | Main concern | Examples or concepts |
|---|---|---|---|
| 7 | Application | Network services for applications | HTTP, DNS, SMTP |
| 6 | Presentation | Data format, translation, encryption, compression | Data representation |
| 5 | Session | Managing communication sessions | Session functions |
| 4 | Transport | End-to-end transport and ports | TCP, UDP |
| 3 | Network | Logical addressing and routing | IP, routers |
| 2 | Data Link | Local link communication | MAC addresses, Ethernet, Wi-Fi |
| 1 | Physical | Transmission of bits | Cables, radio signals |

## 3. Encapsulation and decapsulation

When data is sent, each layer adds or uses information needed for its part of communication. This process is commonly described as **encapsulation**.

At the receiving side, the corresponding layers process the information and pass the data upward. This is commonly described as **decapsulation**.

The exact details depend on the protocol and technology, but the layered model gives a useful way to understand the process.

## 4. The TCP/IP model

TCP/IP stands for **Transmission Control Protocol/Internet Protocol**. It describes the practical protocol architecture used for internet communication.

A common four-layer representation is:

### 1. Network Access

This layer covers local network communication and access to the transmission medium.

Examples include Ethernet, Wi-Fi, and MAC addressing.

### 2. Internet

This layer handles logical addressing and routing between networks.

IP and ICMP are examples associated with this layer.

### 3. Transport

This layer provides communication between endpoints and application processes.

TCP and UDP are examples. Port numbers are used at this layer.

### 4. Application

This layer includes protocols that provide network services to applications.

Examples include HTTP, HTTPS, DNS, SMTP, and DHCP.

## 5. Mapping OSI to TCP/IP

The models use different numbers of layers. A common teaching comparison is:

| OSI model | TCP/IP model |
|---|---|
| Application, Presentation, Session | Application |
| Transport | Transport |
| Network | Internet |
| Data Link, Physical | Network Access |

This is a conceptual mapping. The models are not identical, and real protocol functions do not always fit into perfectly separate boxes.

## 6. Why are these models useful?

They provide a structured way to discuss network communication and troubleshoot problems.

For example:

- A damaged cable may indicate a Physical-layer issue.
- A local MAC-address or Ethernet problem may involve the Data Link layer.
- An IP routing problem may involve the Network layer.
- A blocked or unexpected port may involve Transport-layer communication.
- A DNS or HTTP issue may involve Application-layer protocols.

## SOC Analyst connection

A SOC Analyst may use layered thinking when reviewing:

- Suspicious source or destination IP addresses.
- Unexpected ports or protocols.
- DNS requests to unfamiliar domains.
- Unusual HTTP or HTTPS communication.
- Network access involving unfamiliar devices.

The models help organize an investigation; they do not by themselves prove that activity is malicious.

## Key terms

| Term | Meaning |
|---|---|
| OSI | Open Systems Interconnection; a seven-layer conceptual model. |
| TCP/IP | Transmission Control Protocol/Internet Protocol; practical internet protocol architecture. |
| Layer | A group of related networking functions. |
| Encapsulation | Adding or associating protocol information as data moves through layers. |
| Decapsulation | Processing and removing protocol information at the receiving side. |
| IP address | Logical address used to identify an interface on an IP network. |
| MAC address | Address used for local network communication. |
| Port | Logical endpoint used to identify an application or service communication endpoint. |

## Review exercises

1. List the seven OSI layers from Layer 1 to Layer 7.
2. Which OSI layer is associated with IP routing?
3. Which OSI layer is associated with TCP and UDP?
4. Name the four TCP/IP layers.
5. Explain why layered models help with troubleshooting.

## Knowledge check

**1. How many layers are in the OSI model?**

A. Four.  
B. Seven.  
C. Five.  
D. Eight.

**2. Which OSI layer is associated with IP addressing and routing?**

A. Physical.  
B. Data Link.  
C. Network.  
D. Presentation.

**3. Which OSI layer is associated with TCP and UDP?**

A. Transport.  
B. Session.  
C. Application.  
D. Physical.

**4. Which is the correct four-layer TCP/IP model?**

A. Physical, Data Link, Session, Application.  
B. Network, Presentation, Session, Transport.  
C. Router, Switch, Firewall, Modem.  
D. Network Access, Internet, Transport, Application.

**5. Why are networking models useful?**

A. They guarantee that networks cannot fail.  
B. They replace the need for protocols.  
C. They provide a structured way to understand and troubleshoot communication.  
D. They automatically block malicious traffic.

## Completion checklist

- [ ] I can explain the purpose of the OSI model.
- [ ] I can name all seven OSI layers in order.
- [ ] I can describe the four TCP/IP layers.
- [ ] I understand the broad mapping between the models.
- [ ] I can connect layered thinking to basic SOC investigations.
