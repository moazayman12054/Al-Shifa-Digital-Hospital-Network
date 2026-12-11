# Al-Shifa-Digital-Hospital-Network
3. Enterprise Network Design and Simulation for a 3-Floor Hospital using Cisco Packet Tracer (VLANs, Inter-VLAN Routing, SSH, DHCP, DNS).
# 🏥 Al-Shifa Digital Hospital Network Infrastructure

A complete enterprise network design and simulation for a 3-floor hospital built using **Cisco Packet Tracer**. The project focuses on network segmentation, security, centralized services, and remote administration.

## 📌 Network Topology Overview
The network is logically segmented into **3 VLANs** to isolate traffic between different hospital departments and ensure data security:

* **1st Floor (Clinic & Reception Floor - `192.168.1.0/24`):** Dedicated to reception desks and patient services (`PC5`, `PC6`).
* **2nd Floor (Medical Operations Floor - `192.168.2.0/24`):** Dedicated to doctors, ICU, and radiology departments (`PC3`, `PC4`).
* **3rd Floor (Administration & Data Center - `192.168.3.0/24`):** Houses the main `Hospital-Router`, central `Server1`, and IT admin workstation (`Laptop0`).

---

## 🛠️ Technologies & Protocols Implemented
* **VLANs & Trunking:** Logical separation of departments across multiple switches (`Switch-Floor1`, `Switch-Floor2`, `Switch-Floor3`).
* **Inter-VLAN Routing (Router-on-a-Stick):** Enables secure communication between different floors via `Hospital-Router`.
* **SSH (Secure Shell):** Configured on `Hospital-Router` for encrypted remote management from `Laptop0`.
* **DHCP Server:** Automated IP address allocation (`serverPool`) managed by `Server1`.
* **DNS Server:** Local domain resolution mapping `www.alshifa.local` to `192.168.3.10`.

---

## ✅ Testing & Verification
* **Connectivity:** Verified full end-to-end connectivity across all subnets using `ICMP` (`Ping`).
* **Remote Access:** Successfully established an `SSH` session from `Laptop0` (`192.168.3.x`) to `Hospital-Router` (`192.168.3.1`).

---

## 📂 Files Included
* `Al-Shifa-Hospital.pkt`: The main Cisco Packet Tracer simulation file.
* `Images/`: Screenshots of the topology, server configurations, and verification tests.
