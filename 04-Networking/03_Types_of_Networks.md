# Types of Networks

## Week 3 — Day 1, Topic 3: Types of Networks

## Introduction

Networks can be grouped according to the area they cover, the devices they connect, or the way they provide access.

Knowing common network types helps a SOC Analyst understand the environment being monitored and the boundaries within which devices communicate.

## Learning objectives

- Explain PAN, LAN, MAN, and WAN.
- Understand WLAN as a wireless form of LAN.
- Explain what a VPN does.
- Avoid confusing network coverage categories with network access technologies.

## 1. Personal Area Network (PAN)

A **Personal Area Network (PAN)** connects personal devices over a short range, often around one person.

Example: A phone communicating with wireless earbuds over Bluetooth.

PANs are generally small and designed for nearby personal devices.

## 2. Local Area Network (LAN)

A **Local Area Network (LAN)** connects devices within a limited geographical area.

Examples include:

- A home network.
- A school computer laboratory.
- An office network.
- A small building network.

A LAN allows connected devices to communicate and share resources.

## 3. Metropolitan Area Network (MAN)

A **Metropolitan Area Network (MAN)** connects networks across a city or metropolitan area.

It covers a larger area than a typical LAN but is generally smaller than a WAN.

Example: An organization connecting several locations across one city through a metropolitan network service.

## 4. Wide Area Network (WAN)

A **Wide Area Network (WAN)** connects networks over large geographical distances, such as between cities, countries, or continents.

The internet is the best-known example of a global network of interconnected networks.

An organization may use WAN connectivity to link offices in different locations.

## 5. Wireless Local Area Network (WLAN)

A **Wireless Local Area Network (WLAN)** is a LAN that uses wireless communication, commonly Wi-Fi, to connect devices.

Example: Phones and laptops connecting to a home Wi-Fi network.

A WLAN is a type of LAN; the term highlights that devices connect wirelessly.

## 6. Virtual Private Network (VPN)

A **Virtual Private Network (VPN)** creates a protected connection, often an encrypted tunnel, over an existing network.

Organizations may use VPNs to allow authorized employees to connect to internal resources remotely.

A VPN is not a geographical coverage category like PAN, LAN, MAN, or WAN. It describes a way to create a protected network connection over another network.

## Comparison table

| Network type | Typical scope or purpose | Example |
|---|---|---|
| PAN | Very short range around a person | Phone connected to Bluetooth earbuds |
| LAN | Limited area such as a home or office | Office computer network |
| MAN | City or metropolitan area | Networks linking sites across a city |
| WAN | Large geographical distances | Network connecting offices in different countries |
| WLAN | Wireless local area network | Home Wi-Fi |
| VPN | Protected connection over an existing network | Employee remote access to company resources |

## SOC Analyst connection

Network type and scope help an analyst understand where a device is connected and what kind of communication may be expected.

Examples:

- An unfamiliar device on a company WLAN may require investigation.
- A remote employee may connect through an authorized VPN.
- Traffic between offices may travel across a WAN.
- Bluetooth connections may be relevant to a device-level investigation.

An analyst should compare activity with the organization's approved network design and access policies.

## Key terms

| Term | Meaning |
|---|---|
| PAN | Personal Area Network; connects nearby personal devices. |
| LAN | Local Area Network; connects devices in a limited area. |
| MAN | Metropolitan Area Network; spans a city or metropolitan area. |
| WAN | Wide Area Network; spans large geographical distances. |
| WLAN | Wireless Local Area Network; a wireless LAN. |
| VPN | Virtual Private Network; creates a protected connection over an existing network. |
| Wi-Fi | Common wireless networking technology used in WLANs. |

## Review exercises

1. Give an example of a PAN.
2. What makes a LAN different from a WAN?
3. Which network type typically covers a metropolitan area?
4. Why is a WLAN considered a type of LAN?
5. Explain why a VPN is not the same kind of category as PAN, LAN, MAN, and WAN.

## Knowledge check

**1. Which network type connects personal devices over a short range?**

A. WAN.  
B. MAN.  
C. PAN.  
D. LAN.

**2. A network connecting computers within an office building is most likely a:**

A. LAN.  
B. WAN.  
C. MAN.  
D. PAN.

**3. Which network type typically spans a city or metropolitan area?**

A. PAN.  
B. MAN.  
C. WLAN.  
D. LAN.

**4. What is a WLAN?**

A. A network that only connects countries.  
B. A type of personal Bluetooth network.  
C. A network that cannot connect to the internet.  
D. A wireless local area network.

**5. Which statement about a VPN is correct?**

A. It is another name for a router.  
B. It is a protected connection created over an existing network.  
C. It always describes a network covering a city.  
D. It is a type of network cable.

## Completion checklist

- [ ] I can explain PAN, LAN, MAN, and WAN.
- [ ] I can explain WLAN.
- [ ] I can describe what a VPN does.
- [ ] I can distinguish geographical network categories from a protected connection method.
