# Architecture Overview

## Design Goals

The primary goal of this lab was to create a realistic IPv6-only environment suitable for learning networking and cybersecurity fundamentals in a controlled setting.

Key goals:
- No IPv4 usage
- No NAT or internet access
- Manual configuration for full transparency

---

## Network Layout

All virtual machines are connected to a single VirtualBox **Internal Network**.  
This design ensures complete isolation while allowing full IPv6 communication between hosts.

---

## Virtual Machine Roles

- **Ubuntu Server:** Reference system for IPv6 configuration
- **Ubuntu Desktop:** User-facing Linux workstation
- **Kali Linux:** Security testing platform
- **Windows 10:** Enterprise-relevant endpoint
- **Metasploitable 2:** Intentionally vulnerable target system

---

## Assumptions and Constraints

- No external routing or gateway
- Static IPv6 addressing only
- Security testing confined to the internal lab
