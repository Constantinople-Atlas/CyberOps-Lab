# Network Segmentation

## Introduction

Network segmentation divides a larger network into smaller sections called segments. Each segment can have its own access rules and security controls.

Segmentation helps limit unnecessary communication, protect sensitive systems, improve network management, and reduce the potential spread of an incident. It does not mean that all communication between segments must be blocked; required communication should be explicitly controlled.

## Types of segmentation

### Physical segmentation

Uses separate physical network infrastructure, such as dedicated switches, routers, or cabling. It can provide clear separation but may cost more and be less flexible.

### Logical segmentation

Uses configuration and software controls to separate groups that may share physical infrastructure.

### VLANs

A Virtual Local Area Network (VLAN) creates a separate Layer 2 broadcast domain on shared switching infrastructure. Devices in different VLANs generally need routing to communicate.

### Subnets

Subnetting divides an IP network into smaller IP address ranges. It operates at the network layer. Organisations often align one subnet with one VLAN, but a VLAN and a subnet are not the same thing.

## How segmentation works

- Switches connect devices and can assign ports or devices to VLANs.
- Routers connect different IP networks or subnets.
- Firewalls can inspect and control traffic between segments.
- Access Control Lists (ACLs) can permit or deny traffic according to configured conditions.
- Monitoring tools record or detect activity crossing segment boundaries.

A company might separate Finance, HR, general employee devices, and servers. A Finance workstation should only communicate with systems required for its approved business tasks.

## Security principles

### Least privilege

Give users and systems only the access needed for their authorised responsibilities.

### Default deny

Block traffic unless a rule explicitly permits it. This can reduce unnecessary communication, but required business flows must be identified and tested.

### Lateral movement

Lateral movement is movement from one system to another within an environment after an initial foothold. Segmentation can make this more difficult by restricting paths between systems.

## Benefits and challenges

Benefits:
- Limits unnecessary access between network areas.
- Helps protect sensitive systems and information.
- Can reduce the spread of some incidents.
- Supports monitoring and policy enforcement.

Challenges:
- Incorrect rules may expose systems or interrupt legitimate work.
- Complex environments are harder to manage.
- Monitoring gaps may hide activity.
- Excessively broad permissions weaken the design.
- Changes need testing, documentation, and approval.

## SOC investigation of inter-segment communication

When an alert reports unexpected communication between segments:
1. Identify the source and destination assets.
2. Confirm their owners, roles, and segment assignments.
3. Review the protocol, port, timestamp, and connection frequency.
4. Inspect the firewall rule and action.
5. Check endpoint, authentication, and application records.
6. Determine whether the communication was approved.
7. Assess whether access actually succeeded.
8. Document facts, suspicious observations, unknowns, and next steps.

An allowed firewall event proves that the firewall permitted matching traffic. It does not prove that a file was opened, an account authenticated, or data was transferred successfully.

The dedicated Network Segmentation Investigation practical is scheduled for Week 6, Day 2. It has not yet been completed.

## Common mistakes

- Treating VLANs and subnets as identical.
- Assuming devices in different VLANs can never communicate.
- Assuming segmentation alone prevents all lateral movement.
- Allowing broad inter-segment access without a business need.
- Treating a firewall allow event as proof of successful application access.
- Changing segmentation rules without testing and approval.

## Knowledge check

1. What is the purpose of network segmentation?
   - A. Divide a network into controlled sections
   - B. Remove all IP addresses
   - C. Replace all switches
   - D. Guarantee that no incident can occur

2. What does a VLAN create?
   - A. A separate Layer 2 broadcast domain
   - B. A user password
   - C. A file backup
   - D. A TLS certificate

3. At which layer does IP subnetting operate?
   - A. Physical layer
   - B. Network layer
   - C. Application layer only
   - D. Presentation layer

4. What is lateral movement?
   - A. Updating a browser
   - B. Moving between systems within an environment
   - C. Encrypting a backup
   - D. Changing a screen resolution

5. What does an allowed inter-segment firewall event prove?
   - A. Successful file access
   - B. Successful authentication
   - C. The firewall permitted matching traffic
   - D. The source device is safe

## Answer key

1. A
2. A
3. B
4. B
5. C

## Completion checklist

- [ ] I can explain physical and logical segmentation.
- [ ] I can distinguish VLANs from subnets.
- [ ] I understand how switches, routers, ACLs, and firewalls support segmentation.
- [ ] I can explain least privilege, default deny, and lateral movement.
- [ ] I can describe how to investigate unexpected inter-segment traffic.
