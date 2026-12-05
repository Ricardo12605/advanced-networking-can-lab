# Device Inventory, Port Maps and End-Device Settings

Packet Tracer models used: **3650-24PS** (core and distribution), **2960-24TT** (access, server room, DMZ, Internet), **ASA 5506-X** (firewall), **2911** (edge and ISP routers), **AccessPoint-PT-N** (APs), plus Server-PT, PC-PT, Printer-PT, Laptop-PT and Smartphone-PT.

---

## 1. Infrastructure

| Hostname | PT model | Location | Role | Mgmt / key IP |
|---|---|---|---|---|
| ISP-RTR1 | 2911 | Internet | simulated ISP | 203.0.113.1 / 192.0.2.1 |
| INET-SW1 | 2960-24TT | Internet | Internet LAN switch | – |
| EDGE-RTR1 | 2911 | Bldg A server room | Internet edge, PAT + static NAT | 203.0.113.2 / 10.50.5.82 |
| CAMPUS-FW1 | ASA 5506-X | Bldg A server room | firewall: outside / inside / dmz | 10.50.5.81 / .78 / 10.50.4.241 |
| DMZ-SW1 | 2960-24TT | Bldg A server room (DMZ rack) | DMZ switch | 10.50.4.244 |
| CORE-SW1 | 3650-24PS | Bldg A server room | core #1, HSRP active, default-route origin | 10.50.5.18 |
| CORE-SW2 | 3650-24PS | Bldg A server room | core #2, HSRP standby | 10.50.5.19 |
| SRV-SW1 | 2960-24TT | Bldg A server room | server access switch | 10.50.5.20 |
| BLDGA-DIST-SW1 | 3650-24PS | Bldg A F1 MDF | Building A distribution / L3 gateway | 10.50.5.1 |
| BLDGB-DIST-SW1 | 3650-24PS | Bldg B F1 closet | Building B distribution / L3 gateway | 10.50.5.33 |
| BLDGC-DIST-SW1 | 3650-24PS | Bldg C F1 closet | Building C distribution / L3 gateway | 10.50.5.41 |
| BLDGA-F1-SW1 | 2960-24TT | Bldg A F1 closet | access: Lab A, F1 APs | 10.50.5.2 |
| BLDGA-F1-SW2 | 2960-24TT | Bldg A F1 closet | access: CS lecture/offices, Admin, IT, Sandbox | 10.50.5.3 |
| BLDGA-F2-SW1 | 2960-24TT | Bldg A F2 closet | access: Lab B, Business lecture, F2 APs | 10.50.5.4 |
| BLDGA-F2-SW2 | 2960-24TT | Bldg A F2 closet | access: CS + Business offices | 10.50.5.5 |
| OUTDOOR-SW1 | 2960-24TT | Bldg A F1 closet (outdoor feed) | outdoor APs | 10.50.5.6 |
| BLDGB-F1-SW1 | 2960-24TT | Bldg B F1 closet | access: Lab C, Eng lecture, F1 APs | 10.50.5.34 |
| BLDGB-F1-SW2 | 2960-24TT | Bldg B F1 closet | access: Engineering offices | 10.50.5.35 |
| BLDGB-F2-SW1 | 2960-24TT | Bldg B F2 closet | access: Math & Science, F2 APs | 10.50.5.36 |
| BLDGC-F1-SW1 | 2960-24TT | Bldg C F1 closet | access: Humanities, F1 APs | 10.50.5.42 |
| BLDGC-F2-SW1 | 2960-24TT | Bldg C F2 closet | access: Arts & Comm, F2 APs | 10.50.5.43 |

Each floor closet holds at least one switch. Building A floors and Building B floor 1 need two switches each because they have more than 24 endpoints.

## 2. Cabling plan

