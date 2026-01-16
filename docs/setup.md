# Lab Setup Procedure

## VirtualBox Configuration

1. Create an Internal Network in VirtualBox (`intnet`)
2. Assign each VM a single network adapter
3. Attach all adapters to the same Internal Network

---

## Operating System Configuration

Each system was configured manually to assign a static IPv6 address.

General steps:
1. Identify network interface
2. Assign static IPv6 address
3. Enable interface
4. Verify link-local connectivity
5. Test ICMPv6 communication

Configuration methods differed slightly between systems and are documented where relevant.

---

## Validation

Connectivity was verified using ICMPv6 (`ping`) between all hosts after configuration.
