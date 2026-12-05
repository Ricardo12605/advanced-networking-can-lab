# Verification and Testing

All tests were run in Cisco Packet Tracer 9.0 on the final `CAN_Project_Final.pkt`.
Evidence screenshots are in [`screenshots/`](screenshots). Each file is named after its test number.

> Results recorded on 2026-12-04. Some tests have extra screenshots with a suffix, for example `09-internet-nat.jpg` and `18-hsrp-core2-active.jpg`.

Method: tests go from local to remote (self → gateway → other VLAN → other building → servers → Internet), followed by the security tests that are expected to fail.

---

## Summary table

| # | Test | Source | Destination | Command / method | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|---|---|---|
| 1 | Department workstation → local gateway | LABA-PC01 (CS, 10.50.3.140) | 10.50.3.129 (VLAN 10 SVI) | `ping 10.50.3.129` | Replies | 10.50.3.140/26, gw .129, DNS .164; 4/4 replies | PASS | `01-gateway.jpg` |
| 2 | Department workstation → other building | A-CS-LEC01 (Bldg A) | B-ENG-OFF01-PRN 10.50.4.2 (Bldg B) | `ping 10.50.4.2` | Replies | Replies | PASS | `02-inter-building.jpg` |
| 3 | Department workstation → campus server | LABC-PC01 (Eng, Bldg B) | FILE-SRV1 10.50.4.168 | `ping 10.50.4.168`, Browser `http://app1.campus.lab` | Replies / page loads | 10.50.4.11/26 (VLAN 50); 2/4 replies (first 2 lost to ARP); page loads | PASS | `03-server.jpg` |
| 4 | Wireless client → wireless gateway | LAPTOP-A-01 | 10.50.0.1 | `ipconfig`, `ping 10.50.0.1` | Address in 10.50.0.0/24, replies | 10.50.0.13/24, gw 10.50.0.1; 4/4 replies | PASS | `04-wifi-gateway.jpg`, `14-wifi-vlan90-laptop-a.jpg` |
| 5 | Wireless client → campus server | LAPTOP-B-01 | APP-SRV1 10.50.4.166 | `ping 10.50.4.166`, Browser `http://app1.campus.lab` | Replies / page loads | 4/4 replies; browser loads APP-SRV1's page | PASS | `05-wifi-server.jpg`, `05-wifi-server-browser.jpg` |
| 6 | Wireless client → simulated Internet | LAPTOP-OUT-01 | INET-SRV1 192.0.2.20 | `ping 192.0.2.20`, Browser `http://www.internet.test` | Replies / page loads | Replies; browser loads INET-SRV1's page | PASS | `06-wifi-internet.jpg`, `06-wifi-internet-browser.jpg` |
| 7 | Administrative workstation → permitted server-room device | A-ADM-OFF01-PC | FILE-SRV1 10.50.4.168, PRINT-SRV1 10.50.4.170 | `ping` both | Replies | 10.50.4.199/28 (VLAN 30); FILE-SRV1 4/4, PRINT-SRV1 2/4 (ARP) | PASS | `07-admin-server.jpg` |
| 8 | IT workstation → infrastructure device | A-IT-OFF01-PC (VLAN 45) | BLDGB-F1-SW1 mgmt 10.50.5.34, CORE-SW1 10.50.5.18 | `ping`, then `ssh -l netadmin 10.50.5.34` | Replies, SSH login prompt | Ping replies. SSH as netadmin / password-2: login banner, `BLDGB-F1-SW1#` prompt, `show ip ssh` → SSH 2.0 enabled | PASS | `08-it-infra.jpg` |
| 9 | Internal workstation → Internet | C-HUM-OFF01-PC (Bldg C) | INET-HOST1 192.0.2.10 | `ping 192.0.2.10`; on EDGE-RTR1 `show ip nat translations` | Replies; PAT entry for 203.0.113.2 | 10.50.4.107/27 (VLAN 70); 3/4 replies; NAT shows `icmp 203.0.113.2:1` ↔ `10.50.4.107:1` and static 198.51.100.2 ↔ 10.50.4.242 | PASS | `09-internet.jpg` |
| 10 | External host → public DMZ web server | INET-HOST1 | 198.51.100.2 (WEB-DMZ1) | Browser `http://198.51.100.2` and `http://www.campus.lab` | Campus public page loads | Both URLs load the campus public page | PASS | `10-dmz-web.jpg` |
| 11a | External host → internal workstation **(must fail)** | INET-HOST1 | LABA-PC01 10.50.3.140 | `ping 10.50.3.140` | **Fails** | "Destination host unreachable" from 192.0.2.1 (ISP-RTR1) | PASS (blocked) | `11a-ext-blocked.jpg` |
| 11b | Outside segment → internal server **(must fail)** | EDGE-RTR1 (outside the firewall) | APP-SRV1 10.50.4.166 port 80; control: WEB-DMZ1 10.50.4.242 port 80 | `telnet 10.50.4.166 80`, then `telnet 10.50.4.242 80` | **APP-SRV1 fails** (dropped by CAMPUS-FW1); WEB-DMZ1 opens | APP-SRV1: connection timed out. WEB-DMZ1: Open. `show access-list`: deny hitcnt 12, www permit hitcnt 2 | PASS (blocked) | `11b-fw-blocked.jpg` |
| 12 | IT Sandbox → admin resource **(must fail)** | SANDBOX-PC1 (VLAN 40) | A-ADM-OFF01-PRN 10.50.4.194, FILE-SRV1 10.50.4.168 | `ping` both | **Fails** – "Destination host unreachable" from 10.50.4.225 | "Destination host unreachable" from 10.50.4.225 | PASS (blocked) | `12-sandbox-blocked.jpg` |
| 12b | IT Sandbox → Internet (control test) | SANDBOX-PC1 | 192.0.2.10 | `ping 192.0.2.10` | Replies (sandbox is isolated, not broken) | Replies | PASS | `12b-sandbox-internet.jpg` |
| 13 | Inter-building routing | BLDGC-DIST-SW1 / C-ART-OFF01-PC | B-MS-OFF01-PRN 10.50.4.66 | `show ip ospf neighbor`, `show ip route ospf`, `tracert 10.50.4.66` | 2 FULL neighbors per distribution switch; path DIST-C → CORE → DIST-B | 1.1.1.1 and 2.2.2.2 FULL; OSPF routes load-shared over both cores; tracert 10.50.4.129 → 10.50.5.57 → 10.50.5.54 → 10.50.4.66 | PASS | `13-ospf.jpg` |
| 14 | DHCP assignment | one PC in each of VLANs 10, 20, 30, 40, 45, 50, 60, 70, 80, 90–93 | DHCP-SRV1 via relay | `ipconfig /all` | IP inside the correct pool, correct mask, gateway, DNS 10.50.4.164 | All correct, DHCP server 10.50.4.165, DNS 10.50.4.164 – see breakdown below. Wireless VLANs 90–93 each shown with a laptop in its own building / outdoor area | PASS | `14-dhcp-*.jpg`, `14-wifi-*.jpg` |
| 15 | DNS resolution | B-MS-OFF02-PC; INET-HOST1 | www.campus.lab | `nslookup www.campus.lab` on both | Inside → 10.50.4.242; Internet → 198.51.100.2 | Inside: 10.50.4.242 (server 10.50.4.164). Internet: 198.51.100.2 (server 192.0.2.20) | PASS | `15-dns.jpg` |
| 16 | Non-IT user → switch management **(must fail)** | LABA-PC02 (CS) | BLDGB-F1-SW1 10.50.5.34 | `ping 10.50.5.34` | **Fails** – MGMT-PROTECT | Destination host unreachable | PASS (blocked) | `16-mgmt-blocked.jpg` |
| 17 | Internal → DMZ web (internal path) | A-BUS-OFF01-PC | www.campus.lab | Browser | Page loads from 10.50.4.242 | First run failed (timeouts). After adding `DMZ_IN` on CAMPUS-FW1: ping 3/4, page loads | PASS (after fix) | `17-internal-dmz.jpg` |
| 18 | Server gateway redundancy (HSRP) | DNS-SRV1 | 10.50.4.161 | `show standby brief` on both cores; shut CORE-SW1 Gi1/0/2, `ping 10.50.4.168` from a remote PC; `no shut` | CORE-SW2 becomes Active; servers stay reachable | Before: CORE-SW1 Active (pri 110), CORE-SW2 Standby. After shut: CORE-SW2 "Vlan100 Grp 100 Standby -> Active"; LAPTOP-B-01 → FILE-SRV1 3/4 (one lost during failover). After `no shut`: CORE-SW1 preempts back to Active | PASS | `18-hsrp-*.jpg` |

