# 🌐 Enterprise Network Design & Simulation — Ubuntu Retail and Distribution (Pty) Ltd

A structured, scalable multi-branch enterprise network infrastructure designed for **Ubuntu Retail and Distribution (Pty) Ltd** (supporting ~620 employees across Head Office, distribution centres, and retail operations). Built as part of my **Network Design Portfolio of Evidence (NETD6222)** using **Microsoft Visio** and simulated in **Cisco Packet Tracer**.

---

## 🗺️ Network Architecture & Implementation

### 1. Logical Enterprise Topology
![Logical Architecture Diagram](architecture-diagram.png)

### 2. Cisco Packet Tracer Implementation
![Cisco Packet Tracer Topology](packet-tracer-topology.png)

---

## 🏢 Sites & Infrastructure Overview
* **Johannesburg Head Office (Central Core & Services):**
  * **Edge & Core:** Connected to the Internet via `ISP-R1` and `JHB-R1`, routing into a Layer 3 multilayer core switch (`JHB-CORE-SW1`) performing high-speed inter-VLAN routing.
  * **Departmental Access:** `JHB-SW1` (Finance & HR), `JHB-SW2` (Sales & ICT), and `JHB-SW3` (Centralized Servers & Wi-Fi).
  * **Centralized Services & Wireless:** Dedicated DHCP, DNS, File, and Web servers alongside segmented Corporate (`JHB-AP-CORP`) and Guest (`JHB-AP-GUEST`) wireless networks.
* **Durban Distribution Centre (`DBN-R1` / `DBN-SW1`):** Warehouse & Logistics operations + local wireless access.
* **Cape Town Distribution Centre (`CPT-R1` / `CPT-SW1`):** Warehouse & Logistics operations + local wireless access.
* **Pretoria Retail Support Office (`PTA-R1` / `PTA-SW1`):** Sales & Marketing operations + local wireless access.
* **Representative Retail Branch (`RET-R1` / `RET-SW1`):** Scalable blueprint model designed for replication across all six retail branches.

---

## 📋 IP Addressing & VLAN Scheme

### Johannesburg Head Office VLANs (Layer 3 SVIs on `JHB-CORE-SW1`)

| VLAN ID | Department / Function | Network Subnet | Default Gateway (SVI) |
| :--- | :--- | :--- | :--- |
| **VLAN 20** | Finance | `10.10.20.0/24` | `10.10.20.1` |
| **VLAN 30** | Human Resources (HR) | `10.10.30.0/24` | `10.10.30.1` |
| **VLAN 40** | Sales | `10.10.40.0/24` | `10.10.40.1` |
| **VLAN 50** | ICT | `10.10.50.0/24` | `10.10.50.1` |
| **VLAN 60** | Centralized Servers (DNS/DHCP/Web/File) | `10.10.60.0/24` | `10.10.60.1` |
| **VLAN 80** | Corporate Wi-Fi | `10.10.80.0/24` | `10.10.80.1` |
| **VLAN 90** | Guest Wi-Fi (Isolated) | `10.10.90.0/24` | `10.10.90.1` |

### Point-to-Point Serial WAN Links (OSPF Dynamic Routing)

| Source Router | Destination Router | WAN Subnet | Local Interface | Remote Interface |
| :--- | :--- | :--- | :--- | :--- |
| `JHB-R1` (Johannesburg) | `DBN-R1` (Durban) | `10.255.0.0/30` | `S0/0/0` | `S0/0/0` (`10.255.0.2`) |
| `JHB-R1` (Johannesburg) | `CPT-R1` (Cape Town) | `10.255.0.8/30` | `S0/0/1` | `S0/0/1` (`10.255.0.10`) |
| `JHB-R1` (Johannesburg) | `PTA-R1` (Pretoria) | `10.255.0.4/30` | `S0/0/1` | `S0/0/1` (`10.255.0.6`) |
| `PTA-R1` (Pretoria) | `RET-R1` (Retail) | `10.255.0.12/30` | `S0/0/0` | `S0/0/0` (`10.255.0.13`) |

---

## 🔒 Security & Resilience Controls
* **VLAN Segmentation & Guest Isolation:** Logically separates Finance, HR, Sales, ICT, and Servers while isolating Guest Wi-Fi (`VLAN 90`) from internal corporate networks.
* **Access Control Lists (ACLs):** Inbound ACLs applied to `VLAN 90` and departmental boundaries to block unauthorized inter-VLAN traffic.
* **Switch Port Security:** Sticky MAC address limiting enabled on access ports to prevent unauthorized physical device connections.
* **Encrypted Device Management:** SSH configured with admin authentication on VTY lines to replace insecure remote access protocols.
* **Dynamic Routing:** OSPF deployed across all WAN links for automatic route learning and scalable branch expansion.

---

## 📁 Repository Contents
* `Packet Tracer impl.pkt` — Complete Cisco Packet Tracer network simulation file
* `architecture-diagram.png` — Logical network topology diagram (Visio)
* `packet-tracer-topology.png` — Live Cisco Packet Tracer implementation screenshot
* `Network_Design_POE_Report.pdf` — Executive Design Justification Report (Optional if you wish to include it)

## 🚀 How to Run the Simulation
1. Download the `.pkt` file from this repository.
2. Open it in **Cisco Packet Tracer** (Version 8.2 or newer).
3. Test end-to-end OSPF routing and inter-VLAN connectivity by sending a Simple PDU or running `ping` between any branch workstation (e.g., Durban, Cape Town, Pretoria, or Retail) and the Johannesburg server VLAN (`10.10.60.0/24`).
