# SOC / NOC Home Lab — Isolated Multi-Subnet Network with OPNsense & Suricata IDS

A virtualized **Security Operations Center (SOC)** and **Network Operations Center (NOC)** home lab built in Oracle VirtualBox. This project demonstrates how to segment an enterprise-style network behind an **OPNsense** firewall, enforce strict egress isolation on a vulnerable host, and validate real-time intrusion detection using **Suricata IDS** against live reconnaissance, web scanning, and exploitation traffic.

---

## What This Lab Demonstrates
* **Network Segmentation:** Multi-subnet routing across four isolated interfaces (`WAN`, `LAN`, `Victim`, `SOC`).
* **Egress Firewall Policy:** Default-deny perimeter rules preventing a compromised host from reaching the public internet.
* **Intrusion Detection (NIDS):** Real-time alert generation with Suricata (Emerging Threats Open ruleset) for Nmap scans, Nikto web attacks, and a live `vsftpd 2.3.4` backdoor root shell.
* **NOC Readiness:** Pre-provisioned monitoring subnet (`192.168.30.0/24`) for Phase 2 Zabbix SNMP/ICMP monitoring.

---

## Architecture & Network Topology

All inter-subnet routing, firewall filtering, and IDS inspection are handled centrally by **OPNsense**:

| Interface | Device | Subnet / IPv4 | Connected Host(s) | Internet Access | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **WAN** | `em0` | `10.0.2.15/24` (DHCP, GW `10.0.2.2`) | VirtualBox NAT | Yes | Updates, Suricata rule downloads, external routing |
| **LAN** | `em1` | `192.168.10.0/24` (`192.168.10.1`) | Kali Linux (`192.168.10.197`) | Yes | Attack simulation, OPNsense Web GUI management |
| **Victim** (`opt1`) | `em2` | `192.168.20.0/24` (`192.168.20.1`) | Metasploitable 2 (`192.168.20.10`) | **Blocked** | Vulnerable target restricted to `192.168.0.0/16` |
| **SOC** (`opt2`) | `em3` | `192.168.30.0/24` (`192.168.30.1`) | *Phase 2: Zabbix (`192.168.30.10`)* | Restricted | Dedicated subnet for SNMP/ICMP NOC monitoring |

### OPNsense Interfaces Overview
All four interfaces active with their assigned IPv4 subnets and routes:

![OPNsense Interfaces Overview](screenshots/01-interfaces-overview.png)

---

## How to Build This Lab

### Prerequisites
* **Hypervisor:** Oracle VirtualBox
* **Host Resources:** Minimum 8 GB RAM (16 GB recommended) and 40 GB free disk space
* **ISOs / Images:** OPNsense, Kali Linux, and Metasploitable 2

### Step-by-Step Setup
1. **Configure OPNsense VM (4 Network Adapters):**
   * **Adapter 1 (`em0` — WAN):** Attached to `NAT`
   * **Adapter 2 (`em1` — LAN):** Attached to `Internal Network` (`lan-attack`)
   * **Adapter 3 (`em2` — Victim):** Attached to `Internal Network` (`lan-victim`)
   * **Adapter 4 (`em3` — SOC):** Attached to `Internal Network` (`lan-soc`)
2. **Assign Interfaces & Static IPs:**
   * Boot OPNsense and assign `em0`–`em3` with static gateway IPs (`192.168.10.1/24`, `192.168.20.1/24`, `192.168.30.1/24`).
3. **Connect Lab Hosts:**
   * Attach **Kali Linux** to `lan-attack` (`192.168.10.0/24`) and access the OPNsense Web GUI at `https://192.168.10.1`.
   * Attach **Metasploitable 2** to `lan-victim` with static IP `192.168.20.10/24` and gateway `192.168.20.1`.
4. **Enforce Egress Isolation on `Victim`:**
   * Under **Firewall > Rules > Victim**, create a single IPv4 **Pass** rule allowing `Victim net` strictly to `192.168.0.0/16`. OPNsense's implicit default-deny rule blocks all external internet traffic.
5. **Enable Suricata IDS:**
   * Under **Services > Intrusion Detection > Administration**, enable IDS on the `Victim` interface, download the **Emerging Threats (ET) Open** ruleset, and apply changes.

---

## Network Segmentation & Isolation Verification

Because Metasploitable 2 (`192.168.20.10`) is intentionally vulnerable, it is strictly isolated from the public internet.

### Victim Firewall Rules
![Victim Firewall Rules](screenshots/02-firewall-victim-rules.png)

### Egress Isolation Ping Test
Verified directly from the Metasploitable 2 console (`192.168.20.10`):
* **Internal Gateway (`192.168.20.1`):** `0% packet loss` (internal lab routing active)
* **External Internet (`8.8.8.8`):** `100% packet loss` (outbound internet traffic blocked)

![Victim Isolation Ping Test](screenshots/05-victim-isolation-ping-test.png)

---

## Attack Simulation & Suricata IDS Detection

Controlled attack traffic was launched from **Kali Linux** (`192.168.10.197`) against **Metasploitable 2** (`192.168.20.10`) to validate IDS visibility:

1. **Service Reconnaissance (Nmap):** Ran `nmap -sV 192.168.20.10`, identifying 23 open TCP ports including `vsftpd 2.3.4`, `OpenSSH 4.7p1`, `Apache httpd 2.2.8`, `Samba 3.X–4.X`, `UnrealIRCd`, and the `1524/tcp` root bindshell.
2. **Backdoor Exploitation (`vsftpd 2.3.4`):** Triggered the backdoor shell on port `6200` and verified root execution (`id`).
3. **Web Vulnerability Scanning (Nikto):** Executed automated HTTP enumeration against port `80`.

### Nmap Enumeration Results
![Nmap Scan on Metasploitable](screenshots/03-nmap-metasploitable-scan.png)

### Suricata IDS Alerts
OPNsense Suricata successfully detected and logged all three attack phases:
* **Reconnaissance:** `ET SCAN Possible Nmap User-Agent Observed` (`SID 2024364`)
* **Post-Exploitation / Root Shell:** `GPL ATTACK_RESPONSE id check returned root` (`SID 2100498`, `192.168.20.10:6200` → `192.168.10.197:44109`)
* **Web Scanning:** Multiple `ET EXPLOIT` and `ET WEB_SERVER` alerts targeting port `80`

![OPNsense Suricata Alerts Table](screenshots/04-suricata-alerts-table.png)

---

## Roadmap (Phase 2 — NOC Monitoring)
* Deploy **Zabbix Server** on Ubuntu Server (`192.168.30.10`) inside the `SOC` subnet.
* Configure **SNMP** polling on OPNsense and **ICMP/TCP** availability checks on lab hosts.
* Execute and document a simulated host outage and recovery alert drill.

---

## Repository Structure

```text
soc-noc-home-lab/
├── LICENSE
├── README.md
└── screenshots/
    ├── 01-interfaces-overview.png
    ├── 02-firewall-victim-rules.png
    ├── 03-nmap-metasploitable-scan.png
    ├── 04-suricata-alerts-table.png
    └── 05-victim-isolation-ping-test.png
```