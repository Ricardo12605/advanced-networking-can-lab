# IPv4 Addressing and VLAN Design

Campus block: **10.50.0.0/16** (65,536 addresses)
Method: **VLSM**, allocated largest-subnet-first so that every network starts on a valid boundary and no space is wasted between subnets.

---

## 1. Sizing rules

1. **Count the real devices** that will live in the subnet (PCs, printers, servers, switch management IPs, etc.).
2. **Add 1** for the default gateway (SVI / HSRP virtual IP / firewall interface).
3. **Add 50 % growth** (multiply by 1.5 and round up).
4. Pick the **smallest host-bit count `h`** where `2^h − 2 ≥ requirement`.
5. Prefix = `32 − h`.

Exceptions to the 50 % rule are noted where they occur (DMZ and point-to-point links).

| Prefix | Mask | Host bits | Total addresses | Usable hosts |
|---|---|---|---|---|
| /24 | 255.255.255.0 | 8 | 256 | 254 |
| /25 | 255.255.255.128 | 7 | 128 | 126 |
| /26 | 255.255.255.192 | 6 | 64 | 62 |
| /27 | 255.255.255.224 | 5 | 32 | 30 |
| /28 | 255.255.255.240 | 4 | 16 | 14 |
| /29 | 255.255.255.248 | 3 | 8 | 6 |
| /30 | 255.255.255.252 | 2 | 4 | 2 |

---

## 2. Endpoint counts (where the numbers come from)

The lab gives each building's classrooms, labs and offices. The 18 Building A offices are split CS 6 / Business 6 / Administration 4 / IT 2. Building B offices are split Engineering 7 / Math & Science 7, and Building C offices Humanities 6 / Arts & Communication 5. Every office = 1 PC + 1 printer.

| Department (VLAN) | Lab PCs | Lecture PCs | Office PCs | Office printers | **Total wired devices** |
|---|---|---|---|---|---|
| Computer Science (10) | 20 (Lab A) | 5 | 6 | 6 | **37** |
| Business (20) | 10 (Lab B) | 5 | 6 | 6 | **27** |
| Administration (30) | – | – | 4 | 4 | **8** |
| IT Sandbox (40) | – | – | – | – | **6** test devices (2 placed in PT) |
| IT Staff (45) | – | – | 2 | 2 | **4** |
| Engineering (50) | 15 (Lab C) | 5 | 7 | 7 | **34** |
| Math & Science (60) | – | 4 | 7 | 7 | **18** |
| Humanities (70) | – | 4 | 6 | 6 | **16** |
| Arts & Communication (80) | – | 4 | 5 | 5 | **14** |

Check against the lab spec:
- Building A: 12 classrooms = Lab A + Lab B + 10 lecture rooms (5 CS + 5 Business) ✔; 18 offices (6+6+4+2) ✔
- Building B: 10 classrooms = Lab C + 9 lecture rooms (5 Eng + 4 M&S) ✔; 14 offices (7+7) ✔
- Building C: 8 lecture rooms (4+4) ✔; 11 offices (6+5) ✔
- Totals: 115 department PCs + 43 printers = 158 wired endpoints, plus 2 sandbox test PCs.

**Wireless estimates** (concurrent clients): Building A 160, Building B 150, Building C 120, outdoor common area 60.

---

## 3. Subnet calculations

`Need = (devices + 1 gateway) × 1.5`, rounded up.

