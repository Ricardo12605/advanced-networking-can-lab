# Advanced Networking – AI-Assisted Campus Area Network (CAN) Design

A complete campus network for three two-story academic buildings and an outdoor common area. It was designed with GitHub Copilot as a design aid, validated by hand, and built in Cisco Packet Tracer 9.0.

| File | Contents |
|---|---|
| [`ip-addressing.md`](ip-addressing.md) | VLSM calculations, VLAN/subnet table, static and DHCP plan, overlap check |
| [`copilot-design-log.md`](copilot-design-log.md) | Copilot prompts, recommendations and my accept/modify/reject decisions |
| [`verification.md`](verification.md) | Connectivity and security test results with evidence |
| [`diagrams/topology.md`](diagrams/topology.md) | Logical topology diagram |
| [`docs/device-inventory.md`](docs/device-inventory.md) | Every device, port map, server settings, DNS records, DHCP pools |
| [`docs/wireless-design.md`](docs/wireless-design.md) | AP placement, channel plan, roaming design |
| [`docs/build-guide.md`](docs/build-guide.md) | Step-by-step Packet Tracer build order and troubleshooting |
| [`configs/`](configs) | Paste-ready CLI configs for every switch, router and the firewall |
| [`screenshots/`](screenshots) | Packet Tracer evidence |
| `CAN_Project_Final.pkt` | Packet Tracer file |

> Lab-only passwords (not used anywhere real): enable secret `password-1`, user `netadmin` / `password-2`, Wi-Fi passphrase `password-3`.

### How to read the Packet Tracer file
- **Logical view** (default): coloured, labelled boxes mark Building A, Building B, Building C, the Outdoor area, the Campus Core, the Server Room, the DMZ, the Edge and the simulated Internet. A VLAN legend sits in the top-left corner. See `screenshots/00-logical-overview.jpg`.
- **Physical view**: the Home City map shows the three buildings linked by fiber, with the outdoor switch, APs and LAPTOP-OUT-01 between them. Double-click a building to open it; **Back** returns to the city. Each building holds its own switches, APs and laptop, so every laptop joins its own building's Wi-Fi (VLAN 90/91/92, outdoor 93). See `screenshots/00-physical-city-overview.jpg`.

---

## 1. Campus design

| Building | Contents | Departments / VLANs |
|---|---|---|
| **A – Central Administration & Technology** | 12 classrooms (Lab A = 20 PCs, Lab B = 10 PCs, 10 lecture PCs), 18 offices (PC + printer each), central IT, **campus server room**, campus core, firewall, DMZ | Computer Science (10), Business (20), Administration (30), IT Sandbox (40), IT Staff (45) |
| **B – Science & Engineering** | 10 classrooms (Lab C = 15 PCs, 9 lecture PCs), 14 offices | Engineering (50), Mathematics & Science (60) |
| **C – Humanities & Communication** | 8 classrooms (8 lecture PCs), 11 offices | Humanities (70), Arts & Communication (80) |
| **Outdoor common area** | 2 weather-rated APs | Outdoor wireless (93) |

Every floor has its own switch closet with at least one access switch. There are 9 access switches across the 6 floors, plus a separate outdoor feed switch.

## 2. Architecture – three-tier hierarchical design

```
Internet ── ISP-RTR1 ── EDGE-RTR1 (NAT/PAT) ── CAMPUS-FW1 (ASA) ──┬── DMZ-SW1 ── WEB-DMZ1, PROXY-DMZ1
                                                                │
                                                     CORE-SW1 ══╪══ CORE-SW2        (core, Building A)
                                                       ║ ╲    ╱ ║   └─ SRV-SW1 ── server room
                                     ┌─────────────────╫──╳──╳──╫─────────────────┐
                                BLDGA-DIST       BLDGB-DIST       BLDGC-DIST         (distribution, L3)
                                 │  │  │  │         │  │  │          │  │
                              floor access switches (2960)  + OUTDOOR-SW1           (access)
```

- **Core:** two Layer 3 switches (CORE-SW1/2, Catalyst 3650) in the Building A server room. They connect to each other and to every building over **routed fiber** links.
- **Distribution:** one Layer 3 switch per building. It is the default gateway (SVIs) for that building's VLANs and is **dual-homed** to both cores. Losing either core or either fiber path doesn't isolate a building.
- **Access:** Catalyst 2960 switches in every floor closet, connected to the distribution switch over 802.1Q trunks.
- **Server room:** SRV-SW1, dual-homed to both cores. The server gateway is an **HSRP** virtual IP (10.50.4.161), so the servers survive the loss of one core.