### Test 14 breakdown

| VLAN | PC | Address / mask | Gateway |
|---|---|---|---|
| 10 | LABA-PC01 | 10.50.3.140 /26 | 10.50.3.129 |
| 20 | A-BUS-OFF01-PC | 10.50.3.203 /26 | 10.50.3.193 |
| 30 | A-ADM-OFF01-PC | 10.50.4.199 /28 | 10.50.4.193 |
| 40 | SANDBOX-PC1 | 10.50.4.231 /28 | 10.50.4.225 |
| 45 | A-IT-OFF01-PC | 10.50.4.215 /28 | 10.50.4.209 |
| 50 | LABC-PC01 | 10.50.4.11 /26 | 10.50.4.1 |
| 60 | B-MS-OFF02-PC | 10.50.4.75 /27 | 10.50.4.65 |
| 70 | C-HUM-OFF01-PC | 10.50.4.107 /27 | 10.50.4.97 |
| 80 | C-ART-OFF01-PC | 10.50.4.139 /27 | 10.50.4.129 |
| 90 | LAPTOP-A-01 | 10.50.0.13 /24 | 10.50.0.1 |
| 91 | LAPTOP-B-01 | 10.50.1.14 /24 | 10.50.1.1 |
| 92 | LAPTOP-C-01 | 10.50.2.12 /24 | 10.50.2.1 |
| 93 | LAPTOP-OUT-01 | 10.50.3.11 /25 | 10.50.3.1 |