| Network | Devices | +GW | ×1.5 need | Host bits (2^h−2) | Prefix | Mask |
|---|---|---|---|---|---|---|
| WIFI-A (90) | 160 | 161 | 242 | 8 → 254 | /24 | 255.255.255.0 |
| WIFI-B (91) | 150 | 151 | 227 | 8 → 254 | /24 | 255.255.255.0 |
| WIFI-C (92) | 120 | 121 | 182 | 8 → 254 | /24 | 255.255.255.0 |
| WIFI-OUTDOOR (93) | 60 | 61 | 92 | 7 → 126 | /25 | 255.255.255.128 |
| CS (10) | 37 | 38 | 57 | 6 → 62 | /26 | 255.255.255.192 |
| BUSINESS (20) | 27 | 28 | 42 | 6 → 62 | /26 | 255.255.255.192 |
| ENGINEERING (50) | 34 | 35 | 53 | 6 → 62 | /26 | 255.255.255.192 |
| MATH-SCIENCE (60) | 18 | 19 | 29 | 5 → 30 | /27 | 255.255.255.224 |
| HUMANITIES (70) | 16 | 17 | 26 | 5 → 30 | /27 | 255.255.255.224 |
| ARTS-COMM (80) | 14 | 15 | 23 | 5 → 30 | /27 | 255.255.255.224 |
| SERVERS (100) | 8 servers + 2 core SVIs | 11 (incl. HSRP VIP) | 17 | 5 → 30 | /27 | 255.255.255.224 |
| ADMIN (30) | 8 | 9 | 14 | 4 → 14 | /28 | 255.255.255.240 |
| IT-STAFF (45) | 4 | 5 | 8 | 4 → 14 | /28 | 255.255.255.240 |
| IT-SANDBOX (40) | 6 | 7 | 11 | 4 → 14 | /28 | 255.255.255.240 |
| DMZ (200) | 3 today + 3 planned* | 7 | 11 | 4 → 14 | /28 | 255.255.255.240 |
| MGMT-A (99) | 5 access switches | 6 | 9 | 4 → 14 | /28 | 255.255.255.240 |
| MGMT-CORE (99) | 2 cores, SRV-SW1, IDS, UPS, KVM | 7 (incl. VIP) | 11 | 4 → 14 | /28 | 255.255.255.240 |
| MGMT-B (99) | 3 access switches | 4 | 6 | 3 → 6 | /29 | 255.255.255.248 |
| MGMT-C (99) | 2 access switches | 3 | 5 | 3 → 6 | /29 | 255.255.255.248 |
| Routed links (×9) | 2 L3 interfaces | – | 2 (no growth) | 2 → 2 | /30 | 255.255.255.252 |

\*DMZ devices today: WEB-DMZ1, PROXY-DMZ1 and the DMZ-SW1 management IP. The firewall's DMZ interface is the gateway. Three more public services are planned (public DNS, mail relay, VPN head-end): 6 devices + 1 gateway = 7, × 1.5 = 11, so the DMZ gets a /28. A /29 (6 usable) would already be full.

**Worked example (Computer Science).** 37 devices + 1 gateway = 38. With 50 % growth that's 57. A /27 gives 2^5 − 2 = 30 usable addresses, which is too small. A /26 gives 2^6 − 2 = 62, which is enough. So CS = /26 = 255.255.255.192. A /27 would already fail today (38 > 30), and a /24 (254 usable) would waste about 190 addresses, so /26 is correct.

**Why no /24 for departments?** No department needs more than 57 addresses even after growth. The only /24s are the building wireless subnets, where 120–160 concurrent phones and laptops plus growth really exceeds 126 (/25).

---

## 4. VLAN / subnet table (main reference)

Allocation order: largest first, starting at 10.50.0.0.

