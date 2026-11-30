# Networking Devices

## Week 3 — Day 1, Topic 2: Networking Devices

## Introduction

Networks depend on devices that connect computers, move data, provide wireless access, and help control communication.

Understanding what each device does helps a SOC Analyst interpret network diagrams, alerts, and investigation evidence.

## Learning objectives

- Explain the purpose of common networking devices.
- Distinguish routers from switches.
- Understand the roles of access points, modems, firewalls, hubs, and network interface cards.
- Connect networking devices to basic security monitoring.

## 1. Router

A **router** connects different networks and directs data between them.

For example, a home router commonly connects a home network to an internet service provider's network.

A router uses routing information, including routing tables, to determine where network traffic should go.

**Remember:** A router primarily connects networks and forwards packets between them.

## 2. Switch

A **switch** connects devices within a local area network (LAN).

It commonly forwards Ethernet frames using MAC addresses. A switch learns which MAC addresses are reachable through which ports and uses that information to forward traffic.

For example, office computers and printers may connect to the same network switch.

**Remember:** A switch commonly connects devices within a LAN.

## 3. Hub

A **hub** is a basic networking device that repeats incoming data to all other connected ports.

It does not intelligently forward traffic based on destination MAC addresses.

Hubs are largely outdated and have mostly been replaced by switches.

## 4. Modem

A **modem** connects a customer's network to the communication infrastructure of an internet service provider.

The exact technology depends on the service, such as cable, DSL, or another access method.

A modem and router may be separate devices or combined in one unit.

## 5. Wireless Access Point

A **wireless access point (AP)** allows wireless devices to connect to a network using Wi-Fi.

For example, a laptop or phone can connect wirelessly through an access point instead of using an Ethernet cable.

An access point provides wireless network access; it is not necessarily the device that routes traffic between different networks.

## 6. Firewall

A **firewall** monitors and controls network traffic according to configured security rules.

Depending on its type and configuration, it may allow, deny, or otherwise control connections.

Example: A company may configure a firewall to restrict incoming connections to an internal server.

Firewalls are an important defensive control, but they do not replace other security measures.

## 7. Network Interface Card (NIC)

A **Network Interface Card (NIC)** is the hardware or built-in interface that allows a device to connect to a network.

A NIC may support wired Ethernet or wireless communication. Network interfaces have MAC addresses used in local network communication.

## Quick comparison

| Device | Main purpose |
|---|---|
| Router | Connects different networks and directs traffic between them. |
| Switch | Connects devices within a LAN and forwards frames using MAC addresses. |
| Hub | Repeats received data to all other connected ports. |
| Modem | Connects to an ISP's communication infrastructure. |
| Wireless access point | Provides Wi-Fi access to a network. |
| Firewall | Controls traffic according to security rules. |
| NIC | Provides a device with a network connection. |

## SOC Analyst connection

Understanding devices helps an analyst interpret where activity may be occurring.

For example:

- A router may provide information about traffic moving between networks.
- A switch connects local devices and may support network segmentation.
- A firewall may record allowed or blocked connections.
- A wireless access point may be relevant when investigating an unfamiliar wireless device.
- A NIC provides the network interface through which a device communicates.

The precise information available depends on the device, configuration, and logging setup.

## Key terms

| Term | Meaning |
|---|---|
| Router | Device that connects networks and forwards packets. |
| Switch | Device that connects LAN devices and forwards frames. |
| Hub | Device that repeats incoming data to other ports. |
| Modem | Device that connects to an ISP access network. |
| Access point | Device that provides wireless network access. |
| Firewall | Security control that manages network traffic using rules. |
| NIC | Network interface that connects a device to a network. |
| MAC address | Address used to identify a network interface on a local network. |
| Routing table | Information a router uses to help decide where to forward packets. |

## Review exercises

1. Explain the difference between a router and a switch.
2. Why are hubs considered outdated compared with switches?
3. What does a wireless access point provide?
4. What is the purpose of a firewall?
5. What role does a NIC play?

## Knowledge check

**1. Which device connects different networks and directs traffic between them?**

A. Hub.  
B. Router.  
C. NIC.  
D. Printer.

**2. Which device commonly connects devices within a LAN and forwards frames using MAC addresses?**

A. Modem.  
B. Firewall.  
C. Switch.  
D. Router.

**3. What does a traditional hub do with incoming data?**

A. Repeats it to all other connected ports.  
B. Routes it between different networks.  
C. Encrypts it.  
D. Assigns user permissions.

**4. Which device provides wireless access to a network?**

A. Modem.  
B. Hub.  
C. Firewall.  
D. Wireless access point.

**5. What is the primary purpose of a firewall?**

A. To print documents.  
B. To monitor and control network traffic according to rules.  
C. To assign a MAC address to every person.  
D. To replace every network device.

## Completion checklist

- [ ] I can explain the purpose of a router.
- [ ] I can explain the purpose of a switch.
- [ ] I can distinguish a hub from a switch.
- [ ] I understand the roles of a modem and wireless access point.
- [ ] I can explain what a firewall and NIC do.
