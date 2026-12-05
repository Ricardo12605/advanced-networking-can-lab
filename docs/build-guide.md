# Packet Tracer Build Guide (Packet Tracer 9.0)

Build from the core outward and **test at every stage**. Every CLI config is in [`../configs`](../configs). Open a device → **CLI** tab → press Enter → paste the whole file. The lab passwords are already filled in: enable `password-1`, `netadmin` / `password-2`, Wi-Fi `password-3`.

> Save a copy of the file after each stage (`CAN_stage1.pkt`, `CAN_stage2.pkt`, …). If a change breaks something, you can go back.

---

## Stage 0 – Canvas layout (logical view)

1. Use **Place Note** and the **Rectangle** drawing tool to draw these labeled areas:
   - `INTERNET / ISP` (top)
   - `BUILDING A – Central Administration & Technology`, split into `Floor 1 – Switch Closet` / `Floor 2 – Switch Closet` and a `CAMPUS SERVER ROOM` box
   - `DMZ` (next to the firewall, separate colour)
   - `BUILDING B – Science & Engineering` (Floor 1 / Floor 2)
   - `BUILDING C – Humanities & Communication` (Floor 1 / Floor 2)
   - `OUTDOOR COMMON AREA` (in the middle of the three buildings)
2. Pick a colour per area and keep it the same in screenshots and the README.

## Stage 1 – Edge and Internet

1. Place **ISP-RTR1** (2911), **INET-SW1** (2960), **INET-HOST1** (PC) and **INET-SRV1** (Server).
2. Place **EDGE-RTR1** (2911), **CAMPUS-FW1** (Security → ASA 5506-X), **DMZ-SW1** (2960), **WEB-DMZ1** and **PROXY-DMZ1** (Servers).
3. Cable according to `docs/device-inventory.md` §2.
4. Paste `configs/edge/ISP-RTR1.txt`, `EDGE-RTR1.txt`, `DMZ-SW1.txt`.
5. On CAMPUS-FW1, run `show running-config` first. Remove any factory `dhcpd` or `nat` lines, then paste `configs/edge/CAMPUS-FW1.txt`.
6. Set static IPs on INET-HOST1, INET-SRV1, WEB-DMZ1 and PROXY-DMZ1 (see the inventory, §3). On INET-SRV1 turn on HTTP and DNS and add its two DNS records.
7. **Test:** from EDGE-RTR1, `ping 203.0.113.1` and `ping 10.50.5.81`. From WEB-DMZ1, `ping 10.50.4.241`.

## Stage 2 – Core and server room

1. Place **CORE-SW1** and **CORE-SW2** (3650-24PS). For each: Physical tab → power off → drag **AC-POWER-SUPPLY** into the power slot → drag **GLC-LH-SMD** into the four SFP slots → power on.
2. Place **SRV-SW1** (2960) and the server-room devices: DNS-SRV1, DHCP-SRV1, APP-SRV1, APP-SRV2, FILE-SRV1, BACKUP-SRV1, PRINT-SRV1, NAS-01, UPS-01, KVM-01, IDS-IPS1.
3. Cable: CORE-SW1↔CORE-SW2 **fiber**, cores→SRV-SW1 copper, CORE-SW1 Gi1/0/1→FW G1/2, CORE-SW1 Gi1/0/3→IDS-IPS1.
4. Paste `configs/core/CORE-SW1.txt`, `CORE-SW2.txt`, `SRV-SW1.txt`.
5. Set static IPs on every server-room device. Configure DNS records on DNS-SRV1 and all DHCP pools on DHCP-SRV1 (inventory §3).
6. **Test:**
   - CORE-SW1 `show standby brief` → VLAN 99 and 100 Active.
   - CORE-SW1 `ping 10.50.5.78` (firewall).
   - DNS-SRV1 `ping 10.50.4.161` (HSRP VIP).
   - DNS-SRV1 `ping 192.0.2.10`. This proves campus → firewall → NAT → Internet works.

## Stage 3 – Building distribution (OSPF)

1. Place **BLDGA-DIST-SW1**, **BLDGB-DIST-SW1** and **BLDGC-DIST-SW1** (3650-24PS). Add the power supply and two GLC-LH-SMD modules to each.
2. Connect the fiber links to both cores.
3. Paste `configs/distribution/BLDG*-DIST-SW1.txt`.
4. **Test:**
   - CORE-SW1 `show ip ospf neighbor` → 4 neighbors in FULL state (3 distribution switches + CORE-SW2).
   - BLDGB-DIST-SW1 `show ip route` → `O*E2 0.0.0.0/0`, plus OSPF routes to the other buildings' VLANs.