| VLAN | Department / Purpose | Network | CIDR | Subnet Mask | Default Gateway | Usable Host Range | Broadcast |
|---|---|---|---|---|---|---|---|
| 90 | Wireless – Building A | 10.50.0.0 | /24 | 255.255.255.0 | 10.50.0.1 | 10.50.0.1 – 10.50.0.254 | 10.50.0.255 |
| 91 | Wireless – Building B | 10.50.1.0 | /24 | 255.255.255.0 | 10.50.1.1 | 10.50.1.1 – 10.50.1.254 | 10.50.1.255 |
| 92 | Wireless – Building C | 10.50.2.0 | /24 | 255.255.255.0 | 10.50.2.1 | 10.50.2.1 – 10.50.2.254 | 10.50.2.255 |
| 93 | Wireless – Outdoor common area | 10.50.3.0 | /25 | 255.255.255.128 | 10.50.3.1 | 10.50.3.1 – 10.50.3.126 | 10.50.3.127 |
| 10 | Computer Science | 10.50.3.128 | /26 | 255.255.255.192 | 10.50.3.129 | 10.50.3.129 – 10.50.3.190 | 10.50.3.191 |
| 20 | Business | 10.50.3.192 | /26 | 255.255.255.192 | 10.50.3.193 | 10.50.3.193 – 10.50.3.254 | 10.50.3.255 |
| 50 | Engineering | 10.50.4.0 | /26 | 255.255.255.192 | 10.50.4.1 | 10.50.4.1 – 10.50.4.62 | 10.50.4.63 |
| 60 | Mathematics & Science | 10.50.4.64 | /27 | 255.255.255.224 | 10.50.4.65 | 10.50.4.65 – 10.50.4.94 | 10.50.4.95 |
| 70 | Humanities | 10.50.4.96 | /27 | 255.255.255.224 | 10.50.4.97 | 10.50.4.97 – 10.50.4.126 | 10.50.4.127 |
| 80 | Arts & Communication | 10.50.4.128 | /27 | 255.255.255.224 | 10.50.4.129 | 10.50.4.129 – 10.50.4.158 | 10.50.4.159 |
| 100 | Servers (server room) | 10.50.4.160 | /27 | 255.255.255.224 | 10.50.4.161 (HSRP VIP) | 10.50.4.161 – 10.50.4.190 | 10.50.4.191 |
| 30 | Administration | 10.50.4.192 | /28 | 255.255.255.240 | 10.50.4.193 | 10.50.4.193 – 10.50.4.206 | 10.50.4.207 |
| 45 | IT Staff (authorized mgmt workstations) | 10.50.4.208 | /28 | 255.255.255.240 | 10.50.4.209 | 10.50.4.209 – 10.50.4.222 | 10.50.4.223 |
| 40 | IT Sandbox (isolated) | 10.50.4.224 | /28 | 255.255.255.240 | 10.50.4.225 | 10.50.4.225 – 10.50.4.238 | 10.50.4.239 |
| 200 | DMZ (behind CAMPUS-FW1) | 10.50.4.240 | /28 | 255.255.255.240 | 10.50.4.241 (FW dmz) | 10.50.4.241 – 10.50.4.254 | 10.50.4.255 |
| 99 | Mgmt – Building A + outdoor | 10.50.5.0 | /28 | 255.255.255.240 | 10.50.5.1 | 10.50.5.1 – 10.50.5.14 | 10.50.5.15 |
| 99 | Mgmt – Core / server room | 10.50.5.16 | /28 | 255.255.255.240 | 10.50.5.17 (HSRP VIP) | 10.50.5.17 – 10.50.5.30 | 10.50.5.31 |
| 99 | Mgmt – Building B | 10.50.5.32 | /29 | 255.255.255.248 | 10.50.5.33 | 10.50.5.33 – 10.50.5.38 | 10.50.5.39 |
| 99 | Mgmt – Building C | 10.50.5.40 | /29 | 255.255.255.248 | 10.50.5.41 | 10.50.5.41 – 10.50.5.46 | 10.50.5.47 |

> **VLAN 99 in four places:** each building is its own Layer 2 domain because the distribution switches connect to the core over **routed** fiber links. VLAN 99 is therefore "the management VLAN" in every building, but each building's VLAN 99 is a different IP subnet. No VLAN spans the campus backbone.

Other VLANs: **998** = PARKING (unused ports, shut down), **999** = NATIVE-UNUSED (trunk native VLAN, carries no user traffic).

### Routed point-to-point links (/30)

