# Eaton Elpro 245U-E - The Access Point That Fought Back

Eaton Elpro 245U-E | Cisco Catalyst 3750 | Cisco 1921 | OpenWrt | Pi-hole | VLAN 50


## Why I even bothered with this thing

Most students learn wireless on a modern access point. You open the wizard, you set an SSID, you
set a password, done. I did not get that luxury. I got an Eaton Elpro 245U-E, a legacy industrial
wireless device, and I decided it was going to live in my homelab as a proper access point on
VLAN 50. Not on the same network as everything else. On its own VLAN, bridged, with DHCP and
DNS coming from Pi-hole on a different subnet. That was the plan. The Eaton had other ideas, at
almost every layer.

## First fight: I could not even log in

The first problem was not wireless. It was not VLANs. I could not open the management page at all.
Every modern browser gave me the same error: ERR_SSL_VERSION_OR_CIPHER_MISMATCH.
Chrome said no. Edge said no. Brave said no. The reason is simple once you see it. This device
only speaks TLS 1.0 with old ciphers, and modern browsers have quite correctly stopped allowing
that. So I had a device that was alive, but I had no way to manage it. The fix was to take Firefox,
set security.tls.version.min to 1, and use that one browser, weakened on purpose, for this one old
device. I did not weaken my whole network for it. That distinction matters to me. In a real job you
will meet old equipment that cannot be replaced tomorrow. You still have to manage it, but you do it
in a controlled way.

## Starting clean

I did not know its previous configuration, so I was not going to guess my way through somebody
else's settings. I flipped it into SETUP mode, got in on the default address, and rebuilt it from
scratch. That SETUP switch would save me again later, I just did not know it yet. I set it up as a
bridged access point. I did not want the Eaton routing. I wanted wireless clients on VLAN 50, and I
wanted my Cisco gear to do the routing. I also upgraded the antennas, because the original setup
was not giving me coverage I could actually use. That taught me more about RF basics than
reading about antennas ever did.
![SETUP mode](eaton_setup_mode.png)


## DHCP and DNS, from another subnet

Putting clients on VLAN 50 is easy. Giving them an IP address is where it gets interesting, because
the DHCP server was not on VLAN 50. DHCP starts as a broadcast, and broadcasts do not cross
VLANs. So clients could connect to the wireless and then sit there with no address. I created the
SVI on the Catalyst 3750 and used ip helper to relay DHCP requests to the server on the other
subnet. After that, clients started getting addresses. Then DNS failed. Pi-hole was rejecting queries
coming from the new VLAN, so I had to set it to Permit All Origins. Then DNS still was not clean,
because BIND and Pi-hole were both trying to own port 53 on the same machine. Two services
cannot be the DNS authority at the same time. I fixed that conflict and let Pi-hole own DNS
properly. That part taught me to troubleshoot in order: ping first, then nslookup, then check what is
actually listening with ss. When four layers are broken, it looks like one big failure. It is not. It is four
small ones.
![Device settings](eaton_device_ip.png)


## It worked. Then I came back to take screenshots

Fast forward. The Eaton was working, and I wanted screenshots and ping outputs for this write-up.
I went to ping 172.10.50.x from the switch and got nothing. Five pings, five dots, 0 percent. I tried
the web page. Nothing. Port 80 timed out. Port 443 timed out. Telnet timed out. And yet, when I
checked ARP on the Catalyst, the Eaton was right there: 172.10.50.x, MAC 0012.afxx.xxxx, on
VLAN 50. I cleared the ARP cache and pinged again. The ARP entry came straight back, age 0. So
the device was alive and answering ARP, but ignoring everything else. That is a strange place to
be. Port-security was clean too. Fa3/0/16, access VLAN 50, sticky MAC, Secure-up, zero
violations. I had configured that sticky entry myself, so I knew it was intentional. Then I looked at
the interface counters, and that is where the story changed: 866 runts, 866 input errors, 0 CRC.
Runts are truncated frames, smaller than they should be. The switch was throwing them away. I
cleared the counters, sent five pings, and already had 52 new runts. The Eaton was not silent. It
was talking, but in a way the switch could not accept.

## The screenshot that solved it