Each laptop above also pinged its own gateway 4/4 (`14-wifi-vlan90-laptop-a.jpg` … `14-wifi-vlan93-laptop-out.jpg`).

**Note on wireless (tests 4 and 14).** Every AP uses the same SSID and passphrase, so clients can roam, and Packet Tracer associates a laptop with the AP that is in range in the **Physical** view. In the first test run every device sat in one building on the Physical map, so laptops joined whichever AP they picked (for example LAPTOP-A-01 landed on VLAN 91), and no laptop reached VLAN 93. The Physical view now has three separate buildings (Building A, B, C) and the outdoor APs placed between them in the city map. Each building's APs and laptop are inside that building. After `ipconfig /renew` every laptop got an address from its own area's wireless subnet, as the table above shows. (LAPTOP-A-02 was renamed LAPTOP-C-01 to match the device inventory.)

**Change made during testing (test 17).** Packet Tracer's ASA did not let WEB-DMZ1's replies back to the inside, so internal users couldn't open www.campus.lab. CAMPUS-FW1 now has a `DMZ_IN` ACL on the dmz interface (see `configs/edge/CAMPUS-FW1.txt`). It permits only web and echo-reply traffic from the DMZ to campus and denies every other connection the DMZ starts toward 10.50.0.0/16. After the change, test 10 was run again and still passes.