| Link | Network | Side A | Side B | Broadcast |
|---|---|---|---|---|
| CORE-SW1 Gi1/1/1 ↔ BLDGA-DIST-SW1 Gi1/1/1 (fiber) | 10.50.5.48/30 | 10.50.5.49 | 10.50.5.50 | 10.50.5.51 |
| CORE-SW1 Gi1/1/2 ↔ BLDGB-DIST-SW1 Gi1/1/1 (fiber) | 10.50.5.52/30 | 10.50.5.53 | 10.50.5.54 | 10.50.5.55 |
| CORE-SW1 Gi1/1/3 ↔ BLDGC-DIST-SW1 Gi1/1/1 (fiber) | 10.50.5.56/30 | 10.50.5.57 | 10.50.5.58 | 10.50.5.59 |
| CORE-SW2 Gi1/1/1 ↔ BLDGA-DIST-SW1 Gi1/1/2 (fiber) | 10.50.5.60/30 | 10.50.5.61 | 10.50.5.62 | 10.50.5.63 |
| CORE-SW2 Gi1/1/2 ↔ BLDGB-DIST-SW1 Gi1/1/2 (fiber) | 10.50.5.64/30 | 10.50.5.65 | 10.50.5.66 | 10.50.5.67 |
| CORE-SW2 Gi1/1/3 ↔ BLDGC-DIST-SW1 Gi1/1/2 (fiber) | 10.50.5.68/30 | 10.50.5.69 | 10.50.5.70 | 10.50.5.71 |
| CORE-SW1 Gi1/1/4 ↔ CORE-SW2 Gi1/1/4 (fiber) | 10.50.5.72/30 | 10.50.5.73 | 10.50.5.74 | 10.50.5.75 |
| CORE-SW1 Gi1/0/1 ↔ CAMPUS-FW1 G1/2 (inside) | 10.50.5.76/30 | 10.50.5.77 | 10.50.5.78 | 10.50.5.79 |
| CAMPUS-FW1 G1/1 (outside) ↔ EDGE-RTR1 G0/1 | 10.50.5.80/30 | 10.50.5.81 | 10.50.5.82 | 10.50.5.83 |

### Public / simulated Internet addressing (outside 10.50.0.0/16)

These use the RFC 5737 documentation ranges, which are reserved for examples and never routed on the real Internet.

| Purpose | Network | Addresses |
|---|---|---|
| ISP ↔ EDGE-RTR1 WAN link | 203.0.113.0/30 | ISP-RTR1 203.0.113.1, EDGE-RTR1 203.0.113.2 (PAT address) |
| Campus public block (routed to campus by ISP) | 198.51.100.0/29 | 198.51.100.2 = static NAT for WEB-DMZ1 |
| Simulated Internet LAN | 192.0.2.0/24 | ISP-RTR1 192.0.2.1, INET-HOST1 192.0.2.10, INET-SRV1 192.0.2.20 |

### Router IDs (OSPF)

CORE-SW1 1.1.1.1, CORE-SW2 2.2.2.2, BLDGA-DIST-SW1 3.3.3.3, BLDGB-DIST-SW1 4.4.4.4, BLDGC-DIST-SW1 5.5.5.5

---

## 5. Static assignments and DHCP exclusions

**Rule:** in every /26 or larger client subnet, the **first 10 usable addresses** are kept for the gateway and static devices (printers). In /28 client subnets the **first 6** are kept. DHCP pools start immediately after the kept block, so a dynamic lease can never collide with a static device.

