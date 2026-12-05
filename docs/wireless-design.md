# Campus Wireless Design

## Goals
- **One SSID everywhere:** `CAMPUS-WIFI`
- **One security policy everywhere:** WPA3-Personal (SAE) if the Packet Tracer AP *and* client card both offer it, otherwise WPA2-PSK with AES. The passphrase (`password-3`, lab only) is identical on every AP.
- Coverage on **both floors of all three buildings** and the **outdoor common area**.

## AP count and placement (14 APs)

Each floor is treated as two wings (west/east). Indoor APs are ceiling-mounted at the centre of each wing's corridor. Each AP covers roughly 6–8 rooms at 2.4 GHz through typical interior walls. Two APs per floor also give overlap at the middle of the corridor, so clients can roam.

| AP | Building / floor | Mounted at | Covers | Channel | Switch port | VLAN |
|---|---|---|---|---|---|---|
| AP-A-F1-01 | A / 1 | west corridor | Computer Lab A, server room corridor, CS lecture rooms | 1 | BLDGA-F1-SW1 Fa0/21 | 90 |
| AP-A-F1-02 | A / 1 | east corridor | Admin and IT offices, lobby | 6 | BLDGA-F1-SW1 Fa0/22 | 90 |
| AP-A-F2-01 | A / 2 | west corridor | Computer Lab B, Business lecture rooms | 11 | BLDGA-F2-SW1 Fa0/16 | 90 |
| AP-A-F2-02 | A / 2 | east corridor | CS and Business faculty offices | 1 | BLDGA-F2-SW1 Fa0/17 | 90 |
| AP-B-F1-01 | B / 1 | west corridor | Computer Lab C | 1 | BLDGB-F1-SW1 Fa0/21 | 91 |
| AP-B-F1-02 | B / 1 | east corridor | Engineering lecture rooms and offices | 6 | BLDGB-F1-SW1 Fa0/22 | 91 |
| AP-B-F2-01 | B / 2 | west corridor | Math & Science lecture rooms | 11 | BLDGB-F2-SW1 Fa0/19 | 91 |
| AP-B-F2-02 | B / 2 | east corridor | Math & Science offices | 1 | BLDGB-F2-SW1 Fa0/20 | 91 |
| AP-C-F1-01 | C / 1 | west corridor | Humanities lecture rooms | 6 | BLDGC-F1-SW1 Fa0/17 | 92 |
| AP-C-F1-02 | C / 1 | east corridor | Humanities offices | 11 | BLDGC-F1-SW1 Fa0/18 | 92 |
| AP-C-F2-01 | C / 2 | west corridor | Arts & Comm lecture rooms | 1 | BLDGC-F2-SW1 Fa0/15 | 92 |
| AP-C-F2-02 | C / 2 | east corridor | Arts & Comm offices | 6 | BLDGC-F2-SW1 Fa0/16 | 92 |
| AP-OUTDOOR-01 | Outdoor | Building A exterior wall facing the quad (weather-rated) | north half of the common area | 11 | OUTDOOR-SW1 Fa0/1 | 93 |
| AP-OUTDOOR-02 | Outdoor | light pole between Buildings B and C (weather-rated) | south half of the common area, building entrances | 6 | OUTDOOR-SW1 Fa0/2 | 93 |

**Channel plan:** only the non-overlapping 2.4 GHz channels 1/6/11 are used. Neighbouring APs on the same floor never share a channel, and the AP directly above or below uses a different channel too, to reduce co-channel interference.

## Addressing

| Coverage area | VLAN | Subnet | Gateway |
|---|---|---|---|
| Building A | 90 | 10.50.0.0/24 | 10.50.0.1 (BLDGA-DIST-SW1) |
| Building B | 91 | 10.50.1.0/24 | 10.50.1.1 (BLDGB-DIST-SW1) |
| Building C | 92 | 10.50.2.0/24 | 10.50.2.1 (BLDGC-DIST-SW1) |
| Outdoor | 93 | 10.50.3.0/25 | 10.50.3.1 (BLDGA-DIST-SW1) |

## Roaming behaviour (design decision)

- **Within a building:** all APs bridge into the same VLAN. A client moving between wings or floors keeps its IP address and just re-associates to the stronger AP with the same SSID and key.
- **Between buildings / outdoors:** the SSID and key are the same, so the client reconnects automatically without the user choosing a network. It does receive a new DHCP lease from the new area's subnet.
- **Why not one campus-wide wireless VLAN?** That would mean stretching a Layer 2 VLAN across the routed fiber backbone. One broadcast domain would then span the whole campus, and a loop or broadcast storm in any building would hit every building. Keeping Layer 2 inside each building is the safer hierarchical design.
- **Production upgrade path:** a wireless LAN controller (e.g. Cisco 9800 or 3504) with lightweight APs would tunnel all client traffic to one central anchor. That gives seamless Layer 3 roaming and lets WPA2/WPA3-Enterprise (802.1X with RADIUS) replace the shared passphrase.

## Where Packet Tracer falls short
Packet Tracer doesn't model walls, signal attenuation or real RF coverage. The coverage design is shown with AP placement inside each labeled floor area, the table above, and range labels on the topology.
