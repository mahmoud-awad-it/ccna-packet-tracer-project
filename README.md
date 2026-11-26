# CCNA Course Project, Part 1 (Cisco Packet Tracer)

A Packet Tracer lab I built during my CCNA course: two LANs (HQ and Branch) connected through an ISP router to a simulated "internet" with a web server. It is a course lab in a simulator, not a production network. I took the CCNA course but have not taken the CCNA exam.

File: [CCNA_Project_Part1.pkt](CCNA_Project_Part1.pkt) (open with Packet Tracer; saved with version 9.0.1).

## Topology (from the file)
```
HQ LAN ---- Router A (R-HQ) ==serial 10.0.0.0/30== Router ISP ==serial 20.0.0.0/30== Router (internet) ---- web server 8.8.8.10
                                                       ||
Branch LAN - Router B (R-Branch) ==serial 10.0.0.4/30==
```
- HQ: Router A (2911), Switch A (2960), a DHCP + DNS server, 2 PCs and 2 laptops.
- Branch: Router B (2911), Switch B (2960), 2 PCs and 2 laptops.
- ISP side: Router ISP, an upstream "internet" router (8.8.8.1/24) and a web server (8.8.8.10).
- Extra PCs and laptops are connected on the HQ and Branch sides as well (21 devices in total).

## What is configured
- **VLANs and inter-VLAN routing (router-on-a-stick):** HQ router sub-interfaces for VLAN 10 (192.168.10.0/24), VLAN 20 (192.168.20.0/24) and VLAN 30 (192.168.30.0/24, servers). Branch router sub-interfaces for VLAN 40 (192.168.40.0/24) and VLAN 50 (192.168.50.0/24). Switches use access ports per VLAN and a trunk port to the router.
- **DHCP:** the server at 192.168.30.10 hands out addresses for the VLANs, with `ip helper-address` on the router sub-interfaces. The end devices in the file are set to DHCP.
- **DNS:** the same server has DNS enabled with one record, `www.hq.local` -> 192.168.30.10.
- **OSPF (process 1, area 0):** on the HQ, Branch, ISP and internet routers, covering the LANs and the serial links.
- **WAN links:** serial links with /30 addressing (10.0.0.0/30, 10.0.0.4/30, 20.0.0.0/30).
- **NAT:** NAT overload on the serial interface of the HQ and Branch routers with access-list 1. I have not checked that translation works for every network in the file.
- **Web server:** a web server at 8.8.8.10 behind the "internet" router.

## Notes
- The details above were read from the saved configuration inside the .pkt file, not from a test run. Some settings are basic (no console or VTY passwords, an empty `router rip` line on the Branch router), as in a first course lab.
- This is Part 1 of the course project.

Author: Mahmoud Awad El Shahat, Network Security and IT Infrastructure graduate, Egypt.

Contact: awadmahmoud5040@gmail.com | https://linkedin.com/in/mahmoudawadelshahat