| VLAN | Gateway | Static / reserved block | Static devices | DHCP pool (start – end) | Pool size |
|---|---|---|---|---|---|
| 10 CS | .129 | 10.50.3.129 – .138 | CS printers .130 – .135 | 10.50.3.139 – 10.50.3.190 | 52 |
| 20 Business | .193 | 10.50.3.193 – .202 | Business printers .194 – .199 | 10.50.3.203 – 10.50.3.254 | 52 |
| 30 Admin | .193 | 10.50.4.193 – .198 | Admin printers .194 – .197 | 10.50.4.199 – 10.50.4.206 | 8 |
| 40 IT Sandbox | .225 | 10.50.4.225 – .230 | (test servers if added) | 10.50.4.231 – 10.50.4.238 | 8 |
| 45 IT Staff | .209 | 10.50.4.209 – .214 | IT printers .210 – .211 | 10.50.4.215 – 10.50.4.222 | 8 |
| 50 Engineering | .1 | 10.50.4.1 – .10 | Eng printers .2 – .8 | 10.50.4.11 – 10.50.4.62 | 52 |
| 60 Math & Science | .65 | 10.50.4.65 – .74 | M&S printers .66 – .72 | 10.50.4.75 – 10.50.4.94 | 20 |
| 70 Humanities | .97 | 10.50.4.97 – .106 | Hum printers .98 – .103 | 10.50.4.107 – 10.50.4.126 | 20 |
| 80 Arts & Comm | .129 | 10.50.4.129 – .138 | Arts printers .130 – .134 | 10.50.4.139 – 10.50.4.158 | 20 |
| 90 WIFI-A | .1 | 10.50.0.1 – .10 | – | 10.50.0.11 – 10.50.0.254 | 244 |
| 91 WIFI-B | .1 | 10.50.1.1 – .10 | – | 10.50.1.11 – 10.50.1.254 | 244 |
| 92 WIFI-C | .1 | 10.50.2.1 – .10 | – | 10.50.2.11 – 10.50.2.254 | 244 |
| 93 WIFI-OUTDOOR | .1 | 10.50.3.1 – .10 | – | 10.50.3.11 – 10.50.3.126 | 116 |

Every pool is big enough for its clients today. For example, CS has 31 DHCP clients (20 lab + 5 lecture + 6 office PCs) and a 52-address pool.

### Servers (VLAN 100, all static, no DHCP)

| Device | IP | Role |
|---|---|---|
| HSRP virtual gateway | 10.50.4.161 | default gateway for servers |
| CORE-SW1 SVI 100 | 10.50.4.162 | HSRP active (priority 110) |
| CORE-SW2 SVI 100 | 10.50.4.163 | HSRP standby |
| DNS-SRV1 | 10.50.4.164 | internal DNS (campus.lab) |
| DHCP-SRV1 | 10.50.4.165 | central DHCP for all client VLANs (via `ip helper-address`) |
| APP-SRV1 | 10.50.4.166 | application server 1 (HTTP) |
| APP-SRV2 | 10.50.4.167 | application server 2 (HTTP) |
| FILE-SRV1 | 10.50.4.168 | primary file server (FTP) |
| BACKUP-SRV1 | 10.50.4.169 | backup file server (FTP) |
| PRINT-SRV1 | 10.50.4.170 | print server |
| NAS-01 | 10.50.4.171 | network attached storage (FTP) |
| *free* | 10.50.4.172 – 10.50.4.190 | growth |

### DMZ (VLAN 200)

| Device | IP | Notes |
|---|---|---|
| CAMPUS-FW1 dmz interface | 10.50.4.241 | DMZ default gateway |
| WEB-DMZ1 | 10.50.4.242 | public HTML server, static NAT to **198.51.100.2** |
| PROXY-DMZ1 | 10.50.4.243 | proxy server |
| DMZ-SW1 (mgmt) | 10.50.4.244 | switch management |

### Management (VLAN 99)

| Device | IP | Gateway |
|---|---|---|
| BLDGA-DIST-SW1 SVI 99 | 10.50.5.1 | – |
| BLDGA-F1-SW1 | 10.50.5.2 | 10.50.5.1 |
| BLDGA-F1-SW2 | 10.50.5.3 | 10.50.5.1 |
| BLDGA-F2-SW1 | 10.50.5.4 | 10.50.5.1 |
| BLDGA-F2-SW2 | 10.50.5.5 | 10.50.5.1 |
| OUTDOOR-SW1 | 10.50.5.6 | 10.50.5.1 |
| HSRP VIP (core mgmt) | 10.50.5.17 | – |
| CORE-SW1 SVI 99 | 10.50.5.18 | – |
| CORE-SW2 SVI 99 | 10.50.5.19 | – |
| SRV-SW1 | 10.50.5.20 | 10.50.5.17 |
| IDS-IPS1 (sensor mgmt) | 10.50.5.21 | 10.50.5.17 |
| UPS-01 (network card) | 10.50.5.22 | 10.50.5.17 |
| KVM-01 (KMS/KVM admin console) | 10.50.5.23 | 10.50.5.17 |
| BLDGB-DIST-SW1 SVI 99 | 10.50.5.33 | – |
| BLDGB-F1-SW1 | 10.50.5.34 | 10.50.5.33 |
| BLDGB-F1-SW2 | 10.50.5.35 | 10.50.5.33 |
| BLDGB-F2-SW1 | 10.50.5.36 | 10.50.5.33 |
| BLDGC-DIST-SW1 SVI 99 | 10.50.5.41 | – |
| BLDGC-F1-SW1 | 10.50.5.42 | 10.50.5.41 |
| BLDGC-F2-SW1 | 10.50.5.43 | 10.50.5.41 |