| From | Port | To | Port | Cable |
|---|---|---|---|---|
| ISP-RTR1 | G0/0 | EDGE-RTR1 | G0/0 | Copper straight |
| ISP-RTR1 | G0/1 | INET-SW1 | Gi0/1 | Copper straight |
| INET-SW1 | Fa0/1 | INET-HOST1 | Fa0 | Copper straight |
| INET-SW1 | Fa0/2 | INET-SRV1 | Fa0 | Copper straight |
| EDGE-RTR1 | G0/1 | CAMPUS-FW1 | G1/1 | Copper straight |
| CAMPUS-FW1 | G1/2 | CORE-SW1 | Gi1/0/1 | Copper straight |
| CAMPUS-FW1 | G1/3 | DMZ-SW1 | Gi0/1 | Copper straight |
| DMZ-SW1 | Fa0/1 | WEB-DMZ1 | Fa0 | Copper straight |
| DMZ-SW1 | Fa0/2 | PROXY-DMZ1 | Fa0 | Copper straight |
| CORE-SW1 | Gi1/1/1 | BLDGA-DIST-SW1 | Gi1/1/1 | **Fiber** |
| CORE-SW1 | Gi1/1/2 | BLDGB-DIST-SW1 | Gi1/1/1 | **Fiber** |
| CORE-SW1 | Gi1/1/3 | BLDGC-DIST-SW1 | Gi1/1/1 | **Fiber** |
| CORE-SW1 | Gi1/1/4 | CORE-SW2 | Gi1/1/4 | **Fiber** |
| CORE-SW2 | Gi1/1/1 | BLDGA-DIST-SW1 | Gi1/1/2 | **Fiber** |
| CORE-SW2 | Gi1/1/2 | BLDGB-DIST-SW1 | Gi1/1/2 | **Fiber** |
| CORE-SW2 | Gi1/1/3 | BLDGC-DIST-SW1 | Gi1/1/2 | **Fiber** |
| CORE-SW1 | Gi1/0/2 | SRV-SW1 | Gi0/1 | Copper straight |
| CORE-SW2 | Gi1/0/2 | SRV-SW1 | Gi0/2 | Copper straight |
| CORE-SW1 | Gi1/0/3 | IDS-IPS1 | Fa0 | Copper straight |
| BLDGA-DIST-SW1 | Gi1/0/1 | BLDGA-F1-SW1 | Gi0/1 | Copper straight |
| BLDGA-DIST-SW1 | Gi1/0/2 | BLDGA-F1-SW2 | Gi0/1 | Copper straight |
| BLDGA-DIST-SW1 | Gi1/0/3 | BLDGA-F2-SW1 | Gi0/1 | Copper straight |
| BLDGA-DIST-SW1 | Gi1/0/4 | BLDGA-F2-SW2 | Gi0/1 | Copper straight |
| BLDGA-DIST-SW1 | Gi1/0/5 | OUTDOOR-SW1 | Gi0/1 | Copper straight |
| BLDGB-DIST-SW1 | Gi1/0/1 | BLDGB-F1-SW1 | Gi0/1 | Copper straight |
| BLDGB-DIST-SW1 | Gi1/0/2 | BLDGB-F1-SW2 | Gi0/1 | Copper straight |
| BLDGB-DIST-SW1 | Gi1/0/3 | BLDGB-F2-SW1 | Gi0/1 | Copper straight |
| BLDGC-DIST-SW1 | Gi1/0/1 | BLDGC-F1-SW1 | Gi0/1 | Copper straight |
| BLDGC-DIST-SW1 | Gi1/0/2 | BLDGC-F2-SW1 | Gi0/1 | Copper straight |

Fiber ports need a **GLC-LH-SMD** module in each Gi1/1/x slot. Every 3650-24PS also needs an **AC-POWER-SUPPLY** module in the Physical tab, or it stays powered off.

---

## 3. Server room, DMZ and Internet devices

