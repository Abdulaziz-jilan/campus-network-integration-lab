<p align="center">
  <img src="assets/banner.svg" alt="Campus Network Integration Lab" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco Packet Tracer 9.0">
  <img src="https://img.shields.io/badge/Switching-VLAN%20%7C%20LACP%20%7C%20RPVST%2B-00758F?style=for-the-badge" alt="Switching">
  <img src="https://img.shields.io/badge/Routing-OSPF%20%7C%20IPv6-F29111?style=for-the-badge" alt="Routing">
  <img src="https://img.shields.io/badge/Status-Completed-2ea44f?style=for-the-badge" alt="Completed">
</p>

<p align="center">
  A small enterprise campus network: a routed backbone, redundant distribution switches, separate VLANs
  for users, servers, management and wireless, and DHCP for the wireless clients.<br>
  <b>Computer Networks 2 lab project, Computer Engineering, Al-Baha University, Fall 2026.</b>
</p>

<p align="center">
  <a href="#-quick-start">Quick start</a> ·
  <a href="#-topology">Topology</a> ·
  <a href="#%EF%B8%8F-what-was-configured">Configuration</a> ·
  <a href="#-how-to-verify-it">Verification</a> ·
  <a href="#-repository-structure">Structure</a>
</p>

---

## 📊 At a glance

| Routers | Distribution switches | Access switches | Wireless controller | Access points | VLANs |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **3** | **2** | **1** | **1** | **2** | **4** |

---

## 🚀 Quick start

**Requirements:** Cisco Packet Tracer **9.0** or newer (the file was saved in 9.0).

1. Download [`packet-tracer/Campus_Network_Integration_Lab.pkt`](packet-tracer/Campus_Network_Integration_Lab.pkt).
2. In Packet Tracer: File → Open → choose the file.
3. Wait for the link lights to turn green, then open any device → CLI.

> [!NOTE]
> Lab password for the console and enable mode: `Cisco@123`. It is a practice password used only inside this simulation.

To read the configuration without Packet Tracer, see the [`configs/`](configs) folder (passwords removed).

---

## 🧩 Topology

<p align="center">
  <img src="topology/campus_topology.svg" alt="Campus network topology" width="100%">
</p>

<details>
<summary><b>Router addressing</b></summary>

<br>

| Device | Interface | IPv4 | IPv6 |
|---|---|---|---|
| R1 | G0/0 | 10.10.10.1/24 | 2001:DB8:10:10::1/64 |
| R1 | Lo0 | 1.1.1.1/32 | |
| R2 | G0/0 | 10.10.10.2/24 | 2001:DB8:10:10::2/64 |
| R2 | G0/1 | 10.20.20.2/24 | 2001:DB8:20:20::2/64 |
| R2 | Lo0 | 2.2.2.2/32 | |
| R3 | G0/1 | 10.20.20.3/24 | 2001:DB8:20:20::3/64 |
| R3 | Lo0 | 3.3.3.3/32 | |

</details>

<details>
<summary><b>VLANs</b></summary>

<br>

| VLAN | Name | Subnet | Gateway (on R1) |
|---:|---|---|---|
| 10 | USERS | 192.168.10.0/24 | 192.168.10.1 |
| 20 | SERVERS | 192.168.20.0/24 | 192.168.20.1 |
| 30 | MGMT | 192.168.30.0/24 | 192.168.30.1 |
| 50 | VOICE | 192.168.50.0/24 | 192.168.50.1 |

</details>

---

## 🛡️ What was configured

| Area | What was done | Where |
|---|---|---|
| VLANs and trunks | 4 VLANs, access ports, 802.1Q trunks | DIST1, DIST2, ACC1 |
| EtherChannel | LACP bundle of Fa0/1 and Fa0/2 (Po1) | DIST1, DIST2 |
| Spanning tree | Rapid PVST+, DIST1 root and DIST2 backup for VLAN 10, PortFast on PC ports | DIST1, DIST2, ACC1 |
| Inter-VLAN routing | Router-on-a-stick with 4 sub-interfaces | R1 |
| OSPFv2 | Single area 0, loopbacks as router IDs | R1, R2, R3 |
| IPv6 | Addressing and static routes across the backbone | R1, R2, R3 |
| Floating static route | Backup route to VLAN 50 with administrative distance 200 | R1 |
| Wireless | DHCP pool for VLAN 50 with option 43, WLAN `CAMPUS_WIFI` with WPA2-PSK defined on the WLC | R1, WLC |
| Discovery and access | LLDP, login banner, encrypted passwords | Routers and switches |

<details>
<summary><b>How the redundant Layer 2 links work</b></summary>

<br>

ACC1 has an uplink to each distribution switch, and the two distribution switches are joined by an LACP EtherChannel.
Rapid PVST+ keeps one uplink blocked so there is no loop, and opens it if the active path fails.

```text
! DIST1
spanning-tree mode rapid-pvst
spanning-tree vlan 10 priority 24576
interface range FastEthernet0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 1 mode active
```

</details>

---

## 🔎 How to verify it

| Check | Command | What to look for |
|---|---|---|
| EtherChannel | `show etherchannel summary` | Po1 is up, both ports bundled |
| Spanning tree | `show spanning-tree vlan 10` | DIST1 is the root |
| Trunks | `show interfaces trunk` | All trunks are trunking |
| OSPF | `show ip ospf neighbor` (R2) | R1 and R3 are FULL |
| IPv6 | `ping 2001:DB8:20:20::3` (R1) | Replies from R3 |
| DHCP | `show ip dhcp binding` (R1) | Smartphone and tablet have 192.168.50.x addresses |

---

## 🛠️ How it was built

```text
Addressing plan ──► VLANs & trunks ──► EtherChannel ──► Rapid PVST+ ──► Inter-VLAN routing
                                                                              │
         Verification ◄── Wireless & DHCP ◄── IPv6 & static routes ◄── OSPF ◄─┘
```

**Skills practised:** VLAN design · 802.1Q trunking · LACP · Rapid PVST+ · router-on-a-stick · OSPFv2 · IPv6 · floating static routes · DHCP · troubleshooting

---

## 📁 Repository structure

```text
campus-network-integration-lab/
├── README.md
├── packet-tracer/
│   └── Campus_Network_Integration_Lab.pkt   ← open in Cisco Packet Tracer
├── topology/
│   └── campus_topology.svg
├── configs/                                 ← running configuration of each device
│   ├── R1.txt
│   ├── R2.txt
│   ├── R3.txt
│   ├── DIST1.txt
│   ├── DIST2.txt
│   └── ACC1.txt
└── assets/
    └── banner.svg
```

---

## 🔭 Future improvements

- Replace the two standalone access points with lightweight ones that join the WLC, so clients use `CAMPUS_WIFI`
- Add gateway redundancy between R1 and R3 (for example HSRP)

---

<p align="center">
  <sub>Lab project · Computer Networks 2 · Al-Baha University · Fall 2026</sub>
</p>
