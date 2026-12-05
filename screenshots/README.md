# Screenshots / Evidence

Packet Tracer evidence for the tests in [`../verification.md`](../verification.md). File names start with the test number.

| File | Shows |
|---|---|
| `00-logical-overview.jpg` | Whole logical topology with labelled areas and VLAN legend |
| `00-physical-city-overview.jpg` | Physical view: Buildings A, B, C and the outdoor area |
| `01-*` … `03-*` | Gateway, inter-building and server access (ping and browser) |
| `04-*` … `06-*` | Wireless: gateway, campus server, Internet (ping and browser) |
| `07-*`, `08-*` | Admin server access; IT infrastructure access and SSH |
| `09-*` | Internet access and NAT/PAT translations |
| `10-*` | DMZ web server by IP and by name |
| `11a-*`, `11b-*` | Blocked: Internet → inside host; Internet → DMZ (firewall ACL) |
| `12-*`, `12b-*` | IT Sandbox blocked from campus; sandbox still reaches the Internet |
| `13-*` | OSPF neighbours, routes and traceroute |
| `14-dhcp-*`, `14-wifi-*` | DHCP per VLAN, including one laptop per wireless VLAN 90–93 |
| `15-*` | DNS from inside and from the Internet |
| `16-*` | Management network blocked from user VLANs |
| `17-*` | Inside user → DMZ web server |
| `18-hsrp-*` | HSRP failover: before, shut, CORE-SW2 active, ping, restored |
| `19-reopen-*` | Final file reopened: pings and web page still work |
