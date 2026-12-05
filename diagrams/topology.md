# Logical Topology

GitHub renders this diagram automatically. Also add a screenshot of the finished Packet Tracer topology as `screenshots/00-full-topology.png`.

```mermaid
flowchart TB
    subgraph INTERNET["INTERNET / ISP (simulated)"]
        INETHOST["INET-HOST1<br/>192.0.2.10"]
        INETSRV["INET-SRV1 (web + DNS)<br/>192.0.2.20"]
        INETSW["INET-SW1"]
        ISP["ISP-RTR1<br/>203.0.113.1"]
        INETHOST --- INETSW
        INETSRV --- INETSW
        INETSW --- ISP
    end

    subgraph SRVROOM["BUILDING A – CAMPUS SERVER ROOM"]
        EDGE["EDGE-RTR1<br/>PAT 203.0.113.2<br/>static NAT 198.51.100.2"]
        FW["CAMPUS-FW1 (ASA 5506-X)<br/>outside / inside / dmz"]
        CORE1["CORE-SW1 (L3)<br/>HSRP active"]
        CORE2["CORE-SW2 (L3)<br/>HSRP standby"]
        IDS["IDS-IPS1<br/>(SPAN of FW link)"]
        SRVSW["SRV-SW1"]
        SERVERS["VLAN 100 SERVERS 10.50.4.160/27<br/>DNS · DHCP · APP1 · APP2 · FILE · BACKUP · PRINT · NAS"]
        INFRA["VLAN 99 MGMT-CORE<br/>UPS-01 · KVM-01"]
        CORE1 -. SPAN .- IDS
        SRVSW --- SERVERS
        SRVSW --- INFRA
    end

    subgraph DMZ["DMZ – VLAN 200 – 10.50.4.240/28"]
        DMZSW["DMZ-SW1"]
        WEB["WEB-DMZ1<br/>10.50.4.242"]
        PROXY["PROXY-DMZ1<br/>10.50.4.243"]
        DMZSW --- WEB
        DMZSW --- PROXY
    end

    subgraph BLDGA["BUILDING A – Admin & Technology"]
        DISTA["BLDGA-DIST-SW1 (L3)<br/>VLANs 10,20,30,40,45,90,93"]
        AF1["Floor 1 closet<br/>BLDGA-F1-SW1 · BLDGA-F1-SW2<br/>Lab A · CS · Admin · IT · Sandbox"]
        AF2["Floor 2 closet<br/>BLDGA-F2-SW1 · BLDGA-F2-SW2<br/>Lab B · Business · CS offices"]
        DISTA --- AF1
        DISTA --- AF2
    end

    subgraph OUTDOOR["OUTDOOR COMMON AREA"]
        OUTSW["OUTDOOR-SW1"]
        OUTAP["AP-OUTDOOR-01 / 02<br/>VLAN 93"]
        OUTSW --- OUTAP
    end

    subgraph BLDGB["BUILDING B – Science & Engineering"]
        DISTB["BLDGB-DIST-SW1 (L3)<br/>VLANs 50,60,91"]
        BF1["Floor 1 closet<br/>BLDGB-F1-SW1 · BLDGB-F1-SW2<br/>Lab C · Engineering"]
        BF2["Floor 2 closet<br/>BLDGB-F2-SW1<br/>Math & Science"]
        DISTB --- BF1
        DISTB --- BF2
    end

    subgraph BLDGC["BUILDING C – Humanities & Communication"]
        DISTC["BLDGC-DIST-SW1 (L3)<br/>VLANs 70,80,92"]
        CF1["Floor 1 closet<br/>BLDGC-F1-SW1<br/>Humanities"]
        CF2["Floor 2 closet<br/>BLDGC-F2-SW1<br/>Arts & Communication"]
        DISTC --- CF1
        DISTC --- CF2
    end

    ISP ---|"203.0.113.0/30"| EDGE
    EDGE ---|"10.50.5.80/30"| FW
    FW ---|"inside 10.50.5.76/30"| CORE1
    FW ---|"dmz"| DMZSW
    CORE1 ===|"fiber 10.50.5.72/30"| CORE2
    CORE1 ---|trunk| SRVSW
    CORE2 ---|trunk| SRVSW
    CORE1 ===|fiber| DISTA
    CORE1 ===|fiber| DISTB
    CORE1 ===|fiber| DISTC
    CORE2 ===|fiber| DISTA
    CORE2 ===|fiber| DISTB
    CORE2 ===|fiber| DISTC
    DISTA --- OUTSW
```

**Legend:** `===` routed fiber backbone link (OSPF area 0) · `---` copper link or 802.1Q trunk · `-.-` SPAN copy to the IDS.