Full diagram: [`diagrams/topology.md`](diagrams/topology.md).

## 3. Major network devices

| Role | Device(s) |
|---|---|
| Internet / ISP | ISP-RTR1 (2911), INET-SW1, INET-HOST1, INET-SRV1 |
| Edge router | EDGE-RTR1 (2911) – default route, PAT, static NAT, anti-spoofing |
| Hardware firewall | CAMPUS-FW1 (ASA 5506-X) – outside / inside / dmz zones |
| IDS/IPS | IDS-IPS1 – receives a SPAN copy of all traffic crossing the firewall's inside link |
| Core | CORE-SW1, CORE-SW2 (3650-24PS) |
| Distribution | BLDGA-DIST-SW1, BLDGB-DIST-SW1, BLDGC-DIST-SW1 (3650-24PS) |
| Access | BLDGA-F1-SW1/2, BLDGA-F2-SW1/2, BLDGB-F1-SW1/2, BLDGB-F2-SW1, BLDGC-F1-SW1, BLDGC-F2-SW1, OUTDOOR-SW1 (2960) |
| Servers | APP-SRV1, APP-SRV2, FILE-SRV1, BACKUP-SRV1, PRINT-SRV1, NAS-01, DNS-SRV1, DHCP-SRV1 |
| Server room infrastructure | SRV-SW1, UPS-01, KVM-01 (KMS/KVM administrative access console) |
| DMZ | DMZ-SW1, WEB-DMZ1 (public HTML), PROXY-DMZ1 |
| Wireless | 14 × AccessPoint-PT-N (12 indoor, 2 outdoor) |

## 4. VLAN strategy

| VLAN | Name | Where | Purpose |
|---|---|---|---|
| 10 | CS | Bldg A | Computer Science |
| 20 | BUSINESS | Bldg A | Business |
| 30 | ADMIN | Bldg A | Administration (protected) |
| 40 | IT-SANDBOX | Bldg A | IT test network (isolated) |
| 45 | IT-STAFF | Bldg A | IT staff, the only users allowed to manage infrastructure |
| 50 | ENGINEERING | Bldg B | Engineering |
| 60 | MATH-SCIENCE | Bldg B | Mathematics & Science |
| 70 | HUMANITIES | Bldg C | Humanities |
| 80 | ARTS-COMM | Bldg C | Arts & Communication |
| 90 / 91 / 92 | WIFI-A / B / C | per building | wireless clients |
| 93 | WIFI-OUTDOOR | outdoor | outdoor wireless clients |
| 99 | MGMT | every building + core | switch / infrastructure management |
| 100 | SERVERS | server room | central servers |
| 200 | DMZ | DMZ switch | public-facing servers |
| 998 | PARKING | all switches | unused ports (shut down) |
| 999 | NATIVE-UNUSED | all trunks | native VLAN that carries no user traffic |

VLANs stay **inside their building**. The backbone is routed, so no VLAN spans buildings and a broadcast problem in one building can't reach the others. VTP is set to transparent so that adding a switch can't accidentally overwrite VLANs.

## 5. Addressing strategy

- Campus block **10.50.0.0/16**, divided with **VLSM**, largest subnets first.
- Size = (devices + gateway) × 1.5 for growth, rounded up to the next valid prefix. Departments are /26–/28. Only the building wireless subnets are /24, because 120–160 concurrent clients won't fit a /25 once growth is added.
- Only 1,364 addresses (≈2 %) are used, so 10.50.5.84 – 10.50.255.255 is left for future buildings and services.
- The gateway is always the first usable address. Printers, servers and infrastructure are static, and every DHCP pool starts above its subnet's static block.
- Simulated Internet addressing uses the RFC 5737 documentation ranges (203.0.113.0/30, 198.51.100.0/29, 192.0.2.0/24).

Details: [`ip-addressing.md`](ip-addressing.md).

## 6. Routing

- **OSPFv2, single area 0** on the core and distribution switches. Router IDs: 1.1.1.1 (CORE-SW1), 2.2.2.2 (CORE-SW2), 3.3.3.3–5.5.5.5 (distribution A–C).
- `passive-interface default` means OSPF hellos only go out on the fiber backbone links, never on user VLANs.
- `auto-cost reference-bandwidth 10000` lets OSPF cost tell gigabit links apart from slower ones.
- Each distribution switch has two **equal-cost paths** (one through each core).
- **Default route:** CORE-SW1 has a static default to the ASA and advertises it with `default-information originate`. The ASA has a static route back to 10.50.0.0/16. EDGE-RTR1 has a default to the ISP and a static route to the campus through the ASA.

