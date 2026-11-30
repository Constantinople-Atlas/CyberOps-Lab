# Network Topologies

## Week 3 — Day 1, Topic 4: Network Topologies

## Introduction

A **network topology** describes how devices and connections are arranged in a network. It may refer to the physical arrangement of cables and devices, the logical paths that data follows, or both.

Topology matters because the arrangement can affect performance, reliability, troubleshooting, and the impact of a device or connection failure.

## Learning objectives

- Define network topology.
- Describe bus, star, ring, mesh, tree, and hybrid topologies.
- Understand redundancy.
- Explain why topology matters to network security and monitoring.

## 1. Bus topology

In a **bus topology**, devices share a common communication backbone.

The backbone is the main connection through which devices communicate.

A weakness of a simple bus arrangement is that a failure in the shared backbone can affect communication across the network.

## 2. Star topology

In a **star topology**, each device connects to a central device, commonly a switch.

The central device manages the connections between the attached devices.

A failure of one endpoint cable generally affects that endpoint. However, if the central switch fails, many or all connected devices may lose network connectivity.

Star topology is common in modern Ethernet LANs.

## 3. Ring topology

In a **ring topology**, devices are connected in a circular arrangement.

Data travels around the ring according to the technology used.

In a simple single-ring design, a break in the ring may disrupt communication. Some ring technologies include mechanisms to provide resilience.

## 4. Mesh topology

In a **mesh topology**, devices or network nodes have multiple interconnections.

- **Full mesh:** Every node is connected directly to every other node.
- **Partial mesh:** Only some nodes have multiple direct connections.

Mesh arrangements can provide alternative paths if one connection fails. This can improve resilience, although more connections can increase complexity and cost.

## 5. Tree topology

A **tree topology** uses a hierarchical arrangement of connected network segments.

It can be understood as a structure with a central or upper-level connection branching into lower-level sections.

Organizations may use hierarchical network designs to connect multiple switches and groups of devices.

## 6. Hybrid topology

A **hybrid topology** combines two or more topology types.

For example, an organization may use star arrangements within office floors and connect those sections through a hierarchical backbone.

## Comparison table

| Topology | Basic arrangement | Important consideration |
|---|---|---|
| Bus | Devices share a common backbone | Backbone failure can affect the network |
| Star | Devices connect to a central device | Central device is an important dependency |
| Ring | Devices form a circular path | A simple ring can be disrupted by a break |
| Mesh | Nodes have multiple interconnections | Alternative paths can improve resilience |
| Tree | Hierarchical branching structure | Supports organized, layered expansion |
| Hybrid | Combination of topologies | Design depends on the combined structures |

## Redundancy

**Redundancy** means having an alternative component or connection available if the primary one fails.

For example, a network with alternative paths may continue carrying traffic when one link becomes unavailable.

Redundancy can improve availability, but it must be designed and managed correctly.

## SOC Analyst connection

Topology helps analysts understand:

- Which devices depend on a particular switch or router.
- Which network sections may be affected by a failure.
- Where network traffic may pass.
- Whether an alert involves a central network component or a single endpoint.
- How a security incident in one segment might affect another.

An analyst should use the organization's actual network documentation rather than assuming every network follows one simple topology.

## Key terms

| Term | Meaning |
|---|---|
| Network topology | Arrangement of network devices and connections. |
| Backbone | Main connection used to link network devices or segments. |
| Star topology | Arrangement where devices connect to a central device. |
| Mesh topology | Arrangement with multiple interconnections. |
| Tree topology | Hierarchical network arrangement. |
| Hybrid topology | Combination of different topology types. |
| Redundancy | Availability of an alternative component or path. |
| Resilience | Ability to continue operating or recover when something fails. |

## Review exercises

1. Define network topology.
2. What is the main dependency in a star topology?
3. How can a mesh topology improve resilience?
4. What is the difference between full mesh and partial mesh?
5. Explain redundancy in your own words.

## Knowledge check

**1. What does network topology describe?**

A. The price of network devices.  
B. The arrangement of devices and connections in a network.  
C. The passwords used by employees.  
D. The operating system installed on a server.

**2. In which topology do devices connect to a central device?**

A. Ring.  
B. Bus.  
C. Star.  
D. Mesh.

**3. Which topology can provide multiple alternative paths between nodes?**

A. Mesh.  
B. Bus.  
C. Simple single ring.  
D. None of the above.

**4. What is redundancy?**

A. Removing every alternative connection.  
B. Disabling network monitoring.  
C. Using only one network device.  
D. Having an alternative component or connection available if the primary one fails.

**5. What is a hybrid topology?**

A. A network without devices.  
B. A combination of two or more topology types.  
C. A network that only uses wireless devices.  
D. A network with no connections.

## Completion checklist

- [ ] I can define network topology.
- [ ] I can describe bus, star, ring, mesh, tree, and hybrid topologies.
- [ ] I understand full and partial mesh.
- [ ] I can explain redundancy.
- [ ] I can describe why topology matters during network investigations.
