# ⚙️ Phase 1: Collaborative Environment & Foundation Setup

This phase establishes a centralized, isolated, and collaborative virtual infrastructure hosting **PNETLab**, enabling all **10 team members** to build and test the enterprise SOC environment remotely without resource or version conflicts.

* 📘 **[Download Full Phase 1 Technical Report (PDF)](./Phase_1_Foundation_Setup_EN.pdf)**

---

## 🏗️ Logical Connectivity & Isolation Architecture

To ensure strict isolation between team management traffic and live attack simulations, two separate network paths were engineered on the central host server:

![Phase 1 Logical Architecture](./phase1_architecture.png)

---

## 🖥️ Central Host VM Specifications (PNETLab Server)

| Component | Specification |
| :--- | :--- |
| **Simulation Platform** | PNETLab `4.2.10` |
| **Guest Operating System** | Ubuntu `18.04.5 LTS` |
| **Hypervisor** | VMware Workstation (`10.x` Hardware Compatibility) |
| **Memory (RAM)** | `16 GB+` |
| **Processors (vCPU)** | `8 Cores` |
| **Storage (SCSI)** | `100 GB` |
| **Internal Interfaces** | `pnet0` (`26.10.10.101`) • `pnet_nat` (`10.0.137.1`) • `docker0` (`10.177.0.1`) |

---

## 🌐 Dual-NIC Network & VPN Overlay Configuration

### 1. Virtual Network Adapters Summary

| Adapter | VMnet / Mode | Bound Interface | Subnet / IP | Operational Role |
| :--- | :--- | :--- | :--- | :--- |
| **Adapter 1** | `VMnet0` (Bridged) | Famatech Radmin VPN Adapter | `26.0.0.0/8` (Server: `26.10.10.101`) | **`Cloud0` (Management):** Team Web GUI & Native Console access. |
| **Adapter 2** | `VMnet8` (NAT + DHCP) | Host NAT Service | `192.168.57.0/24` | **`Cloud1` (WAN / Internet):** Package updates & external **FortiGate WAN / Kali Linux** zone. |

### 2. Radmin VPN & Port Forwarding (`netsh`)
To publish the PNETLab web interface across the encrypted P2P Overlay Network (`Graduation_Lab`) without exposing services to the public Internet, an HTTP port-proxy rule relays traffic from the host VPN endpoint to the PNETLab VM:

```powershell
netsh interface portproxy add v4tov4 listenport=80 listenaddress=26.249.209.213 connectport=80 connectaddress=26.10.10.101
```

---

## 🛠️ Engineering Solutions & Troubleshooting

* **Mitigating the DHCP Drop Bug:** Connecting `Cloud1` directly to virtual firewalls/routers often drops DHCP offers. An intermediate **Unmanaged Switch** was deployed between `Cloud1`, the **FortiGate WAN port**, and the external **Kali Linux** attacker node so all external interfaces reliably lease addresses within `192.168.57.0/24`.
* **Eliminating HTML5 Pod Isolation:** Replaced the built-in browser console with the **PNETLab Windows Client Pack + PuTTY (Native Telnet Console)**, preventing `Connection Refused` drops and synchronizing live configurations across all simultaneous team sessions.

### Live Collaborative Session Verification
![PNETLab Active Lab Session](./pnetlab_session.png)