## 7. Wireless design

One SSID, **`CAMPUS-WIFI`**, on all 14 APs with the same security policy (WPA3-Personal if Packet Tracer offers it on both ends, otherwise WPA2-PSK/AES). There are two APs per floor (west and east wing) on non-overlapping channels 1/6/11, and two weather-rated APs cover the outdoor common area. Each building has its own wireless subnet. Clients join any area automatically because the SSID and key are the same everywhere. See [`docs/wireless-design.md`](docs/wireless-design.md).

## 8. Internet connection

- EDGE-RTR1 connects to ISP-RTR1 over 203.0.113.0/30.
- **PAT (NAT overload):** every campus address (10.50.0.0/16) shares 203.0.113.2 when going out.
- **Static NAT:** WEB-DMZ1 10.50.4.242 ↔ **198.51.100.2**. The ISP routes 198.51.100.0/29 to the campus.
- Internal users reach the Internet. Internal hosts have no inbound translation, so unsolicited Internet traffic has no way to reach them.

## 9. DMZ design

- The DMZ is its own interface on CAMPUS-FW1 (security level 50) with its own switch and subnet (10.50.4.240/28).
- It holds **WEB-DMZ1** (public HTML server) and **PROXY-DMZ1**.
- Internet → DMZ: **only TCP/80 to WEB-DMZ1** (`OUTSIDE_IN` ACL). ICMP is also allowed in, because Packet Tracer's ASA otherwise drops ping replies; internal hosts stay unreachable behind PAT.
- Inside → DMZ: allowed (staff can reach the web server and proxy).
- DMZ → Inside: **blocked by default** (lower to higher security level). A compromised public server can't reach campus systems.
- Split DNS: internal users resolve www.campus.lab → 10.50.4.242; Internet users resolve it → 198.51.100.2.

## 10. Security strategy

| Control | Where | Effect |
|---|---|---|
| Zone firewall | CAMPUS-FW1 | Internet can only reach WEB-DMZ1:80. No unsolicited traffic reaches inside VLANs. DMZ can't start connections to inside. Stateful inspection returns replies to inside users. |
| Anti-spoofing ACL `EDGE-IN` | EDGE-RTR1 G0/0 in | Drops Internet packets that claim private or loopback source addresses |
| `SANDBOX-IN` | BLDGA-DIST-SW1 VLAN 40 in | IT Sandbox gets DHCP, DNS and the Internet only. Every 10.50.0.0/16 destination is denied, including Administration, servers and management. |
| `ADMIN-PROTECT` | BLDGA-DIST-SW1 VLAN 30 out | Only IT staff, the server room and replies to admin-initiated sessions can enter the Administration VLAN |
| `MGMT-PROTECT` | VLAN 99 SVI out on every L3 switch | Infrastructure management IPs are reachable only from IT-STAFF (10.50.4.208/28) and the management networks (KVM console) |
| VTY `access-class 10` + SSH v2 only + local users | every switch/router, ASA `ssh` lines | Device management restricted to authorized networks, encrypted |
| IDS/IPS | IDS-IPS1 on a SPAN of the firewall inside link | Inspects all traffic entering and leaving the campus (Internet and DMZ flows) |
| Layer 2 hardening | access switches | Unused ports shut down in VLAN 998, native VLAN 999, DTP off (`nonegotiate`), PortFast + BPDU Guard on user ports, Rapid PVST+ |
| Wireless | all APs | WPA3/WPA2-AES, one policy campus-wide |

## 11. How to rebuild

Follow [`docs/build-guide.md`](docs/build-guide.md): edge → core → distribution → access → endpoints → wireless → tests.

## 12. Known limitations / Packet Tracer substitutions

- **UPS, NAS, IDS/IPS and the KMS/KVM console** have no native Packet Tracer device. They're shown with the closest device (Server-PT / PC-PT) and clearly labeled.
- If Packet Tracer doesn't accept `monitor session` on the 3650, IDS-IPS1 stays connected as a labeled sensor on the management VLAN. Its logical position on the firewall inside link is unchanged.
- The proxy server is shown as a DMZ server. Packet Tracer browsers have no proxy setting.
- CAMPUS-FW1 and EDGE-RTR1 are single devices (a single point of failure for Internet access). In production these would be an HA pair.
