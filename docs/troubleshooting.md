# Troubleshooting Notes

## Issue: Netplan Configuration Failure
**Root Cause:** Incorrect YAML indentation  
**Resolution:** Rewritten configuration using spaces only  
**Verification:** Successful IPv6 ping

---

## Issue: ICMPv6 Blocked on Windows
**Root Cause:** Default firewall rules  
**Resolution:** Enabled inbound ICMPv6 echo requests  
**Verification:** Successful ping from Ubuntu Desktop

---

## Issue: Missing Interface on Metasploitable
**Root Cause:** Interface not defined  
**Resolution:** Manually added eth0 in configuration  
**Verification:** Interface visible and reachable
