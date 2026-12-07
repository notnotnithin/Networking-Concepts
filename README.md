# Networking – CCNA Study Notes

Personal study notes for the **Cisco CCNA Enterprise Infrastructure (200-301)** exam, written while working through the [NetworkAcademy.io CCNA learning path](https://www.networkacademy.io/ccna).

Each lesson has its own Markdown note. Diagrams from the lessons are saved locally in [`Notes/images/`](Notes/images/) and shown inline, so the notes work offline.

> These notes are for personal study. The original course material belongs to NetworkAcademy.io.

## Where to start

Open the master index: **[Notes/00-networking-index.md](Notes/00-networking-index.md)**. Every course also has its own `00_Index.md` that lists its lessons in order.

## Courses

| # | Course | Lessons | Main topics |
|---|---|---|---|
| 1 | [Network Fundamentals](Notes/01-network-fundamentals/00_Index.md) | 26 | OSI model and its layers, bandwidth/latency/throughput, network devices (switches, routers, firewalls, load balancers, proxies, IPS), topologies (SOHO, three-tier, leaf-spine), on-prem vs cloud, CCNA homelab with CML |
| 2 | [Ethernet Fundamentals](Notes/02-ethernet/00_Index.md) | 28 | Ethernet standards, copper and fiber cabling, collision and broadcast domains, switching logic, EtherChannel, PoE, VLANs and trunking, inter-VLAN routing, VTP, ARP |
| 3 | [Spanning Tree Protocol (STP)](Notes/03-spanning-tree/00_Index.md) | 29 | Why STP is needed, the spanning tree algorithm, port roles, states and timers, CST, PVST+, Rapid PVST+, PortFast, UplinkFast, Root Guard, BPDU Guard/Filter, Loop Guard, UDLD, labs |
| 4 | [IP Subnetting](Notes/04-ip-subnetting/00_Index.md) | 16 | IPv4 in binary, subnet masks, finding the subnet ID (with and without binary), VLSM, practice exercises |
| 5 | [OSPF Fundamentals](Notes/05-ospf/00_Index.md) | 37 | How OSPF works, DR/BDR, single-area configuration, passive interfaces, default routes, cost, LSA types, network types, troubleshooting tickets, authentication, multi-area design, area types, final labs and practice exam |
| 6 | [IPv6 Fundamentals](Notes/06-ipv6/00_Index.md) | 14 | IPv6 addressing and address types, Neighbor Discovery, SLAAC, stateless and stateful DHCPv6, IPv6 static routing |
| 7 | [Wireless Fundamentals](Notes/07-wireless/00_Index.md) | 25 | RF basics (power, dB, RSSI, SNR), antennas, autonomous and lightweight AP architectures, roaming, WLC placement, 802.11 frames, CSMA/CA, Wi-Fi standards, wireless security |
| 8 | [Network Security](Notes/08-network-security/00_Index.md) | 17 | Security concepts, TCP/UDP, HTTP/DNS, SSL/TLS, VPNs, standard and extended ACLs, port security, DHCP snooping, 802.1X, Dynamic ARP Inspection |
| 9 | [Network Services](Notes/09-network-services/00_Index.md) | 31 | Syslog, NTP, CDP, NAT/PAT, QoS (marking, MQC, policing, shaping, queuing), FHRPs (HSRP, VRRP, GLBP), SNMP, FTP/TFTP |

## Repository layout

```
Networking/
├── README.md
└── Notes/
    ├── 00-networking-index.md      # master index of all courses
    ├── 01-network-fundamentals/    # one folder per course
    │   ├── 00_Index.md             # lesson list for the course
    │   ├── 01-introduction-to-networking.md
    │   └── ...
    ├── 02-ethernet/
    ├── ...
    ├── 09-network-services/
    └── images/                     # diagrams used in the notes (SVG, PNG, GIF, JPG)
```

Notes are numbered in course order, so they sort correctly in any file browser.

## Reading the notes

The notes are plain Markdown with relative links and image paths. They render well on GitHub, in VS Code's Markdown preview, and in Obsidian (open the `Notes/` folder as a vault).
