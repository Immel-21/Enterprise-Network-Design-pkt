# 🌐 Multi-Branch Enterprise Network Design (Cisco Packet Tracer)

A complete enterprise WAN/LAN network infrastructure connecting a central Head Office in Johannesburg to four regional branches across South Africa, designed and simulated in **Cisco Packet Tracer**.

## 🗺️ Network Architecture & Implementation

### 1. Logical Network Design
![Logical Architecture Diagram](architecture-diagram.png)

### 2. Cisco Packet Tracer Build
![Cisco Packet Tracer Topology](packet-tracer-topology.png)

## 🏢 Sites & Infrastructure Breakdown
* **Head Office – Johannesburg:**
  * **Edge & Core:** Cloud Internet connection via `ISP-R1` and `JHB-R1` (Cisco 2911 routers) into a Layer 3 core switch (`JHB-CORE-SW1`, Cisco 3560-24PS).
  * **Departmental Access:** `JHB-SW1` (Finance & HR), `JHB-SW2` (Sales & ICT), and `JHB-SW3` (Servers & Wireless).
  * **Servers & Wi-Fi:** Dedicated `JHB-DNS-DHCP`, `JHB-FILE`, and `JHB-WEB` servers, plus separate Corporate (`JHB-AP-CORP`) and Guest (`JHB-AP-GUEST`) wireless access points.
* **Regional Branches (Connected via Serial WAN Links):**
  * **Durban Office (`DBN-R1` / `DBN-SW1`):** Warehouse & Logistics workstations + local Wi-Fi (`DBN-AP`).
  * **Cape Town Office (`CPT-R1` / `CPT-SW1`):** Warehouse & Logistics workstations + local Wi-Fi (`CPT-AP`).
  * **Pretoria Office (`PTA-R1` / `PTA-SW1`):** Sales & Marketing workstations + local Wi-Fi (`PTA-AP`).
  * **Retail Office (`RET-R1` / `RET-SW1`):** Retail & Support workstations + local Wi-Fi (`RET-AP`).

## 🛠️ Key Protocols & Services
*(Customize this list to match your exact running configurations)*
* **WAN Connectivity:** Point-to-point Serial DCE/DTE links connecting Johannesburg to all four regional routers
* **Switching & Routing:** Layer 3 Inter-VLAN routing on `JHB-CORE-SW1` and dynamic/static routing across branches
* **Network Services:** Centralized DNS, DHCP, File, and Web services hosted at Head Office
* **Wireless LAN:** Branch and segmented Head Office (Corporate vs. Guest) Access Points

## 🚀 How to Open & Test
1. Download the `.pkt` file from this repository.
2. Open it in **Cisco Packet Tracer** (Version 8.2 or newer).
3. Send a test PDU or run `ping` from any branch PC (e.g., `CPT-WH-PC01` or `DBN-LOG-PC01`) to `JHB-WEB` (`Servers / Wi-Fi`) to verify end-to-end WAN routing.
