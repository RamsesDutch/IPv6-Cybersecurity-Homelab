# Security Considerations

## Isolation

The lab operates entirely within a VirtualBox Internal Network, preventing exposure to external systems.

---

## IPv6-Specific Observations

- ICMPv6 is essential for connectivity and cannot be disabled without breaking functionality
- Host-based firewalls play a critical role due to the absence of NAT
- Address visibility requires careful service exposure management

---

## Risk Management

- Vulnerable systems are isolated
- No services are exposed outside the lab
- All testing remains contained
