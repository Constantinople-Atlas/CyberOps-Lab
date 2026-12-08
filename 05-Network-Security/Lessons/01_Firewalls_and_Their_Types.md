# Firewalls and Their Types

## Introduction

A firewall is a security control that monitors network traffic and applies rules to decide whether traffic should be allowed or blocked. Firewalls help protect individual devices, servers, and entire networks from unwanted or unauthorised communication.

A firewall does not automatically identify every attack. It makes decisions using configured rules and available connection context. For this reason, firewall controls are usually combined with endpoint protection, intrusion detection, monitoring, and security procedures.

## Core terminology

- **Network traffic:** Data moving between devices or systems.
- **Source:** The system sending the traffic.
- **Destination:** The system receiving the traffic.
- **IP address:** A network address used to identify an endpoint.
- **Port:** A number used by transport protocols to direct traffic to an application or service.
- **Protocol:** Rules that define how network communication works, such as TCP or UDP.
- **Rule:** A configured condition and action used by the firewall.
- **Allow:** Permit traffic that matches the rule.
- **Deny/block:** Prevent traffic that matches the rule.

## How firewall rules work

A rule may consider:
1. Source IP address or range.
2. Destination IP address or range.
3. Protocol, such as TCP or UDP.
4. Source or destination port.
5. Network profile or interface.
6. Application or service, where supported.
7. The action to take: allow, block, or another configured response.

For example, a rule might allow a particular approved application to communicate using TCP to a specified service. A rule that allows traffic broadly may deserve review because it can permit more communication than necessary.

A firewall's `Allow` event means the firewall permitted matching traffic. It does **not** prove that the destination application accepted the connection, that a user authenticated successfully, or that data was accessed.

## Common firewall types

### Packet-filtering firewall

Checks packet information such as IP addresses, ports, and protocols against rules. It is relatively simple, but basic packet filtering has limited awareness of application context and connection state.

### Stateful inspection firewall

Tracks connection state and evaluates traffic in the context of recognised connections. This gives it more context than a basic stateless packet filter.

### Proxy or application-level firewall

Acts as an intermediary for supported application communication. It can inspect application-layer information, depending on its configuration and supported protocols.

### Next-generation firewall (NGFW)

Combines traditional firewall controls with additional capabilities such as application awareness, intrusion prevention, and threat intelligence features. Exact capabilities vary by product and configuration.

## Host-based and network-based firewalls

- **Host-based firewall:** Runs on an individual endpoint or server and controls traffic to and from that device.
- **Network-based firewall:** Protects a network boundary or segment and controls traffic passing through it.

Both are useful. A network firewall can control traffic between network areas, while a host firewall can provide protection close to the device.

## Firewall logs and SOC investigations

Firewall logs may record timestamps, source and destination addresses, ports, protocols, rule names, actions, and interfaces. A SOC analyst can use these records to investigate unusual connections or determine whether a firewall permitted or blocked traffic.

A sound investigation correlates firewall evidence with other sources, such as:
- Endpoint Detection and Response (EDR) alerts.
- Operating-system and authentication logs.
- DNS records.
- IDS/IPS alerts.
- Proxy or application logs.
- Asset inventory and approved change records.

## Common mistakes

- Treating an `Allow` event as proof of successful access.
- Assuming a port number proves which application was used.
- Assuming every allowed connection is safe.
- Assuming every blocked connection is malicious.
- Creating broad rules without a documented business need.
- Forgetting that host-based and network-based firewalls protect different points.

## Knowledge check

1. What is the main purpose of a firewall?
   - A. To guarantee that every file is safe
   - B. To apply rules to network traffic
   - C. To replace all endpoint security tools
   - D. To create user passwords

2. Which item identifies the transport protocol used by traffic?
   - A. Protocol
   - B. Username
   - C. File extension
   - D. Screen resolution

3. What does a firewall `Allow` log establish?
   - A. The user successfully logged in
   - B. The destination file was opened
   - C. Matching traffic was permitted by the firewall
   - D. The connection was harmless

4. Which firewall type tracks connection state?
   - A. Stateful inspection
   - B. Basic stateless filtering
   - C. Password manager
   - D. File integrity monitor

5. What is a host-based firewall designed to protect?
   - A. Only a company's internet provider
   - B. An individual endpoint or server
   - C. Every network in the world
   - D. Only web browser bookmarks

## Answer key

1. B
2. A
3. C
4. A
5. B

## Completion checklist

- [ ] I can explain what a firewall does.
- [ ] I can identify source, destination, protocol, port, and action.
- [ ] I can distinguish common firewall types.
- [ ] I understand the difference between host-based and network-based firewalls.
- [ ] I know why firewall logs need to be correlated with other evidence.