I power-cycled it. Still nothing. So I switched it off, flipped the SETUP switch, powered it on, and
logged in on the default address. In SETUP mode it worked perfectly. I could ping it, I could log in,
and all my previous settings were still there. That told me the hardware was not dead. Then I
looked properly at the configuration page, and there it was, in the middle of the screen: Enable
VLANs: VLAN Aware. Management VLAN 50. Ethernet Interface: Tagged. Wireless Interface:
Untagged. In RUN mode, the Eaton expected its Ethernet management traffic to arrive tagged with
VLAN 50. But my switch port was an access port. Access means untagged. So the switch was
sending untagged frames, the Eaton was listening for tagged frames, and the two of them were
ignoring each other. In SETUP mode it bypasses that, which is why it worked there and died in
RUN mode. The switch configuration was correct. The endpoint expectation was wrong for that
port. I changed the Ethernet interface membership to Untagged, saved, flipped it back to RUN, and
pinged again. Five out of five. From the switch, from the router, clean. I cleared the counters and
checked again: 0 runts, 0 input errors. That before and after is the best proof I have. Same cable,
same port, same IP. One tagging setting.
![VLAN tagged](eaton_vlan_tagged.png)


## Then the topology changed, and routing broke

I thought I was done. Then I pinged it from my M900z workstation and got 100 percent packet loss.
The router could ping it. The switch could ping it. The workstation could not. By then my topology
had changed. The M900z was now on 172.10.20.x, going through the Zyxel to OpenWrt at
172.10.20.x, and the Cisco 1921 was sitting on that same subnet at 172.10.20.x, with the Catalyst
and the Eaton behind it. So I ran a traceroute, and I will be honest, I laughed. Hop one was
OpenWrt. Hop two was 192.168.x.x, my ISP router. Hop four was out on the internet. OpenWrt had
no route to 172.10.50.0/24, so it treated my own access point like a public IP address and sent the
traffic to WAN. I tested it first with a temporary route on the M900z, pointing 172.10.50.0/24 via
172.10.20.x. Ping worked immediately, TTL 63, which told me it was routed through one hop
instead of being on the same subnet. Then I put the proper fix where it belongs, on OpenWrt, using
uci. I added a summary route for 172.10.0.0/16 via 172.10.20.x, which covers VLAN 10, 50, 99 and
443, and another route for 172.16.10.0/24. My directly connected 172.10.20.0/24 is more specific, so
local traffic still stays local. I removed the temporary route from the workstation and tested again.
Ping worked. Traceroute was finally what it should be: 172.10.20.x, then 172.10.20.x, then
172.10.50.x. OpenWrt even sent ICMP redirects, telling the workstation the 1921 was on the same
subnet and it could go direct next time. Another small lesson hiding in a ping output.

## What this device actually taught me

This one access point taught me VLAN tagging in practice, not just in theory. It taught me why
DHCP relay exists. It taught me Pi-hole ACLs, port 53 conflicts, TLS 1.0 legacy management,
antenna basics, port-security sticky MACs, how to read interface counters, what runts are trying to
tell you, and why a missing static route can send your own LAN traffic out to your ISP. Most
importantly, it taught me to slow down and prove each layer. Is the link up? Is the MAC learned? Is
ARP answering? Are the counters clean? Is the route there? Every time I guessed, I wasted time.
Every time I checked, the device told me what was wrong. It also taught me that every device
usually has a solution within itself, you just have to know how to look, where to look and an idea of
what you are looking for. Legacy devices do not fail because they are broken. They fail because
the world moved on around them. In a real network you still have to integrate them, secure them,
and keep them running. Not every student gets to learn on stubborn industrial hardware like this. I
did, and I am keeping the screenshots to prove it.

## Verification - the proof

```
From the router:
Tia-HomeLab-99#ping 172.10.50.x
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/4 ms
From the switch:
Catalyst3750#ping 172.10.50.x
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/1 ms
Fa3/0/16 after the fix: 0 runts, 0 input errors
From the M900z, after the OpenWrt route fix:
tia@tia-ThinkCentre-M900z:~$ ping -c 5 172.10.50.x
64 bytes from 172.10.50.x: icmp_seq=1 ttl=63 time=3.09 ms
64 bytes from 172.10.50.x: icmp_seq=2 ttl=63 time=1.47 ms
64 bytes from 172.10.50.x: icmp_seq=3 ttl=63 time=1.39 ms
64 bytes from 172.10.50.x: icmp_seq=4 ttl=63 time=1.44 ms
64 bytes from 172.10.50.x: icmp_seq=5 ttl=63 time=1.44 ms
5 packets transmitted, 5 received, 0% packet loss
traceroute 172.10.50.x
1 172.10.20.x
2 172.10.20.x
3 172.10.50.x
```

Next step: RADIUS authentication for wireless clients, instead of a shared key.

Full write-up: https://tiaearlzulu.co.za/eaton-elpro.html
