# SOC / NOC Home Lab — Isolated Multi-Subnet Network with OPNsense & Suricata IDS

A virtualized Security Operations Center (SOC) and Network Operations Center (NOC) home lab built in VirtualBox. The lab segments attacker, victim, and monitoring hosts behind an **OPNsense** firewall, enforces strict egress isolation on the vulnerable target subnet, and validates real-time intrusion detection using **Suricata IDS** against live reconnaissance and exploitation traffic.

---

## Architecture & Network Topology

All inter-subnet routing, firewall policy enforcement, and intrusion detection are handled centrally by OPNsense across four network interfaces:

| Interface | Device | Subnet / IPv4 | Connected Host(s) | Internet Access | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **WAN** | `em0` | `10.0.2.15/24` (DHCP, GW `10.0.2.2`) | VirtualBox NAT | Yes | Updates, Suricata rule downloads, external routing |
| **LAN** | `em1` | `192.168.10.0/24` (`192.168.10.1`) | Kali Linux | Yes | Attack simulation, OPNsense Web GUI management |
| **Victim** (`opt1`) | `em2` | `192.168.20.0/24` (`192.168.20.1`) | Metasploitable 2 (`192.168.20.10`) | **Blocked** | Vulnerable target restricted to `192.168.0.0/16` |
| **SOC** (`opt2`) | `em3` | `192.168.30.0/24` (`192.168.30.1`) | Zabbix / Monitoring Node | Restricted | Network health, availability, and alert visibility |

### OPNsense Interfaces Overview
All four interfaces active with their respective IPv4 assignments:

![OPNsense Interfaces Overview](screenshots/01-interfaces-overview.png)

---

## Network Segmentation & Isolation Design

Because Metasploitable 2 (`192.168.20.10`) is intentionally vulnerable, it must never reach the public internet or expose host networks.

* **Default-Deny Policy:** OPNsense implicitly drops all traffic not explicitly permitted.
* **Scoped Pass Rule:** The **Victim** interface contains a single IPv4 Pass rule allowing traffic from `Victim network` strictly to `192.168.0.0/16`, permitting internal lab communication while blocking all external/internet-bound traffic.

### Victim Firewall Rules
![Victim Firewall Rules](screenshots/02-firewall-victim-rules.png)

### Isolation Verification
Verified from the Victim host (`192.168.20.10`) via ICMP ping tests:
* **Gateway (`192.168.20.1`):** `0% packet loss` (internal lab routing functional)
* **External (`8.8.8.8`):** `100% packet loss` (egress to the internet successfully blocked)

![Victim Isolation Ping Test](screenshots/05-victim-isolation-ping-test.png)

---

## Attack Simulation & IDS Detection

To validate Suricata IDS visibility on OPNsense, controlled attack traffic was generated from the **LAN** (Kali Linux) subnet against the **Victim** (Metasploitable 2 — `192.168.20.10`) host:

1. **Network Reconnaissance (Nmap):** Service and version enumeration (`nmap -sV 192.168.20.10`), identifying 23 open TCP ports including `vsftpd 2.3.4`, `OpenSSH 4.7p1`, `Apache httpd 2.2.8`, `Samba 3.X–4.X`, `UnrealIRCd`, and the `1524/tcp` Metasploitable root bindshell.
2. **Credential Attack (SSH Brute-Force):** Repeated authentication attempts against `192.168.20.10:22`.
3. **Web Vulnerability Scanning (Nikto):** Automated HTTP enumeration targeting vulnerable web services on port 80.

### Nmap Enumeration Results
![Nmap Scan on Metasploitable](screenshots/03-nmap-metasploitable-scan.png)

### Suricata IDS Alerts
OPNsense Suricata successfully detected and logged alerts across all three attack categories (Nmap, SSH brute-force, and Nikto):

![OPNsense Suricata Alerts Table](screenshots/04-suricata-alerts-table.png)

---

## Repository Structure

```text
soc-noc-home-lab/
├── README.md
├── configs/        # Exported firewall/IDS configurations (sanitized)
├── docs/           # Additional runbooks, architecture notes, and playbooks
└── screenshots/    # Verification evidence (interfaces, rules, scans, alerts)
