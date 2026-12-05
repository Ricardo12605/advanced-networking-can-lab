# GitHub Copilot Design Log

AI was used as an **assistant**, not as the engineer. Every recommendation was checked against the lab requirements, subnet math and Packet Tracer's supported command set before it was used.

Tool: the prompts below are written for GitHub Copilot Chat. Under each prompt, **Recommendation** is the recommended answer to that question. Copilot's own responses will be added once Copilot Chat is active on my account. Each entry records the prompt, the recommendation, what I checked, and the decision.

<!--
HOW TO FILL THIS IN (this comment block is hidden on GitHub - delete it when done):
1. Send each prompt below to Copilot Chat exactly as written (or close to it).
2. Add what Copilot ACTUALLY said under "Copilot's recommendation" (2-4 sentences).
   Paste short snippets of the commands it gave if useful.
3. Compare it to the "What I checked" list. The reference values there are the final design.
4. Write Accepted / Modified / Rejected and the technical reason in your own words.
   Only claim a correction if Copilot really got that thing wrong. If Copilot was right
   on every point of one interaction, say "Accepted" and explain why it was right.
5. Take a screenshot of each Copilot chat and save as screenshots/copilot-01.png etc.
You need at least 5 entries, and at least one must be a real Modify/Reject.
Entries 4, 5, 6 and 7 are the most likely to produce something you have to fix.
-->

---

## Interaction 1 – Endpoint requirements per department

**Goal:** turn the building descriptions into a device count per VLAN.

**Prompt:**
```
I am designing a campus network. Building A has 12 classrooms: Computer Lab A
(20 PCs), Computer Lab B (10 PCs), and 10 classrooms with 1 lecture PC each.
It has 18 offices, each with 1 PC and 1 printer, split Computer Science 6,
Business 6, Administration 4, IT 2. Lab A and 5 lecture rooms belong to CS;
Lab B and 5 lecture rooms belong to Business.
Building B: Lab C (15 PCs, Engineering), 9 lecture PCs (5 Engineering,
4 Math & Science), 14 offices (7 Engineering, 7 Math & Science).
Building C: 8 lecture PCs (4 Humanities, 4 Arts & Communication),
11 offices (6 Humanities, 5 Arts & Communication).
Calculate the number of wired devices (PCs + printers) per department.
```

**Recommendation:** Count each department as lab PCs + lecture PCs + 2 per office (one PC and one printer).
- CS = 20 + 5 + 6×2 = **37**
- Business = 10 + 5 + 6×2 = **27**
- Administration = 4×2 = **8**
- IT staff = 2×2 = **4**
- Engineering = 15 + 5 + 7×2 = **34**
- Math & Science = 4 + 7×2 = **18**
- Humanities = 4 + 6×2 = **16**
- Arts & Communication = 4 + 5×2 = **14**

Total: 158 wired endpoints (Building A 76, B 52, C 30). Keep wireless clients, servers and network devices out of these counts, because they get their own VLANs.

**What I checked:** I counted each department by hand. The correct totals are CS 37, Business 27, Admin 8, IT staff 4, Engineering 34, Math & Science 18, Humanities 16, Arts & Comm 14 (158 wired endpoints). I also checked that the classroom and office totals per building match the lab sheet (12/18, 10/14, 8/11).

**Decision:** Accepted

**Technical reason:** My hand count gave the same eight totals (158 wired endpoints), and the building totals match the lab sheet. Counting each office as two devices (PC + printer) is correct, and leaving wireless clients and servers out is right because they get their own VLANs and would otherwise be counted twice.

<!-- Typical issues: forgetting the printers, double counting lab rooms as lecture rooms,
     or forgetting that each office needs BOTH a PC and a printer. -->

---

## Interaction 2 – CIDR / VLSM subnet sizing

**Goal:** choose a prefix for each VLAN that fits current devices plus growth, without defaulting to /24.