| Name | PT device | Switch port | IP / mask | Gateway | DNS | Services to turn on (Services tab) |
|---|---|---|---|---|---|---|
| DNS-SRV1 | Server-PT | SRV-SW1 Fa0/1 | 10.50.4.164 /27 | 10.50.4.161 | 10.50.4.164 | DNS ON (records below) |
| DHCP-SRV1 | Server-PT | SRV-SW1 Fa0/2 | 10.50.4.165 /27 | 10.50.4.161 | 10.50.4.164 | DHCP ON (pools below) |
| APP-SRV1 | Server-PT | SRV-SW1 Fa0/3 | 10.50.4.166 /27 | 10.50.4.161 | 10.50.4.164 | HTTP ON (edit index.html: "APP-SRV1") |
| APP-SRV2 | Server-PT | SRV-SW1 Fa0/4 | 10.50.4.167 /27 | 10.50.4.161 | 10.50.4.164 | HTTP ON (index.html: "APP-SRV2") |
| FILE-SRV1 | Server-PT | SRV-SW1 Fa0/5 | 10.50.4.168 /27 | 10.50.4.161 | 10.50.4.164 | FTP ON |
| BACKUP-SRV1 | Server-PT | SRV-SW1 Fa0/6 | 10.50.4.169 /27 | 10.50.4.161 | 10.50.4.164 | FTP ON |
| PRINT-SRV1 | Server-PT | SRV-SW1 Fa0/7 | 10.50.4.170 /27 | 10.50.4.161 | 10.50.4.164 | (label: print server) |
| NAS-01 | Server-PT | SRV-SW1 Fa0/8 | 10.50.4.171 /27 | 10.50.4.161 | 10.50.4.164 | FTP ON (label: NAS) |
| UPS-01 | Server-PT (closest device; label "UPS – network mgmt card") | SRV-SW1 Fa0/10 | 10.50.5.22 /28 | 10.50.5.17 | – | all services OFF |
| KVM-01 | PC-PT (label "KMS/KVM admin access console") | SRV-SW1 Fa0/11 | 10.50.5.23 /28 | 10.50.5.17 | 10.50.4.164 | – |
| IDS-IPS1 | Server-PT (label "Hardware IDS/IPS sensor") | CORE-SW1 Gi1/0/3 | 10.50.5.21 /28 | 10.50.5.17 | – | all services OFF |
| WEB-DMZ1 | Server-PT | DMZ-SW1 Fa0/1 | 10.50.4.242 /28 | 10.50.4.241 | (blank) | HTTP ON, edit index.html (public campus page) |
| PROXY-DMZ1 | Server-PT (label "Proxy server") | DMZ-SW1 Fa0/2 | 10.50.4.243 /28 | 10.50.4.241 | (blank) | HTTP ON |
| INET-HOST1 | PC-PT | INET-SW1 Fa0/1 | 192.0.2.10 /24 | 192.0.2.1 | 192.0.2.20 | – |
| INET-SRV1 | Server-PT | INET-SW1 Fa0/2 | 192.0.2.20 /24 | 192.0.2.1 | 192.0.2.20 | HTTP ON, DNS ON |

Turn off services you don't need (for example DHCP and DNS on servers that aren't DNS-SRV1 or DHCP-SRV1). On non-DHCP servers, make sure DHCP is **Off**.

### DNS-SRV1 records (internal view)

| Name | Type | Address |
|---|---|---|
| www.campus.lab | A | 10.50.4.242 |
| proxy.campus.lab | A | 10.50.4.243 |
| app1.campus.lab | A | 10.50.4.166 |
| app2.campus.lab | A | 10.50.4.167 |
| files.campus.lab | A | 10.50.4.168 |
| backup.campus.lab | A | 10.50.4.169 |
| print.campus.lab | A | 10.50.4.170 |
| nas.campus.lab | A | 10.50.4.171 |
| www.internet.test | A | 192.0.2.20 |

### INET-SRV1 DNS records (public view)

| Name | Type | Address |
|---|---|---|
| www.campus.lab | A | 198.51.100.2 |
| www.internet.test | A | 192.0.2.20 |

Internal users resolve www.campus.lab to the private DMZ address (10.50.4.242). Internet users resolve it to the public static NAT address (198.51.100.2). This is called split-horizon DNS.

### DHCP-SRV1 pools (Services → DHCP)

For every pool: **DNS Server = 10.50.4.164**, TFTP/WLC blank. Click **Add** after each pool.

