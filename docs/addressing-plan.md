# IPv6 Addressing Plan

This document defines the static IPv6 addressing scheme used within the homelab.
All systems operate within a single /64 prefix on an isolated internal network.

---

## Network Prefix

- **Prefix:** `fd12:3456:789a:1::/64`
- **Address Type:** Unique Local Address (ULA)
- **Routing:** No external routing or gateway configured

---

## Host Address Allocation

| System            | Purpose                              | IPv6 Address                 |
|------------------|--------------------------------------|------------------------------|
| Ubuntu Server     | Core system, reference configuration | fd12:3456:789a:1::1/64       |
| Ubuntu Desktop    | Client testing, GUI tools             | fd12:3456:789a:1::2/64       |
| Kali Linux        | Offensive tools and enumeration      | fd12:3456:789a:1::3/64       |
| Windows 10        | Enterprise-style target system       | fd12:3456:789a:1::4/64       |
| Metasploitable 2  | Intentionally vulnerable system      | fd12:3456:789a:1::5/64       |

---

## Addressing Rationale

- Static addressing ensures predictability during testing
- Low-order addresses (`::1`–`::5`) simplify identification and troubleshooting
- ULA space was selected to avoid accidental external exposure
- No DHCPv6 or router advertisements are used to maintain full control
