# 🌐 Enterprise Network Design & Implementation — Ubuntu Retail and Distribution (Pty) Ltd

A hierarchical, security-focused multi-branch enterprise network designed for **Ubuntu Retail and Distribution (Pty) Ltd** to support regional distribution centres, retail branches, e-commerce operations, and hybrid working. Developed as part of my **Network Design Portfolio of Evidence (NETD6222)** using **Microsoft Visio** and simulated end-to-end in **Cisco Packet Tracer**.

---

## 🗺️ Network Architecture & Implementation

### 1. Logical Enterprise Architecture
![Logical Architecture Diagram](architecture-diagram.png)

### 2. Cisco Packet Tracer Implementation
![Cisco Packet Tracer Topology](packet-tracer-topology.png)

---

## 🏢 Sites & Infrastructure Breakdown
* **Johannesburg Head Office (`10.10.0.0/16`) – Central Core & Services:**
  * **Edge & Core:** Connected to the Internet (`203.0.113.0/30`) via `ISP-R1` and `JHB-R1`, routing into a Layer 3 multilayer core switch (`JHB-CORE-SW1`) performing hardware-level inter-VLAN routing via Switch Virtual Interfaces (SVIs).
  * **Departmental Access:** `JHB-SW1` (Finance & HR), `JHB-SW2` (Sales & ICT), and `JHB-SW3` (Centralized Servers & Wireless Access Points) connected via `802.1Q` trunk links.
  * **Centralized Servers (`JHB-DNS-DHCP`, `JHB-FILE`, `JHB-WEB`):** Dedicated DHCP pools per VLAN and internal DNS A-records (`www.enterprise.local` at `10.10.60.20` and `file.enterprise.local` at `10.10.60.30`).
  * **Segmented Wireless LAN:** Separate Corporate (`Enterprise-Corporate`, VLAN 80) and Guest (`Enterprise-Guest`, VLAN 90) access points.
* **Durban Distribution Centre (`10.20.0.0/16`):** `DBN-R1` & `DBN-SW1` supporting Warehouse & Logistics operations.
* **Cape Town Distribution Centre (`10.30.0.0/16`):** `CPT-R1` & `CPT-SW1` supporting Warehouse & Logistics operations.
* **Pretoria Retail Support Office (`10.40.0.0/16`):** `PTA-R1` & `PTA-SW1` supporting Sales & Marketing operations.
* **Representative Retail Branch (`10.50.0.0/16`):** `RET-R1` & `RET-SW1` serving as a scalable blueprint for all retail branches.

---

## 📋 Hierarchical IP Addressing & VLAN Scheme

### Regional Site Address Blocks

| Site / Location | IPv4 Address Block | Role |
| :--- | :--- | :--- |
| **Johannesburg Head Office** | `10.10.0.0/16` | Central Core, Departments, Servers & Wi-Fi |
| **Durban Distribution Centre** | `10.20.0.0/16` | Regional Warehouse & Logistics |
| **Cape Town Distribution Centre** | `10.30.0.0/16` | Regional Warehouse & Logistics |
| **Pretoria Retail Support Office** | `10.40.0.0/16` | Regional Sales & Marketing |
| **Retail Branches** | `10.50.0.0/16` | Point-of-Sale & Retail Operations |
| **WAN Infrastructure** | `10.255.0.0/24` | Point-to-Point Serial `/30` WAN Links |

### Johannesburg Head Office VLAN Allocation (`JHB-CORE-SW1`)

| VLAN ID | VLAN Name | Subnet | Default Gateway (SVI) | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | `MANAGEMENT` | `10.10.10.0/24` | `10.10.10.1` | Management users |
| **VLAN 20** | `FINANCE` | `10.10.20.0/24` | `10.10.20.1` | Finance department |
| **VLAN 30** | `HR` | `10.10.30.0/24` | `10.10.30.1` | Human Resources |
| **VLAN 40** | `SALES` | `10.10.40.0/24` | `10.10.40.1` | Sales department |
| **VLAN 50** | `ICT` | `10.10.50.0/24` | `10.10.50.1` | ICT department |
| **VLAN 60** | `SERVERS` | `10.10.60.0/24` | `10.10.60.1` | Enterprise servers (DNS/DHCP/Web/File) |
| **VLAN 70** | `Voice` | `10.10.70.0/24` | `10.10.70.1` | IP telephony |
| **VLAN 80** | `CORPORATE_WIFI` | `10.10.80.0/24` | `10.10.80.1` | Employee wireless (`Enterprise-Corporate`) |
| **VLAN 90** | `GUEST_WIFI` | `10.10.90.0/24` | `10.10.90.1` | Isolated guest wireless (`Enterprise-Guest`) |
| **VLAN 100** | `Network Management` | `10.10.100.0/24` | `10.10.100.1` | Switch & router SSH administration |

---

## 🔒 Security & Routing Implementation Highlights
* **Dynamic WAN Routing (OSPF Process 1):** Configured across all Serial `/30` WAN links (`JHB-R1`, `DBN-R1`, `CPT-R1`, `PTA-R1`, `RET-R1`) and `JHB-CORE-SW1`, achieving full adjacency (`FULL` state) and automatic inter-site route propagation.
* **Guest Wireless Isolation (`GUEST_BLOCK` ACL):** Extended IP Access Control List applied on `JHB-CORE-SW1` explicitly denying `VLAN 90` (`10.10.90.0/24`) access to Finance, HR, Sales, ICT, and Server subnets while permitting outbound Internet traffic.
* **Switch Port Security:** Configured on access ports (e.g., `JHB-SW1` `Fa0/2`–`Fa0/3`) with sticky MAC learning, maximum MAC count of `1`, and `Restrict` violation mode.
* **Encrypted Remote Management:** SSH enabled on core and access infrastructure (`JHB-CORE-SW1` at `10.10.100.1`, `JHB-SW1` at `10.10.100.11`, etc.) to secure administrative CLI sessions.

---

## 📁 Repository Contents
* `Packet Tracer impl.pkt` — Full Cisco Packet Tracer network simulation
* `architecture-diagram.png` — Logical enterprise topology diagram (Microsoft Visio)
* `packet-tracer-topology.png` — Exported Cisco Packet Tracer physical/logical build
* `Enterprise_Network_Design_Report.pdf` — Full technical design specification & CLI verification report 

## 🚀 How to Run & Verify
1. Download `Packet Tracer impl.pkt` and open it in **Cisco Packet Tracer** (v8.2 or newer).
2. **Test Inter-Site OSPF Connectivity:** Run `ping` from any Johannesburg workstation (e.g., `JHB-FIN-PC01`) to regional subnets (`10.30.10.10` in Cape Town, `10.40.10.10` in Pretoria, or `10.50.10.10` in Retail).
3. **Verify Guest ACL Security:** From `JHB-GUEST-LAPTOP` (`VLAN 90`), ping `10.10.90.1` (succeeds) and ping `10.10.20.10` in Finance (returns `Destination host unreachable`).

