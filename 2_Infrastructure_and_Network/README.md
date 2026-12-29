# 🌐 Phase 2: Zero-Trust Network Infrastructure & Security Hardening

This directory contains the engineering documentation and configuration details for the enterprise network built in **PNETLab** under a strict **Zero-Trust** and **Defense-in-Depth** architecture. Internal Layer 3 routing is disabled on all switches so every inter-departmental packet is inspected by the **FortiGate Firewall**.

* 📘 **[View Full Network Infrastructure & Security Report (57 Pages — PDF)](./Network_Security_Report_EN.pdf)**

---

## 🗺️ Enterprise Network Topology

![Enterprise Network Topology](./network_topology.png)

---

## 📊 VLAN Segmentation & Logical Addressing (`10.<VLAN>.0.0/24`)

| VLAN ID | Zone Name | Gateway / Subnet | DHCP Pool | Security Purpose |
| :---: | :--- | :--- | :--- | :--- |
| **7** | `IT_SecOps` | `10.7.0.1/24` | `10.7.0.2 – .254` | Dedicated switch management SVIs & FortiGate HTTPS/SSH access. |
| **10** | `Administration` | `10.10.0.1/24` | `10.10.0.2 – .254` | Administrative department (1st Floor only; pruned from 2nd Floor). |
| **20** | `Faculty_Staff` | `10.20.0.1/24` | `10.20.0.2 – .254` | Academic staff workstations. |
| **30** | `Students_Labs` | `10.30.0.1/24` | `10.30.0.2 – .254` | Student laboratory endpoints across both floors. |
| **40** | `Servers` | `10.40.0.1/24` | `10.40.0.2 – .254` | Core zone hosting **Windows Server AD (`AegisEud.local`)** & **Wazuh SIEM**. |
| **50** | `Guest_WiFi` | `10.50.0.1/24` | `10.50.0.2 – .254` | Isolated guest network zone. |
| **60** | `Honeypot` | `10.60.0.1/24` | `10.60.0.2 – .254` | Isolated decoy server zone for early threat & reconnaissance detection. |
| **444** | `Native_Drop` | — | — | Black-hole Native VLAN for untagged trunk traffic & unused ports. |

---

## 🔗 Core Devices & High-Availability Links

| Device | Platform | Management IP | Role & Link Aggregation |
| :--- | :--- | :--- | :--- |
| **FortiGate** | QEMU Appliance (`e1000`) | `10.7.0.1` | Central L3 Gateway, Firewall, DHCP Server, and **`Core_LAG` (2 Gbps Static)** uplink. |
| **Core_SW** | Cisco IOL | `10.7.0.2` | **Rapid-PVST+ Root Bridge**, L2 backbone (`no ip routing`), central trunk aggregator. |
| **Server_SW** | Cisco IOL | `10.7.0.3` | **`Port-channel 1` (2 Gbps LACP)** to `Core_SW`; secures `VLAN 40` & `VLAN 60` server ports. |
| **Access_SW_1** | Cisco IOL | `10.7.0.4` | `802.1Q` Trunk (`Et0/3`); 1st-floor hardened user ports. |
| **Access_SW_2** | Cisco IOL | `10.7.0.5` | `802.1Q` Trunk (`Et0/0`); 2nd-floor hardened user ports (`VLAN 10` pruned). |

---

## 🛡️ Implemented Security Controls
* **Layer 2 Hardening:** Native VLAN `444`, `switchport nonegotiate`, VTP `Transparent` mode, strict trunk VLAN pruning, **Port Security** (`max 1`, `sticky`, `shutdown`), **BPDU Guard**, and **DHCP Snooping** (trusting only the FortiGate uplink).
* **Physical Port Lockdown:** All unused ports administratively `shutdown` and isolated inside `VLAN 444`.
* **Management Plane Security:** **SSHv2** (`2048-bit` RSA), Telnet & HTTP/HTTPS disabled, Privilege 15 encrypted **Break-Glass** accounts, `5-min` idle timeout, and legal login banner.
