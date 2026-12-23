# Eaton Elpro 245U-E — VLAN 50 Bridged AP in Homelab

## Overview
Deployed a legacy industrial AP as a bridged AP on VLAN 50, with DHCP handled upstream.

Every device usually has a solution within itself, you just have to know how to look, where to look and an idea of what you are looking for.

## First fight: I could not even log in
Modern browsers refused the old TLS. The fix was using the device's SETUP mode and an older-compatible approach to reach the management page.

![SETUP mode](eaton_setup_mode.png)

## Device settings
Set the management address on the VLAN 50 network.

![Device settings](eaton_device_ip.png)

## The VLAN mistake
The Ethernet membership was set to Tagged while the switch port was an access port on VLAN 50. Changing it to Untagged fixed it. The switch config did not need to change.

![VLAN tagged](eaton_vlan_tagged.png)

## Verification

Ping from the switch:
```
Success rate is 100 percent
```

Ping from the router:
```
Success rate is 100 percent
```

Ping from my workstation:
```
64 bytes from 172.10.50.50: icmp_seq=1 ttl=255
```

Traceroute:
```
1  172.10.20.1
2  172.10.20.10
3  172.10.50.50
```

## What I learned
- Legacy gear can still teach modern VLAN lessons.
- Tagged vs Untagged must match on both sides.
- Port-security sticky MACs protect the AP port.
- Proof beats guessing: ping from switch, router, and workstation.
