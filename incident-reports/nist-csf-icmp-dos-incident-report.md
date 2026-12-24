# Incident Report Analysis: ICMP Flood Denial of Service (DoS) Attack

**Framework Applied:** NIST Cybersecurity Framework (CSF) — *Identify, Protect, Detect, Respond, Recover*  
**Course:** Google Cybersecurity Professional Certificate — Course 3 Portfolio Activity  
**Role:** Cybersecurity Analyst  

---

## Executive Summary

A multimedia company providing web design, graphic design, and social media marketing services to small businesses experienced a **Denial of Service (DoS) attack** that compromised its internal network for **two hours**. During the incident, an external malicious actor exploited an **unconfigured perimeter firewall** to send an overwhelming flood of **ICMP (Internet Control Message Protocol)** ping packets into the company's network. Internal network services suddenly stopped responding, preventing legitimate internal traffic from accessing network resources and halting normal business operations.

The incident management team resolved the immediate outage by blocking incoming ICMP packets, taking all non-critical network services offline, and restoring critical network services. Following the investigation, the network security team remediated the root vulnerability by implementing an ICMP rate-limiting firewall rule, source IP address verification to detect spoofed IPs, network monitoring software, and an **IDS/IPS (Intrusion Detection / Intrusion Prevention System)** to filter suspicious ICMP traffic.

---

## NIST CSF Incident Analysis

### 1. Identify
* **Attack Type:** ICMP Flood Denial of Service (DoS) attack (with potential IP spoofing) originating from an external source and exploiting an unconfigured perimeter firewall.
* **Affected Assets & Processes:**
  * **Technology:** Perimeter firewall (misconfigured/unconfigured), internal network infrastructure (routers, switches, bandwidth), and internal network services.
  * **Business Processes:** Web design, graphic design, and social media marketing operations (2 hours of service downtime).
  * **People:** Internal employees and IT/network administrators requiring access to internal resources.
* **Proactive Governance:** Maintain an accurate asset inventory and conduct regular security audits of internal networks, firewall rules, systems, devices, and access privileges to detect security gaps before exploitation.

### 2. Protect
* **Perimeter & Protective Technology:** Enforce strict default-deny firewall rules including **ICMP rate limiting**, **source IP address verification (uRPF)** to drop spoofed/untrusted traffic, and **port filtering** to close unused ports. Operate an inline **IPS** to automatically drop malicious ICMP floods before they reach internal servers.
* **Access Control:** Restrict administrative access to network infrastructure using the **Principle of Least Privilege (PoLP)** and **Multi-Factor Authentication (MFA)**.
* **Procedures & Maintenance:** Establish documented **baseline configurations**, require mandatory configuration reviews prior to production deployment, implement **network segmentation** separating critical and non-critical services, and apply routine firewall maintenance and OS/firmware **patch updates**.
* **Awareness & Training:** Train IT and network personnel on secure firewall configuration and network hardening standards.

### 3. Detect
* **Continuous Monitoring & SIEM:** Integrate network monitoring software with a centralized **SIEM (Security Information and Event Management)** platform to collect, correlate, and analyze logs from firewalls, servers, applications, and authentication systems in real time.
* **IDS/IPS Alerting:** Configure signature-based and anomaly-based detection rules to trigger immediate alerts on abnormal external ICMP spikes or spoofed source IP headers.
* **Traffic & Account Inspection:** Use packet capture tools (`tcpdump`, Wireshark) and flow logs to verify anomalies, and monitor software applications and user accounts continuously to track authorized vs. unauthorized access and unusual account behavior.

### 4. Respond
* **Containment & Mitigation:** Immediately block malicious source IPs or flood traffic at the perimeter firewall/IPS, isolate impacted network segments, and take non-critical services offline temporarily to protect critical operations.
* **Neutralization:** Tighten firewall rate-limiting or temporary ICMP blocking rules and confirm no secondary intrusions or unauthorized changes occurred.
* **Incident Analysis:** Preserve and analyze firewall logs, IDS/IPS alerts, SIEM timelines, and packet captures to establish root cause, attack vector, and full scope of impact.
* **Communications & Improvements:** Notify IT staff, management, and affected stakeholders promptly. Conduct a post-incident review ("lessons learned") to refine response playbooks, alerting thresholds, and recovery workflows.

### 5. Recover
* **Information Required Immediately:** Verified **baseline configurations** for firewalls and servers, a prioritized **service inventory** (critical vs. non-critical), network topology diagrams, ISP/vendor contacts, and clean, verified **backups**.
* **Restoration Process:** Confirm full attack neutralization and active hardened firewall/IPS rules before reconnecting systems. Restore **critical services first**, verify connectivity and stability, then restore **non-critical services** in phases while continuously monitoring SIEM dashboards for recurring anomalies.
* **Recovery Improvements & Communication:** Automate configuration backups, regularly test disaster recovery procedures, and communicate restoration milestones transparently to end users, IT staff, and leadership.

---

## Reflections & Key Takeaways

This incident demonstrates how a single configuration gap—deploying an unconfigured perimeter firewall—can disrupt an entire organization's operations. Applying the **NIST CSF** aligns technical defense-in-depth controls (firewall rate limiting, source IP verification, IDS/IPS, SIEM) with operational discipline (baseline checks, audits, playbooks, and phased recovery) to minimize downtime and strengthen long-term network resilience.
