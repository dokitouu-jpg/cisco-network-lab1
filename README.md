# Project Title

## Overview

**Author:** Dominique Kitou  
**Date:** DD/MM/YYYY  
**Environment:** Cisco Packet Tracer / GNS3 / EVE-NG / VirtualBox / Other  
**Category:** Networking / Cybersecurity / Linux / Automation  
**Difficulty:** Beginner / Intermediate / Advanced  

---

# Table of Contents

- [Overview](#overview)
- [Objectives](#objectives)
- [Technologies Used](#technologies-used)
- [Topology / Architecture](#topology--architecture)
- [Configuration](#configuration)
- [Verification & Testing](#verification--testing)
- [Troubleshooting](#troubleshooting)
- [Results](#results)
- [Lessons Learned](#lessons-learned)
- [References](#references)

---

# Objectives

## Why

Explain the purpose of the project.

Example:

> The objective of this lab is to configure VLAN segmentation on Cisco switches and implement inter-VLAN routing using Router-on-a-Stick. The goal is to understand how logical network segmentation improves network organization and traffic management.

---

## Concepts Covered

Define the main technical concepts involved.

Example:

### VLAN

A Virtual Local Area Network (VLAN) is a logical segmentation of a physical network that allows devices to communicate as if they were connected to the same physical network, regardless of their physical location.

### OSPF

Open Shortest Path First (OSPF) is a dynamic routing protocol that allows routers to automatically exchange routing information and calculate the best path using the Shortest Path First algorithm.

---

# Technologies Used

| Technology | Purpose |
|------------|---------|
| Cisco Packet Tracer | Network simulation |
| Cisco IOS | Device configuration |
| Wireshark | Packet analysis |
| IPv4 | Network addressing |

---

# Topology / Architecture

## Network Diagram

Describe the architecture before showing the diagram.

Example:

> The topology consists of two Cisco switches connected to a router. VLANs are configured to separate network segments, while Router-on-a-Stick provides communication between VLANs.

![Topology](images/topology.png)

**Figure 1 — Network topology**

---

# Addressing Plan

| Device | Interface | IP Address | Subnet Mask | Gateway |
|--------|-----------|------------|-------------|---------|
| R1 | G0/0 | 192.168.1.1 | 255.255.255.0 | - |
| SW1 | VLAN 10 | 192.168.10.2 | 255.255.255.0 | 192.168.10.1 |
| PC1 | NIC | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |

---

# Configuration

## Step 1 — [Configuration Objective]

Explain what is being configured and why.

Example:

> The first step is configuring VLANs on the switch. VLANs allow network segmentation by separating broadcast domains.

---

## Configuration Commands

```bash
SW1# configure terminal

SW1(config)# vlan 10
SW1(config-vlan)# name USERS

SW1(config)# interface range fa0/1-10
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
```

---

## Verification

Example:

```bash
SW1# show vlan brief
```

![VLAN verification](images/vlan-verification.png)

**Figure 2 — VLAN configuration verification**

---

# Additional Configuration Steps

Repeat this structure for every major step:

## Step X — [Title]

### Explanation

Explain:

- What is being configured
- Why it is required
- What problem it solves

### Commands

```bash
# Configuration commands
```

### Verification

```bash
# Verification commands
```

![Screenshot](images/example.png)

**Figure X — Description of verification result**

---

# Verification & Testing

## Connectivity Tests

Example:

```bash
PC1> ping 192.168.1.1
```

Expected result:

```
Success rate is 100 percent
```

Explanation:

> The successful ICMP replies confirm that communication between PC1 and the router is functioning correctly.

---

## Device Verification

Useful commands:

```bash
show running-config
show ip interface brief
show ip route
show vlan brief
show interfaces trunk
```

Explain what each command confirms.

---

# Troubleshooting

Document problems encountered during implementation.

Example:

## Issue: VLAN communication failure

**Symptoms:**
- Devices in different VLANs could not communicate.

**Cause:**
- Missing trunk configuration between switch and router.

**Resolution:**
- Configured the interface as an 802.1Q trunk.

---

# Results

## Completed

- [x] Network topology created
- [x] Devices configured
- [x] Connectivity verified
- [x] Configuration validated

## Outcome

Summarize what was successfully achieved.

Example:

> The lab successfully demonstrated VLAN segmentation, trunk configuration, and inter-VLAN routing using Router-on-a-Stick.

---

# Lessons Learned

Document:

- New concepts understood
- Problems solved
- Improvements for future implementations

Example:

> This lab improved my understanding of VLAN segmentation and highlighted the importance of verifying each configuration step before moving forward.

---

# Future Improvements

Possible extensions:

- Move the topology to GNS3/EVE-NG
- Add redundancy
- Implement dynamic routing
- Add security controls
- Automate configuration using Python

---

# References

- Cisco Systems — Cisco IOS Configuration Guides  
- Jeremy's IT Lab — Free CCNA Course  
- Cisco Networking Academy Resources  
- Personal lab notes