## Stage 4 – Access switches and ONE test PC per VLAN

1. Place the ten access switches and OUTDOOR-SW1. Connect each Gi0/1 to its distribution switch.
2. Paste every file in `configs/access/`.
3. Add **one** PC per VLAN first, set it to DHCP, and check:
   - it gets an address from the right pool;
   - it can ping its gateway;
   - it can ping `10.50.4.168` (FILE-SRV1);
   - it can ping `192.0.2.10` (Internet).
4. Only then add the remaining endpoints.

## Stage 5 – Populate all endpoints

Follow the port maps in `docs/device-inventory.md` §4. Shortcuts:
- Configure one PC for DHCP, then **copy and paste** it (Ctrl+C / Ctrl+V). Rename the copy and connect it. Copies keep the DHCP setting.
- Printers: Config tab → Global Settings (gateway, DNS) and FastEthernet0 (static IP/mask).
- Name every device as listed (`LABA-PC07`, `B-MS-OFF03-PRN`, …).

## Stage 6 – Wireless

For every AP (**AccessPoint-PT-N**, 14 total):
1. Config → **Port 1**: SSID `CAMPUS-WIFI`.
2. Authentication: **WPA3-Personal / WPA3-SAE if it appears in the list on both the AP and the client card**; otherwise **WPA2-PSK** with **AES** encryption. Use the same passphrase on every AP.
3. Channel: follow the plan in `docs/wireless-design.md`.
4. Cable Port 0 to the switch port listed in the inventory.

For laptops: power off → remove the default NIC → add **WPC300N** → power on → Config → Wireless0 → SSID `CAMPUS-WIFI`, same security and passphrase → Desktop → IP Configuration → DHCP.
For PHONE-OUT-01: Config → Wireless0 → same settings → DHCP.

> **Tip:** Packet Tracer associates a wireless client with an AP in range in the **Physical** view. To make each laptop join the AP in the "right" building, open Physical view and move each building's APs and its laptop into their own container (Physical → New Building / Closet). If every device stays in one closet, clients may join any AP. They'll still work, but they may get an address from a different building's wireless subnet. The final file already does this: Physical → Home City shows Building A, Building B and Building C, with the outdoor switch, APs and LAPTOP-OUT-01 on the map between them. Double-click a building to see its devices; **Back** returns to the city.

## Stage 7 – Services and security checks

- Browser on an internal PC → `http://www.campus.lab` (DMZ web via internal DNS).
- Browser on INET-HOST1 → `http://198.51.100.2` and `http://www.campus.lab` (public DNS).
- EDGE-RTR1 `show ip nat translations` → PAT entries plus the static 198.51.100.2 entry.
- Run every test in `verification.md` and take screenshots into `screenshots/`.

## Stage 8 – Cleanup before submission

- Delete leftover test devices. Every device has a meaningful name.
- Every area has a note/label (buildings, floors, closets, server room, DMZ, Internet, outdoor area, VLAN legend).
- Save as `CAN_Project_Final.pkt`, plus a backup copy `CAN_Project_Final_Backup.pkt`.
- Close Packet Tracer, reopen the final file and re-run three or four pings to make sure it loads and works.

---

## Troubleshooting quick reference

| Symptom | Check |
|---|---|
| PC gets 169.254.x.x | Port in the wrong VLAN (`show vlan brief`)? Trunk allows the VLAN (`show interfaces trunk`)? SVI up with `ip helper-address 10.50.4.165`? DHCP pool's gateway matches the SVI IP? DHCP service ON? |
| Can ping gateway, not other buildings | `show ip ospf neighbor` on the distribution switch. Is the fiber link up? `show ip route` |
| Can reach campus, not Internet | Is `O*E2` default present? CORE-SW1 `ping 10.50.5.78`. ASA `show route`. EDGE `show ip nat translations` |
| Ping to Internet times out at the ASA | Is the `inspect icmp` policy present (`show run policy-map`)? |
| Internet host can't open web page | Is HTTP ON on WEB-DMZ1? EDGE static NAT line present? ASA `show access-list` hit counts? ISP route to 198.51.100.0/29? |
| 3650 shows no lights | AC-POWER-SUPPLY module missing |
| Fiber link stays red | GLC-LH-SMD module missing, or a copper cable was used instead of fiber |