Wireless access points (AccessPoint-PT-N) are Layer 2 bridges in Packet Tracer and have no IP address of their own.

---

## 6. Overlap and boundary verification

Each subnet begins exactly one address after the previous subnet's broadcast. Each network address is a multiple of its block size, so every boundary is valid.

| # | Range | Block size | Boundary check |
|---|---|---|---|
| 1 | 10.50.0.0 – 10.50.0.255 | 256 | 0 ÷ 256 ✔ |
| 2 | 10.50.1.0 – 10.50.1.255 | 256 | ✔ |
| 3 | 10.50.2.0 – 10.50.2.255 | 256 | ✔ |
| 4 | 10.50.3.0 – 10.50.3.127 | 128 | 0 ÷ 128 ✔ |
| 5 | 10.50.3.128 – 10.50.3.191 | 64 | 128 ÷ 64 = 2 ✔ |
| 6 | 10.50.3.192 – 10.50.3.255 | 64 | 192 ÷ 64 = 3 ✔ |
| 7 | 10.50.4.0 – 10.50.4.63 | 64 | ✔ |
| 8 | 10.50.4.64 – 10.50.4.95 | 32 | 64 ÷ 32 = 2 ✔ |
| 9 | 10.50.4.96 – 10.50.4.127 | 32 | 96 ÷ 32 = 3 ✔ |
| 10 | 10.50.4.128 – 10.50.4.159 | 32 | 128 ÷ 32 = 4 ✔ |
| 11 | 10.50.4.160 – 10.50.4.191 | 32 | 160 ÷ 32 = 5 ✔ |
| 12 | 10.50.4.192 – 10.50.4.207 | 16 | 192 ÷ 16 = 12 ✔ |
| 13 | 10.50.4.208 – 10.50.4.223 | 16 | 208 ÷ 16 = 13 ✔ |
| 14 | 10.50.4.224 – 10.50.4.239 | 16 | 224 ÷ 16 = 14 ✔ |
| 15 | 10.50.4.240 – 10.50.4.255 | 16 | 240 ÷ 16 = 15 ✔ |
| 16 | 10.50.5.0 – 10.50.5.15 | 16 | ✔ |
| 17 | 10.50.5.16 – 10.50.5.31 | 16 | 16 ÷ 16 = 1 ✔ |
| 18 | 10.50.5.32 – 10.50.5.39 | 8 | 32 ÷ 8 = 4 ✔ |
| 19 | 10.50.5.40 – 10.50.5.47 | 8 | 40 ÷ 8 = 5 ✔ |
| 20–28 | 10.50.5.48 – 10.50.5.83 (nine /30s) | 4 | 48, 52 … 80 all ÷ 4 ✔ |

**Space used:** 10.50.0.0 – 10.50.5.83 = 1,364 addresses (about 2.1 % of the /16).
**Space reserved for growth:** 10.50.5.84 – 10.50.255.255. Suggested future use: 10.50.8.0/21 for a fourth building, 10.50.16.0/20 for expanded wireless, 10.50.32.0/24 for VoIP.

**Gateway check:** every default gateway in §4 is the first usable address of its own subnet, so each gateway sits inside its own subnet. No host is assigned a network or broadcast address.
