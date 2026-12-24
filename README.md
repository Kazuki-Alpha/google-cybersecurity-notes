# Course 3: Connect and Protect — Networks and Network Security

> **Google Cybersecurity Professional Certificate (Coursera)**  
> **Status:** Completed (Modules 1–4)  
> **Certificate:** *(Add your Coursera verification link & certificate PDF in `certificates/`)*

---

## Course Overview

This repository documents my completed labs, technical notes, multilingual IT security glossary (English / Japanese / Burmese), and portfolio incident report for **Course 3: Connect and Protect: Networks and Network Security**.

### Modules & Verified Assessment Summary

| Module | Topic | Key Focus Areas | Graded Results |
| :--- | :--- | :--- | :--- |
| **Module 1** | Network Architecture | LAN/WAN, Hub/Switch/Router/Modem, Cloud & SDN, TCP/IP & OSI Models, IP/MAC Addressing | Practice Quizzes: **100%** · Challenge 1: **100%** |
| **Module 2** | Network Operations | Network & Wireless Protocols (ARP, DNS, HTTP/S, SSH, SFTP, SNMP, WPA), Firewalls (Stateful/Stateless), VPNs (WireGuard, IPSec), Security Zones, Subnetting/CIDR, Proxy Servers | Practice Quizzes: **100%** · Challenge 2: **85%** |
| **Module 3** | Secure Against Network Intrusion | DoS/DDoS, ICMP/SYN Flood, Ping of Death, Smurf, `tcpdump` Log Analysis, Active/Passive Packet Sniffing, IP Spoofing, On-Path & Replay Attacks | Activities & Quizzes: **100%** · Challenge 3: **100%** |
| **Module 4** | Security Hardening | OS Hardening, Brute Force Defense, Network Hardening (Port Filtering, Segmentation, IDS/IPS, SIEM), Cloud Hardening (Shared Responsibility, IAM, Baseline Images, Crypto-Shredding), NIST CSF Incident Response | Activities & Quizzes: **100%** · Challenge 4: **100%** · Portfolio Activity: **100%** |

---

## Repository Structure

```text
├── README.md
├── certificates/
│   └── .gitkeep                             # Place Course 3 Certificate PDF here
├── incident-reports/
│   └── nist-csf-icmp-dos-incident-report.md # Portfolio Activity: NIST CSF Incident Report
└── notes/
    ├── course3-master-cheat-sheet.md        # Modules 1–4 Full Exam & Technical Cheat Sheet
    └── course3-glossary-en-jp-mm.md         # 69 Official Terms (EN / JP / MM)
```

---

## Core Technical Skills Demonstrated

* **Network Architecture & Protocols:** OSI & TCP/IP models, IPv4/IPv6 addressing, MAC/ARP resolution, CIDR subnetting, TCP vs. UDP, HTTP/HTTPS, DNS, SSH, SFTP, SNMP, IEEE 802.11 & WPA security evolution.
* **Perimeter Defense & Privacy:** Stateful vs. stateless firewalls, cloud-based firewalls, port filtering, forward/reverse proxy servers, security zones (controlled/uncontrolled), VPN encapsulation (WireGuard & IPSec).
* **Threat Detection & Packet Analysis:** Identifying DoS/DDoS variants (ICMP flood, SYN flood, Ping of Death, Smurf), interception attacks (active/passive sniffing, IP spoofing, on-path, replay), and interpreting `tcpdump` logs.
* **System, Network & Cloud Hardening:** Patch management, MFA, Principle of Least Privilege (PoLP), baseline configurations, full-disk encryption, IDS/IPS, SIEM log analysis, shared responsibility model, IAM, and cryptographic erasure.
* **Incident Response:** Applying the **NIST Cybersecurity Framework (Identify, Protect, Detect, Respond, Recover)** to analyze and remediate a real-world network outage.