**Note on test 6 and first requests.** Straight after a change or a file load, the first request across the firewall can time out while ARP and routing settle: the first browser attempt from LAPTOP-OUT-01 showed a blank page, and after reopening the file the first pings to 192.0.2.10 were lost. Retrying a few seconds later works every time. An extra `OUTSIDE_IN` permit for web replies was tried during troubleshooting, and then removed after the page was shown to load without it. The firewall config is unchanged from `configs/edge/CAMPUS-FW1.txt`.

**Final reopen check.** `CAN_Project_Final_Backup.pkt` was opened in a fresh load. After about a minute of convergence, C-HUM-OFF01-PC (Building C) got its DHCP address, pinged its gateway, Building B's Wi-Fi gateway 10.50.1.1 and the Internet host 192.0.2.10 (4/4), and loaded `http://www.internet.test` (`19-reopen-pings.jpg`, `19-reopen-internet-browser.jpg`). `CAN_Project_Final.pkt` is byte-for-byte the same file.

---

## Explanation of the tests that are designed to fail

**Test 11a – External host → internal workstation.** Internal hosts use private 10.50.0.0/16 addresses and leave the campus only through PAT on EDGE-RTR1. The Internet has no route to 10.50.0.0/16, and no inbound static translation exists for any workstation. ISP-RTR1 therefore has nowhere to send the packet, and Packet Tracer shows *Request timed out* or *Destination host unreachable*. This is correct: unsolicited Internet traffic can't reach campus users.

**Test 11b – Outside segment → internal server.** This shows that the firewall itself enforces the policy, not just the lack of a route. EDGE-RTR1 is on the ASA's *outside* interface (security level 0) and does have a route to 10.50.0.0/16. A TCP connection to APP-SRV1 on port 80 still fails, because `OUTSIDE_IN` only permits TCP/80 to 10.50.4.242 and ends with `deny ip any any`. The same command to WEB-DMZ1 opens, which proves the rule is selective. `show access-list` on CAMPUS-FW1 shows the deny hit count going up. ICMP is permitted on the outside, so ping can't be used for this test (see the note in `configs/edge/CAMPUS-FW1.txt`).

**Test 12 – IT Sandbox → admin resource.** `SANDBOX-IN` is applied inbound on the VLAN 40 gateway. It denies every destination in 10.50.0.0/16 except DHCP and DNS-SRV1. The sandbox gateway (10.50.4.225) replies with ICMP *Destination host unreachable* (administratively prohibited). Test 12b proves the PC itself works and can still reach the Internet, so the failure is the security policy and not a misconfiguration. `ADMIN-PROTECT` on VLAN 30 is a second, independent layer that would also block this traffic.

**Test 16 – Non-IT user → switch management.** `MGMT-PROTECT` on every VLAN 99 gateway only admits IT-STAFF (10.50.4.208/28) and the management networks. A lab PC can't even ping infrastructure management addresses, while Test 8 shows that an IT workstation can.

---

## Supporting command output to capture

| Device | Command | What it proves |
|---|---|---|
| CORE-SW1 | `show ip ospf neighbor` | 4 FULL adjacencies |
| BLDGA-DIST-SW1 | `show ip route` | OSPF routes to Bldg B/C VLANs, `O*E2` default |
| BLDGA-DIST-SW1 | `show ip interface brief` | All SVIs up/up |
| BLDGA-F1-SW1 | `show vlan brief`, `show interfaces trunk` | Ports in correct VLANs, trunk with native 999 |
| CORE-SW1 / CORE-SW2 | `show standby brief` | HSRP Active / Standby |
| EDGE-RTR1 | `show ip nat translations` | Static NAT + dynamic PAT entries |
| CAMPUS-FW1 | `show nameif`, `show route`, `show access-list` | Zones, routes, ACL hit counts |
| CAMPUS-FW1 | `show conn` | Stateful connections from inside users |
| BLDGA-DIST-SW1 | `show access-lists` | Matches on SANDBOX-IN / ADMIN-PROTECT / MGMT-PROTECT deny lines |
| CORE-SW1 | `show monitor session 1` | SPAN to IDS-IPS1 (if supported) |