**Prompt:**
```
Using the private block 10.50.0.0/16 and VLSM, recommend a CIDR prefix for each
network. Add 1 address for the default gateway and 50% growth.
Hosts: CS 37, Business 27, Engineering 34, Math&Science 18, Humanities 16,
Arts&Comm 14, Administration 8, IT Staff 4, IT Sandbox 6, Servers 10,
DMZ 3 (plus 3 planned public services), Wireless Building A 160,
Wireless Building B 150, Wireless Building C 120, Wireless Outdoor 60.
Show the host-bit calculation for each and allocate addresses largest subnet
first starting at 10.50.0.0, with no overlaps.
```

**Recommendation:** Need = (hosts + 1) × 1.5, rounded up. Then take the smallest prefix with 2^h − 2 ≥ need.
- **/24 (254 usable):** Wireless A 242, Wireless B 227, Wireless C 182
- **/25 (126):** Outdoor 92
- **/26 (62):** CS 57, Engineering 53, Business 42
- **/27 (30):** Math & Science 29, Humanities 26, Arts 23, Servers 17
- **/28 (14):** Administration 14, Sandbox 11, DMZ 11, IT Staff 8

Administration fills its /28 exactly, so note it as the first VLAN to resize. Allocate largest first from 10.50.0.0:
- Wireless A/B/C: 10.50.0.0/24, 10.50.1.0/24, 10.50.2.0/24
- Outdoor: 10.50.3.0/25
- CS 10.50.3.128/26, Business 10.50.3.192/26, Engineering 10.50.4.0/26
- The /27s from 10.50.4.64, then the /28s from 10.50.4.192
- 10.50.5.0 onwards for management and point-to-point links

**What I checked:**
- Formula `(hosts + 1) × 1.5`, then the smallest `h` with `2^h − 2 ≥ need`.
- Expected: wireless A/B/C /24, outdoor /25, CS/Business/Engineering /26, Math&Sci/Humanities/Arts/Servers /27, Admin/IT Staff/Sandbox/DMZ /28.
- Each network address must be a multiple of its block size (e.g. a /26 can start at .0, .64, .128 or .192 only).
- Final allocation: see `ip-addressing.md` §4.

**Decision:** Accepted

**Technical reason:** Each prefix follows (hosts + 1) x 1.5 and the smallest h with 2^h - 2 >= need, which I checked for every VLAN. No department gets a wasteful /24, CS gets a /26 because a /27 (30 usable) is too small, and every network starts on a multiple of its block size. I kept the note that Administration fills its /28 exactly, so it is the first VLAN to resize.

<!-- Things to look for: Copilot giving /24 to every department ("for simplicity"),
     choosing /27 for CS (30 usable < 38 needed even before growth), forgetting the gateway
     address, or a /26 starting at a non-boundary like 10.50.3.100. Any of these = Modified. -->

---

## Interaction 3 – Overlap and boundary verification

**Goal:** have Copilot double-check my finished addressing table.

**Prompt:**
```
Check this IPv4 plan for overlapping subnets, invalid network boundaries,
and whether each gateway is inside its subnet. For each subnet list the
network address, first usable, last usable and broadcast address.
10.50.0.0/24 gw .1, 10.50.1.0/24 gw .1, 10.50.2.0/24 gw .1,
10.50.3.0/25 gw 10.50.3.1, 10.50.3.128/26 gw 10.50.3.129,
10.50.3.192/26 gw 10.50.3.193, 10.50.4.0/26 gw 10.50.4.1,
10.50.4.64/27 gw .65, 10.50.4.96/27 gw .97, 10.50.4.128/27 gw .129,
10.50.4.160/27 gw .161, 10.50.4.192/28 gw .193, 10.50.4.208/28 gw .209,
10.50.4.224/28 gw .225, 10.50.4.240/28 gw .241, 10.50.5.0/28 gw .1,
10.50.5.16/28 gw .17, 10.50.5.32/29 gw .33, 10.50.5.40/29 gw .41,
and nine /30 links starting at 10.50.5.48.
```

**Recommendation:** The plan is valid: there are no overlaps, every network starts on a multiple of its block size, and every gateway is the first usable address. Spot values:

| Subnet | Usable range | Broadcast |
|---|---|---|
| 10.50.3.0/25 | .1–.126 | .127 |
| 10.50.3.128/26 | .129–.190 | .191 |
| 10.50.3.192/26 | .193–.254 | .255 |
| 10.50.4.240/28 | .241–.254 | .255 |
| 10.50.5.32/29 | .33–.38 | .39 |
| 10.50.5.40/29 | .41–.46 | .47 |

The nine /30 links run from 10.50.5.48/30 to 10.50.5.80/30 (last broadcast 10.50.5.83), so 10.50.5.84 onwards is free. Write the gateways in full in the table (10.50.4.65, not ".65") so they can't be misread.

**What I checked:** each broadcast address by hand. For example 10.50.3.128/26 → broadcast 10.50.3.191; 10.50.4.240/28 → broadcast 10.50.4.255; 10.50.5.40/29 → broadcast 10.50.5.47; the last /30 is 10.50.5.80/30 → broadcast 10.50.5.83. There are no overlaps, and each subnet starts at the previous broadcast + 1.

**Decision:** Accepted

**Technical reason:** I recalculated every broadcast address and they match (for example 10.50.3.128/26 ends at .191 and 10.50.5.40/29 ends at .47). Each subnet starts at the previous broadcast + 1, so nothing overlaps, and every gateway is the first usable address. I also took the advice to write gateways in full in `ip-addressing.md`.

<!-- Watch for: a wrong broadcast (e.g. saying 10.50.3.0/25 ends at .128), or calling
     10.50.3.128 usable. Correct Copilot if it does this. -->

---

## Interaction 4 – Distribution switch: VLANs, SVIs, trunks, DHCP relay

**Goal:** get a starting config for BLDGB-DIST-SW1 (Catalyst 3650 in Packet Tracer).

**Prompt:**
```
Write a Cisco IOS configuration for a Catalyst 3650-24PS in Packet Tracer named
BLDGB-DIST-SW1. It is the Layer 3 gateway for VLAN 50 (10.50.4.0/26, gw .1),
VLAN 60 (10.50.4.64/27, gw .65), VLAN 91 wireless (10.50.1.0/24, gw .1) and
VLAN 99 management (10.50.5.32/29, gw .33). DHCP is on a central server at
10.50.4.165. Gi1/0/1-3 are trunks to three 2960 access switches with native
VLAN 999. Gi1/1/1 and Gi1/1/2 are routed fiber uplinks to two core switches:
10.50.5.54/30 and 10.50.5.66/30.
```

**Recommendation:**
- Enable `ip routing`. Create VLANs 50, 60, 91 and 99, plus 999 as an unused native VLAN.
- Give each SVI the first usable address with its correct mask:
  - VLAN 50: 10.50.4.1 255.255.255.192
  - VLAN 60: 10.50.4.65 255.255.255.224
  - VLAN 91: 10.50.1.1 255.255.255.0
  - VLAN 99: 10.50.5.33 255.255.255.248
- Add `ip helper-address 10.50.4.165` to VLANs 50, 60 and 91 only. VLAN 99 has no DHCP clients.
- Gi1/0/1–3: `switchport mode trunk`, `switchport trunk native vlan 999`, `switchport trunk allowed vlan 50,60,91,99`.
- Gi1/1/1 and Gi1/1/2: `no switchport`, then `ip address 10.50.5.54 255.255.255.252` and `ip address 10.50.5.66 255.255.255.252`.
- Don't create DHCP pools on the switch; the central server handles DHCP.
- In Packet Tracer, fit the AC power supply and GLC-LH-SMD modules to the 3650 first, or the fiber uplinks stay down.