| Pool Name | Default Gateway | Start IP | Subnet Mask | Max Users |
|---|---|---|---|---|
| CS | 10.50.3.129 | 10.50.3.139 | 255.255.255.192 | 52 |
| BUSINESS | 10.50.3.193 | 10.50.3.203 | 255.255.255.192 | 52 |
| ADMIN | 10.50.4.193 | 10.50.4.199 | 255.255.255.240 | 8 |
| IT-SANDBOX | 10.50.4.225 | 10.50.4.231 | 255.255.255.240 | 8 |
| IT-STAFF | 10.50.4.209 | 10.50.4.215 | 255.255.255.240 | 8 |
| ENGINEERING | 10.50.4.1 | 10.50.4.11 | 255.255.255.192 | 52 |
| MATH-SCIENCE | 10.50.4.65 | 10.50.4.75 | 255.255.255.224 | 20 |
| HUMANITIES | 10.50.4.97 | 10.50.4.107 | 255.255.255.224 | 20 |
| ARTS-COMM | 10.50.4.129 | 10.50.4.139 | 255.255.255.224 | 20 |
| WIFI-A | 10.50.0.1 | 10.50.0.11 | 255.255.255.0 | 244 |
| WIFI-B | 10.50.1.1 | 10.50.1.11 | 255.255.255.0 | 244 |
| WIFI-C | 10.50.2.1 | 10.50.2.11 | 255.255.255.0 | 244 |
| WIFI-OUTDOOR | 10.50.3.1 | 10.50.3.11 | 255.255.255.128 | 116 |
| serverPool (built-in, can't be deleted) | 10.50.4.161 | 10.50.4.180 | 255.255.255.224 | 5 |

Each pool's Start IP sits **above** the static block for its subnet. That works as the exclusion: the server can never lease a printer's or gateway's address.

---

## 4. Endpoint port maps

**PCs** use DHCP (Desktop → IP Configuration → DHCP). **Printers** are static: set IP, mask, gateway and DNS 10.50.4.164 in Config → FastEthernet0 / Settings.

### BLDGA-F1-SW1 (Building A, Floor 1)
| Ports | Devices | VLAN | Addressing |
|---|---|---|---|
| Fa0/1–20 | LABA-PC01 … LABA-PC20 (Computer Lab A, room A110) | 10 CS | DHCP |
| Fa0/21 | AP-A-F1-01 (west wing: Lab A, server room corridor) | 90 | – |
| Fa0/22 | AP-A-F1-02 (east wing: admin/IT offices, lecture rooms) | 90 | – |

### BLDGA-F1-SW2 (Building A, Floor 1)
| Port | Device | VLAN | Addressing |
|---|---|---|---|
| Fa0/1–5 | A-CS-LEC01 … LEC05 (rooms A101–A105) | 10 | DHCP |
| Fa0/6–7 | A-CS-OFF01-PC, A-CS-OFF02-PC | 10 | DHCP |
| Fa0/8 | A-CS-OFF01-PRN | 10 | 10.50.3.130 /26 gw 10.50.3.129 |
| Fa0/9 | A-CS-OFF02-PRN | 10 | 10.50.3.131 /26 gw 10.50.3.129 |
| Fa0/10–13 | A-ADM-OFF01-PC … OFF04-PC | 30 | DHCP |
| Fa0/14–17 | A-ADM-OFF01-PRN … OFF04-PRN | 30 | 10.50.4.194 – .197 /28 gw 10.50.4.193 |
| Fa0/18–19 | A-IT-OFF01-PC, A-IT-OFF02-PC | 45 | DHCP |
| Fa0/20–21 | A-IT-OFF01-PRN, A-IT-OFF02-PRN | 45 | 10.50.4.210, .211 /28 gw 10.50.4.209 |
| Fa0/22–23 | SANDBOX-PC1, SANDBOX-PC2 (IT test bench) | 40 | DHCP |

### BLDGA-F2-SW1 (Building A, Floor 2)
| Ports | Devices | VLAN | Addressing |
|---|---|---|---|
| Fa0/1–10 | LABB-PC01 … LABB-PC10 (Computer Lab B, room A210) | 20 | DHCP |
| Fa0/11–15 | A-BUS-LEC01 … LEC05 (rooms A201–A205) | 20 | DHCP |
| Fa0/16 | AP-A-F2-01 (west wing: Lab B, lecture rooms) | 90 | – |
| Fa0/17 | AP-A-F2-02 (east wing: faculty offices) | 90 | – |

### BLDGA-F2-SW2 (Building A, Floor 2)
| Ports | Devices | VLAN | Addressing |
|---|---|---|---|
| Fa0/1–4 | A-CS-OFF03-PC … OFF06-PC | 10 | DHCP |
| Fa0/5–8 | A-CS-OFF03-PRN … OFF06-PRN | 10 | 10.50.3.132 – .135 /26 gw 10.50.3.129 |
| Fa0/9–14 | A-BUS-OFF01-PC … OFF06-PC | 20 | DHCP |
| Fa0/15–20 | A-BUS-OFF01-PRN … OFF06-PRN | 20 | 10.50.3.194 – .199 /26 gw 10.50.3.193 |

### OUTDOOR-SW1 (outdoor common area feed)
| Port | Device | VLAN |
|---|---|---|
| Fa0/1 | AP-OUTDOOR-01 (Building A wall, facing the quad) | 93 |
| Fa0/2 | AP-OUTDOOR-02 (light pole between Buildings B and C) | 93 |

### BLDGB-F1-SW1 (Building B, Floor 1)
| Ports | Devices | VLAN | Addressing |
|---|---|---|---|
| Fa0/1–15 | LABC-PC01 … LABC-PC15 (Computer Lab C, room B110) | 50 | DHCP |
| Fa0/16–20 | B-ENG-LEC01 … LEC05 (rooms B101–B105) | 50 | DHCP |
| Fa0/21 | AP-B-F1-01 (west wing: Lab C) | 91 | – |
| Fa0/22 | AP-B-F1-02 (east wing: lecture rooms, offices) | 91 | – |

### BLDGB-F1-SW2 (Building B, Floor 1)
| Ports | Devices | VLAN | Addressing |
|---|---|---|---|
| Fa0/1–7 | B-ENG-OFF01-PC … OFF07-PC | 50 | DHCP |
| Fa0/8–14 | B-ENG-OFF01-PRN … OFF07-PRN | 50 | 10.50.4.2 – .8 /26 gw 10.50.4.1 |

### BLDGB-F2-SW1 (Building B, Floor 2)
| Ports | Devices | VLAN | Addressing |
|---|---|---|---|
| Fa0/1–4 | B-MS-LEC01 … LEC04 (rooms B201–B204) | 60 | DHCP |
| Fa0/5–11 | B-MS-OFF01-PC … OFF07-PC | 60 | DHCP |
| Fa0/12–18 | B-MS-OFF01-PRN … OFF07-PRN | 60 | 10.50.4.66 – .72 /27 gw 10.50.4.65 |
| Fa0/19 | AP-B-F2-01 (west wing) | 91 | – |
| Fa0/20 | AP-B-F2-02 (east wing) | 91 | – |

### BLDGC-F1-SW1 (Building C, Floor 1)
| Ports | Devices | VLAN | Addressing |
|---|---|---|---|
| Fa0/1–4 | C-HUM-LEC01 … LEC04 (rooms C101–C104) | 70 | DHCP |
| Fa0/5–10 | C-HUM-OFF01-PC … OFF06-PC | 70 | DHCP |
| Fa0/11–16 | C-HUM-OFF01-PRN … OFF06-PRN | 70 | 10.50.4.98 – .103 /27 gw 10.50.4.97 |
| Fa0/17 | AP-C-F1-01 (west wing) | 92 | – |
| Fa0/18 | AP-C-F1-02 (east wing) | 92 | – |

### BLDGC-F2-SW1 (Building C, Floor 2)
| Ports | Devices | VLAN | Addressing |
|---|---|---|---|
| Fa0/1–4 | C-ART-LEC01 … LEC04 (rooms C201–C204) | 80 | DHCP |
| Fa0/5–9 | C-ART-OFF01-PC … OFF05-PC | 80 | DHCP |
| Fa0/10–14 | C-ART-OFF01-PRN … OFF05-PRN | 80 | 10.50.4.130 – .134 /27 gw 10.50.4.129 |
| Fa0/15 | AP-C-F2-01 (west wing) | 92 | – |
| Fa0/16 | AP-C-F2-02 (east wing) | 92 | – |

### Wireless clients
| Name | Device | Placed in | Expected subnet |
|---|---|---|---|
| LAPTOP-A-01 | Laptop-PT + WPC300N | Building A | 10.50.0.0/24 |
| LAPTOP-B-01 | Laptop-PT + WPC300N | Building B | 10.50.1.0/24 |
| LAPTOP-C-01 | Laptop-PT + WPC300N | Building C | 10.50.2.0/24 |
| LAPTOP-OUT-01 | Laptop-PT + WPC300N | Outdoor common area | 10.50.3.0/25 |
| PHONE-OUT-01 | Smartphone-PT | Outdoor common area | 10.50.3.0/25 |

---

## 5. Endpoint totals (rubric check)

| Item | Required | Placed |
|---|---|---|
| Computer Lab A PCs | 20 | 20 (LABA-PC01–20) |
| Computer Lab B PCs | 10 | 10 (LABB-PC01–10) |
| Computer Lab C PCs | 15 | 15 (LABC-PC01–15) |
| Lecture PCs, Building A | 10 | 10 (5 CS + 5 BUS) |
| Lecture PCs, Building B | 9 | 9 (5 ENG + 4 MS) |
| Lecture PCs, Building C | 8 | 8 (4 HUM + 4 ART) |
| Office PC + printer pairs, Building A | 18 | 18 (6 CS, 6 BUS, 4 ADM, 2 IT) |
| Office PC + printer pairs, Building B | 14 | 14 (7 ENG, 7 MS) |
| Office PC + printer pairs, Building C | 11 | 11 (6 HUM, 5 ART) |
| Access points | all floors + outdoor | 14 (2 per floor × 6 floors + 2 outdoor) |
