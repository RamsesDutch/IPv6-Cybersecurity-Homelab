# IPv6 Cybersecurity Homelab (VirtualBox)

**Author:** Cybersecurity Student (Age 22)  
**Focus:** IPv6 Networking · Lab Architecture · Hands-on Security Foundations

---

## Overview

This repository documents the design and implementation of an **IPv6-only cybersecurity homelab** built using VirtualBox.  
The lab was created to develop a practical understanding of modern networking and security concepts through direct configuration and validation.

All systems operate without IPv4, NAT, or internet access, requiring manual IPv6 addressing and host-level configuration across multiple operating systems.

---

## Objectives

- Design an isolated IPv6-only virtual network  
- Manually configure static IPv6 addressing  
- Validate cross-platform IPv6 connectivity  
- Document architecture, decisions, and challenges  

---

## Why IPv6?

IPv6 was selected to avoid NAT and better reflect modern enterprise networking environments.  
Working without IPv4 abstractions forces a deeper understanding of addressing, connectivity, and security assumptions that are often hidden in traditional lab setups.

---

## Lab Architecture

All virtual machines are hosted in VirtualBox using an **Internal Network** to ensure isolation.

> ![IPv6 homelab topology](diagrams/ipv6-topology.png)

The lab consists of Linux and Windows systems configured with static IPv6 addresses on a shared internal network.

---

## Connectivity Validation

Connectivity was verified using ICMPv6 between all systems.

- Kali Linux → Metasploitable 2  
  > ![Kali Linux successfully pinging Metasploitable 2 over IPv6](screenshots/Kali-Metasploitable-ping.png)

- Ubuntu Desktop → Windows 10  
  > ![Ubuntu successfully pinging Windows 10 over IPv6](screenshots/Ubuntu-Windows10-ping.png)

All hosts successfully communicate without NAT or external routing.

---

## Documentation

Detailed documentation is available in the `/docs` directory:

- Architecture overview  
- Step-by-step setup  
- IPv6 addressing plan  
- Security considerations  
- Troubleshooting notes  
- Lessons learned  

---

## Next Steps

This homelab will be used as a foundation for future security projects, including scanning, monitoring, and defensive hardening exercises within an IPv6 environment.

---

## Key Takeaway

Building this lab reinforced the importance of learning by implementation.  
Careful configuration, validation, and documentation provide a stronger foundation than theory alone.