**What I checked:**
- `ip routing` is present (without it the SVIs don't route).
- Interface names match the 3650 (`GigabitEthernet1/0/x`, `1/1/x`), not `Gi0/x` or `Fa0/x`.
- Uplinks use `no switchport` before `ip address`.
- `ip helper-address 10.50.4.165` is on every client SVI, but **not** on VLAN 99 (no DHCP clients there).
- Masks: /26 = 255.255.255.192, /27 = 255.255.255.224, /29 = 255.255.255.248.
- Native VLAN 999 matches on both ends; the allowed VLAN list is restricted.
- My final version: `configs/distribution/BLDGB-DIST-SW1.txt`.

**Decision:** Accepted

**Technical reason:** The config has everything a 3650 gateway needs: `ip routing`, correct `1/0/x` and `1/1/x` interface names, `no switchport` before the uplink IPs, and the right masks for /26, /27, /24 and /29. The helper address is only on the client VLANs, and DHCP stays on the central server. I pasted it into Packet Tracer, and DHCP and inter-VLAN routing worked (tests 1, 2 and 14).

<!-- Common Copilot mistakes here: omits "ip routing"; uses "interface gi0/1" (3560/2960
     naming); puts the IP on the uplink without "no switchport"; uses the DHCP server's
     address as the SVI gateway; adds "ip dhcp pool" on the switch when the design uses a
     central server; uses a /24 mask for every SVI. -->

---

## Interaction 5 – OSPF campus routing and default route

**Goal:** design OSPF between the two cores and three distribution switches, plus a default route to the firewall.

**Prompt:**
```
Design single-area OSPF for a campus with two core Layer 3 switches
(CORE-SW1, CORE-SW2) and three distribution switches. Every distribution switch
has a routed /30 link to each core, and the cores have a /30 between them.
All internal networks are inside 10.50.0.0/16. CORE-SW1 has a link to a firewall
at 10.50.5.78 which is the path to the Internet. OSPF hellos should not be sent
on user VLANs. Give the router ospf configuration for CORE-SW1 and one
distribution switch, and explain how the other switches learn the default route.
```

**Recommendation:**
- Run single-area OSPF (area 0, process 1) with fixed router IDs: CORE-SW1 1.1.1.1, CORE-SW2 2.2.2.2, and 3.3.3.3–5.5.5.5 for the distribution switches.
- On every switch, use `network 10.50.0.0 0.0.255.255 area 0`. That's a wildcard mask, not a subnet mask.
- Add `passive-interface default`, then `no passive-interface` on the routed uplinks only (CORE-SW1 Gi1/1/1–1/1/4, distribution Gi1/1/1–1/1/2). The SVIs are still advertised, but no hellos go to user VLANs.
- On CORE-SW1, add `ip route 0.0.0.0 0.0.0.0 10.50.5.78` and `default-information originate` without `always`. The default route is then advertised only while the firewall link is up.
- The other switches learn it as `O*E2 0.0.0.0/0`.
- The ASA doesn't run OSPF, so it needs a static route back to campus: `route inside 10.50.0.0 255.255.0.0 10.50.5.77`.

**What I checked:**
- Wildcard masks, not subnet masks, in `network` statements (`10.50.0.0 0.0.255.255`, not `255.255.0.0`).
- `passive-interface default` plus `no passive-interface` on the backbone links only.
- Unique router IDs (1.1.1.1 – 5.5.5.5).
- A static default on CORE-SW1 (`ip route 0.0.0.0 0.0.0.0 10.50.5.78`) **plus** `default-information originate`. Without the static route, originate advertises nothing (unless `always` is used, which would black-hole traffic if the firewall link fails).
- The firewall has a return route to 10.50.0.0/16 (OSPF doesn't run on the ASA in this design).

**Decision:** Accepted

**Technical reason:** The `network` statements use a wildcard mask, router IDs are unique, and `passive-interface default` keeps hellos off the user VLANs. Using a static default plus `default-information originate` without `always` is the safer choice because the default route disappears if the firewall link fails. In testing, every switch showed `O*E2 0.0.0.0/0` and the Internet was reachable (tests 9 and 13).

<!-- Likely corrections: subnet mask used as wildcard; "default-information originate always"
     (works in the lab but hides a failed Internet link); suggesting OSPF on the ASA which
     needs extra config in Packet Tracer; forgetting the ASA's route back to 10.50.0.0/16. -->

---

## Interaction 6 – Firewall, DMZ and NAT/PAT

**Goal:** publish the DMZ web server to the Internet while protecting inside networks.

**Prompt:**
```
I have an ASA 5506-X in Packet Tracer with outside (G1/1, 10.50.5.81/30,
security 0), inside (G1/2, 10.50.5.78/30, security 100) and dmz
(G1/3, 10.50.4.241/28, security 50). An edge router (10.50.5.82) does PAT for
10.50.0.0/16 out of 203.0.113.2 and static NAT 10.50.4.242 <-> 198.51.100.2 for
the DMZ web server. Write the ASA config so: inside users can reach the
Internet and ping it; Internet users can reach only HTTP on the DMZ web server;
the DMZ cannot start connections to inside. Also write the edge router NAT config.
```

**Recommendation:** Keep the roles separate: EDGE-RTR1 does all NAT and the ASA only filters and routes, so there's no double NAT.

**EDGE-RTR1:**
- `ip nat inside` on G0/1 (to the ASA) and `ip nat outside` on G0/0 (to the ISP).
- PAT: `access-list 1 permit 10.50.0.0 0.0.255.255` and `ip nat inside source list 1 interface g0/0 overload`.
- Web server: `ip nat inside source static 10.50.4.242 198.51.100.2`.
- A route `10.50.0.0/16 → 10.50.5.81` back through the ASA.
- The ISP needs a route to 198.51.100.0/29 via 203.0.113.2.

**ASA:**
- Interfaces `outside` (security 0), `inside` (100) and `dmz` (50).
- Routes: `route outside 0.0.0.0 0.0.0.0 10.50.5.82` and `route inside 10.50.0.0 255.255.0.0 10.50.5.77`.
- An `OUTSIDE_IN` ACL that permits only `tcp any host 10.50.4.242 eq www` and denies everything else. It uses the server's real private IP, because NAT happens before the ASA.
- `inspect icmp`, `inspect dns` and `inspect http` in the global policy, so replies to inside users come back.
- No ACL for dmz → inside; the security levels already block it.

**What I checked:**
- The outside ACL references the **real (private) IP 10.50.4.242**, because on ASA 8.3+ ACLs match after un-NAT. Here the NAT is on the edge router anyway, so the ASA only ever sees 10.50.4.242.
- New inbound connections are permitted **only** as `tcp ... eq www` to that host. Reject any `permit ip any any` on the outside interface. (Testing later showed Packet Tracer's ASA also needs ICMP permitted; see "Changes made after testing" below.)
- `inspect icmp` is in the global policy. On a real ASA this alone lets ping replies back to inside users.
- On a real ASA no ACL is needed for dmz → inside: the security levels (50 → 100) already block it. (Packet Tracer needed a reply-only `DMZ_IN` ACL; see below.)
- Edge router: `ip nat inside` on G0/1, `ip nat outside` on G0/0, `access-list 1 permit 10.50.0.0 0.0.255.255`, `overload`.
- The ISP needs a route for 198.51.100.0/29 to the edge router, otherwise the static NAT is unreachable.
- My final version: `configs/edge/CAMPUS-FW1.txt` and `configs/edge/EDGE-RTR1.txt`.

**Decision:** Modified

**Technical reason:** The structure was right: NAT only on EDGE-RTR1, the ASA ACL using the real private IP 10.50.4.242, and HTTP as the only new inbound service. But testing in Packet Tracer showed two gaps. Its ASA dropped ping replies on the outside interface even with `inspect icmp`, so I added `permit icmp any any` to `OUTSIDE_IN`. It also did not let WEB-DMZ1 replies back to inside users, so I added a reply-only `DMZ_IN` ACL. Tests 9, 11 and 17 pass with these changes, and the DMZ still cannot start connections to campus.

<!-- Very likely correction: Copilot does NAT on the ASA as well (double NAT), permits all ICMP
     or "any any" inbound to make testing easy, uses the public IP in the ASA ACL, or uses
     pre-8.3 "static (dmz,outside)" syntax that Packet Tracer's ASA rejects. -->

---

## Interaction 7 – IT Sandbox isolation ACL

**Goal:** isolate the IT Sandbox (10.50.4.224/28) from administrative and production systems.

**Prompt:**
```
Write an extended ACL for a Cisco Layer 3 switch to isolate the IT Sandbox VLAN
40 (10.50.4.224/28, gateway 10.50.4.225). Sandbox hosts must still get DHCP via
ip helper-address (server 10.50.4.165), use DNS on 10.50.4.164, and reach the
Internet. They must NOT reach any other campus network in 10.50.0.0/16,
especially Administration 10.50.4.192/28, servers 10.50.4.160/27 and
management 10.50.5.0/26. Tell me which interface and direction to apply it on.
```

**Recommendation:** A named extended ACL `SANDBOX-IN`, applied **inbound on interface VLAN 40**, with the lines in this order:
1. `permit udp any any eq bootps`: the DHCP Discover comes from 0.0.0.0, so it can't match a source-based line.
2. `permit icmp 10.50.4.224 0.0.0.15 host 10.50.4.225`: hosts can ping their own gateway.
3. `permit udp 10.50.4.224 0.0.0.15 host 10.50.4.164 eq domain`: DNS.
4. `deny ip 10.50.4.224 0.0.0.15 10.50.0.0 0.0.255.255`: blocks every campus network.
5. `permit ip 10.50.4.224 0.0.0.15 any`: Internet access.

Inbound on the sandbox SVI stops traffic at its first Layer 3 hop, before it's routed anywhere. One ACL protects admin, servers and management at once.

**What I checked:**
- Applied **inbound on interface VLAN 40**, the closest point to the source. Applying it outbound on the Admin SVI alone would let the sandbox reach servers and management.
- A `permit udp any any eq bootps` comes **first**. The DHCP Discover has source 0.0.0.0, so a source-based permit wouldn't match it and DHCP would break.
- The DNS permit comes **before** the deny of 10.50.0.0/16, because ACLs are processed top-down.
- There's a permit for ICMP to the sandbox's own gateway, so the "ping your gateway" troubleshooting step still works.
- It ends with `permit ip 10.50.4.224 0.0.0.15 any` so the Internet works. Without it the implicit deny blocks everything.
- Wildcard for /28 = 0.0.0.15, /16 = 0.0.255.255.
- My final version: `SANDBOX-IN` in `configs/distribution/BLDGA-DIST-SW1.txt`.

**Decision:** Accepted

**Technical reason:** Applying the ACL inbound on VLAN 40 stops sandbox traffic at its first hop and protects admin, servers and management with one ACL. The line order is correct: DHCP (source 0.0.0.0) and DNS are permitted before the deny of 10.50.0.0/16, and the final permit keeps Internet access. Wildcards are correct (0.0.0.15 and 0.0.255.255). Tests 12 and 12b confirmed it: campus is blocked and the Internet works.

<!-- Likely corrections: deny listed before the DNS permit (DNS breaks); no DHCP permit;
     ACL applied "out" on VLAN 40 (filters traffic TO the sandbox, wrong direction);
     subnet mask 255.255.255.240 used instead of wildcard 0.0.0.15. -->

---

## Interaction 8 (optional) – Wireless security and roaming

**Prompt:**
```
For a campus with three buildings and an outdoor area using autonomous
AccessPoint-PT-N access points in Cisco Packet Tracer, recommend how to provide
one SSID everywhere, the strongest wireless security Packet Tracer supports,
a 2.4 GHz channel plan for 2 APs per floor on two floors, and whether to use one
wireless VLAN for the whole campus or one per building.
```

**Recommendation:**
- **SSID:** one SSID, `CAMPUS-WIFI`, on all 14 APs.
- **Security:** WPA2-PSK with AES and the same passphrase everywhere. Use WPA3-Personal (SAE) only if both the Packet Tracer AP and the client card offer it. WPA2-Enterprise isn't practical here, because autonomous AccessPoint-PT has no RADIUS client address and would need a WLC.
- **Channels:** only 1, 6 and 11 on 2.4 GHz. Alternate them so neighbouring APs, and the APs directly above or below, never share a channel.
- **VLANs:** one wireless VLAN per area (90 A, 91 B, 92 C, 93 outdoor), not one campus-wide VLAN. A single VLAN would stretch Layer 2 across the routed core and turn the whole campus into one broadcast and failure domain. Clients get a new address when they move between buildings, and the shared SSID keeps that automatic.
- **Production upgrade:** a WLC with lightweight APs and 802.1X.

**What I checked:** a single campus-wide VLAN would stretch Layer 2 across the routed backbone. One SSID with a VLAN per building keeps failure domains small. Only channels 1/6/11 are non-overlapping. WPA2-Enterprise needs a RADIUS client IP, which AccessPoint-PT doesn't have, so it isn't practical without a WLC. The choice is WPA3-Personal if offered, otherwise WPA2-PSK/AES. See `docs/wireless-design.md`.

**Decision:** Accepted

**Technical reason:** One SSID with one wireless VLAN per area keeps each building its own broadcast and failure domain, instead of stretching Layer 2 across the routed core. Channels 1/6/11 are the only non-overlapping 2.4 GHz channels. WPA2-PSK/AES is the strongest option that works on autonomous AccessPoint-PT without a WLC and RADIUS. Test 14 showed each laptop getting its own area's VLAN (90-93).

---

## Changes made after testing in Packet Tracer

These changes came from running the tests in `verification.md`, not from Copilot. They are recorded here because they changed the design.

| Change | Found by | Why | Security impact |
|---|---|---|---|
| `OUTSIDE_IN` permits `icmp any any` | Ping tests 6 and 9 | Packet Tracer's ASA dropped ping replies on the outside interface even with `inspect icmp`, and it rejects the `echo-reply` keyword | Low: campus hosts use private addresses behind PAT, so the Internet can't target them |
| New `DMZ_IN` ACL on the dmz interface | Test 17 | Packet Tracer's ASA didn't let WEB-DMZ1's replies back to inside | Permits only web replies and echo-replies from the DMZ; every other DMZ → campus connection is denied |
| Physical view split into Building A, B and C, outdoor devices on the city map | Tests 4 and 14 | With every device in one building, laptops joined any AP and got another building's wireless subnet; VLAN 93 was never reached | None; each laptop now gets its own area's VLAN (90/91/92/93) |
| Lab passwords set to `password-1` (enable), `password-2` (netadmin), `password-3` (Wi-Fi) | Final clean-up | Simple, documented lab values replacing the `CHANGE_ME` placeholders | Lab only; never reuse in production |

---

## Summary of AI evaluation

| # | Topic | Decision | Key correction / validation |
|---|---|---|---|
| 1 | Endpoint counts | Accepted | Totals match my hand count (158 wired endpoints) |
| 2 | VLSM sizing | Accepted | Growth formula checked per VLAN; no /24 for departments; Admin /28 flagged as full |
| 3 | Overlap check | Accepted | Broadcasts recalculated; no overlaps; gateways written in full |
| 4 | Distribution switch config | Accepted | `ip routing`, 3650 interface names, helper only on client VLANs; DHCP tests pass |
| 5 | OSPF design | Accepted | Wildcard masks, passive-interface default, originate without `always` |
| 6 | Firewall / DMZ / NAT | Modified | Packet Tracer ASA needed `permit icmp` on OUTSIDE_IN and a reply-only DMZ_IN ACL |
| 7 | Sandbox ACL | Accepted | Inbound on VLAN 40; DHCP/DNS before the deny; Internet still allowed |
| 8 | Wireless | Accepted | One SSID, VLAN per area, channels 1/6/11, WPA2-PSK/AES |

**Lessons learned:** The AI recommendations saved the most time on repetitive work: subnet tables, broadcast addresses and first-draft switch configs. They could not be trusted without checking, so I recalculated every subnet by hand and pasted every config into Packet Tracer before accepting it. The biggest lesson was that a design that is correct on paper can still fail in the simulator. The ASA ping replies and the DMZ return traffic only showed up when I ran the tests, and fixing them meant changing the firewall policy while keeping it as tight as possible.
