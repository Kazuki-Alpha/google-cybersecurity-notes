# Course 3 Master Cheat Sheet: Connect and Protect (Modules 1–4)

Complete technical and exam review guide covering all 4 modules of **Google Cybersecurity Course 3: Connect and Protect: Networks and Network Security**.

---

## Module 1: Network Architecture

### 1. Core Network Devices & Scope
* **LAN (Local Area Network):** Small area (home, school, office building).
* **WAN (Wide Area Network):** Large geographic area (city, state, country — e.g., the Internet).
* **Hub:** Broadcasts incoming data to **every** connected device (least secure, enables passive sniffing).
* **Switch:** Sends data only to the **specific destination device** using **MAC addresses** (Layer 2).
* **Router:** Connects **multiple networks** together and routes packets using **IP addresses** (Layer 3).
* **Modem:** Connects the router/LAN to the ISP and brings Internet access to the LAN.
* **Cloud Computing & SDN (Software-Defined Networking):** Remote servers/services hosted via the Internet; virtualized network management separated from physical hardware.
* **Bandwidth vs. Speed:**
  * **Bandwidth:** *Maximum* data transmission capacity (bps).
  * **Speed:** *Actual rate* at which a device sends/receives data (bps).

### 2. TCP/IP Model (4 Layers) vs. OSI Model (7 Layers)

| TCP/IP Layer | Corresponding OSI Layers | Key Function & Protocols / Addressing |
| :--- | :--- | :--- |
| **4. Application** | 7. Application · 6. Presentation · 5. Session | End-user services & formatting (`HTTP`, `HTTPS`, `DNS`, `SSH`, `SFTP`, `SNMP`) |
| **3. Transport** | 4. Transport | End-to-end delivery & **Ports** (`TCP` = reliable/connection-oriented; `UDP` = fast/connectionless) |
| **2. Internet** | 3. Network | Logical addressing & routing (`IP`, `ICMP`, **IP Address**, Routers) |
| **1. Network Access** | 2. Data Link · 1. Physical | Physical transmission & local framing (`ARP`, Ethernet, Wi-Fi, **MAC Address**, Switches) |

* **IP Address:** Logical address identifying a device's location on a network (changes across networks; IPv4 = 32-bit, IPv6 = 128-bit).
* **MAC Address:** Permanent physical alphanumeric identifier burned into a NIC (used inside local networks).
* **Port:** Software-based endpoint organizing traffic to specific services (e.g., `80` HTTP, `443` HTTPS, `22` SSH/SFTP, `53` DNS).

---

## Module 2: Network Operations

### 1. Essential Network & Wireless Protocols
* **ARP (Address Resolution Protocol):** Resolves an IP address to the MAC address of the next device/router on the local path.
* **DNS (Domain Name System):** Translates domain names (e.g., `example.com`) into IP addresses.
* **HTTP / HTTPS:** Web client–server communication (`HTTPS` encrypts traffic via TLS/SSL).
* **SSH (Secure Shell):** Encrypted remote command-line shell to another system.
* **SFTP (Secure File Transfer Protocol):** Encrypted file transfer over SSH.
* **SNMP (Simple Network Management Protocol):** Monitors and manages network devices.
* **IEEE 802.11 (Wi-Fi) & Wireless Security Evolution:** `WEP` (deprecated/weak) → `WPA` → `WPA2` (AES) → `WPA3` (strongest current standard, protects against brute-force/offline dictionary attacks).

### 2. Firewalls, Zones, Proxies & VPNs
* **Stateful vs. Stateless Firewalls:**
  * **Stateful:** Tracks active connection states and context to proactively filter threats.
  * **Stateless:** Inspects each packet independently using predefined static rules (does not track session state).
  * **Cloud-based Firewalls:** Software firewalls hosted and managed within a cloud provider's environment.
* **Port Filtering:** Firewall function that allows only required ports and blocks unused ports.
* **Security Zones & Segmentation:**
  * **Uncontrolled Zone:** External network outside organizational control (the Internet).
  * **Controlled Zone (DMZ / Restricted Subnet):** Buffer subnet protecting the internal network from the uncontrolled zone.
  * **Subnetting & CIDR:** Dividing a network into logical subnets (e.g., `/24`) to limit blast radius and organize traffic.
* **Proxy Servers:**
  * **Forward Proxy:** Sits in front of internal clients; regulates/restricts *users' outbound access* to the Internet.
  * **Reverse Proxy:** Sits in front of internal servers; regulates/restricts *Internet inbound access* to internal servers.
* **VPN (Virtual Private Network):** Masks public IP/virtual location and uses **Encapsulation** (wrapping sensitive packets inside encrypted outer packets).
  * **IPSec:** Mature protocol suite operating at the Network layer (widely used in enterprise site-to-site/remote VPNs).
  * **WireGuard:** Modern, lightweight, high-speed cryptographic VPN protocol with a smaller codebase.

---

## Module 3: Secure Against Network Intrusion

### 1. Denial of Service (DoS / DDoS) Attacks
* **DoS vs. DDoS:** DoS floods a target from a single source; **DDoS** uses a distributed **Botnet** (malware-infected devices controlled by a *bot-herder*) from multiple locations.
* **SYN Flood:** Exploits the TCP 3-way handshake by flooding a server with `SYN` packets without completing `ACK`, exhausting connection tables.
* **ICMP Flood:** Overwhelms a target with rapid `ICMP` Echo Request (ping) packets.
* **Ping of Death:** Sends malformed/oversized `ICMP` packets larger than **64 KB** to crash or freeze legacy systems.
* **Smurf Attack:** Spoofs the victim's IP address and broadcasts `ICMP` pings to a network so every host floods the victim with replies.

### 2. Interception & Spoofing Attacks
* **Packet Sniffing:**
  * **Passive Sniffing:** Silently monitors traffic (e.g., on a Hub or unencrypted Wi-Fi) without modifying packets.
  * **Active Sniffing:** Manipulates or injects packets in transit (e.g., ARP poisoning on a Switch).
* **IP Spoofing:** Forges the source IP address of packets to impersonate a trusted host or hide attacker identity.
* **On-Path Attack (MitM):** Attacker inserts themselves between two communicating parties to intercept or alter data in transit.
* **Replay Attack:** Captures valid data packets (such as authentication tokens) and delays or re-transmits them later to gain unauthorized access.

### 3. Reading `tcpdump` Logs (Quick Reference)
Typical `tcpdump` line anatomy:
```text
14:22:01.123456 IP 192.168.1.15.51422 > 10.0.0.5.80: Flags [S], seq 123456, win 64240, length 0
```
* **Timestamp:** `14:22:01.123456`
* **Protocol:** `IP` / `ICMP` / `ARP`
* **Source → Destination:** `SourceIP.SourcePort > DestIP.DestPort`
* **TCP Flags:** `[S]` = SYN (watch for massive floods without `[.]` ACK), `[S.]` = SYN-ACK, `[.]` = ACK, `[P.]` = PSH-ACK, `[F.]` = FIN-ACK, `[R]` = RST.

---

## Module 4: Security Hardening

> **Core Rule:** Security hardening **diminishes** (reduces) the **attack surface** — it does not permanently eliminate it.

### 1. OS Hardening (System Level)
| Vulnerability | OS Hardening Technique | Defense Mechanism |
| :--- | :--- | :--- |
| Exploitable software flaws | **Patch updates (Patch management)** | Closes known OS/app code vulnerabilities promptly. |
| Weak or stolen credentials / Brute force | **MFA** & strong password policies (salting/hashing, lockout limits) | Requires 2+ verification factors; prevents credential reuse/guessing. |
| Excessive permissions | **Principle of Least Privilege (PoLP)** & removing **world-writable files** | Restricts users/files to minimum required permissions. |
| Unnecessary programs/services | Removing/disabling unused apps, services & ports | Shrinks attack surface by removing unmaintained entry points. |
| Lost/stolen devices & hardware disposal | **Full-disk encryption**, **TPM**, & proper disposal | Scrambles data at rest so unauthorized holders cannot read files. |
| Unauthorized system drift | **Checking baseline configuration** | Compares live OS settings against documented baseline standards. |

### 2. Network Hardening (Defense in Depth)
* **Port Filtering & Firewall Maintenance:** Allow only required ports; review and update firewall rules regularly.
* **Network Segmentation:** Create isolated subnets per department and separate critical assets into controlled zones.
* **IDS vs. IPS:**
  * **IDS (Intrusion Detection System):** Passive — detects anomalies/signatures and **alerts** analysts (cannot block).
  * **IPS (Intrusion Prevention System):** Inline — actively **blocks/drops** malicious traffic automatically.
* **SIEM & Network Log Analysis:** Centralizes logs into a single pane of glass to correlate alerts and detect events of interest.
* **Penetration Testing (Pen Test):** Authorized simulated attack to uncover weaknesses before real attackers do.
* **Physical Hardening:** Security cameras, locked server rooms, badge access, requiring personal devices turned off in secure areas.

### 3. Cloud Hardening
* **Shared Responsibility Model:** Security is shared among the **Cloud Service Provider (CSP)** (physical infrastructure, host OS, hypervisor), the **Security Team** (cloud configs, IAM, monitoring), and **Individual Users** (credentials, MFA, safe practices).
* **Common Root Cause of Cloud Breaches:** **Misconfigured** cloud services.
* **Server Baseline Images:** Comparing live cloud servers to a hardened baseline image prevents **unverified changes**.
* **Service Separation:** Separate cloud data and applications by service category (e.g., age, internal backend vs. public front-end).
* **Cloud Cryptography:** Encrypt data in transit (TLS) and at rest; use **Cryptographic Erasure (Crypto-shredding)** to destroy all decryption keys when retiring cloud data.

### 4. NIST Cybersecurity Framework (CSF) 5 Core Functions
1. **Identify:** Audit assets, networks, risks, and attack types.
2. **Protect:** Implement firewalls, IPS, MFA, patching, segmentation, baselines, and training.
3. **Detect:** Deploy SIEM, IDS/IPS, continuous network monitoring, and log analysis.
4. **Respond:** Contain, neutralize, analyze evidence, communicate, and update playbooks.
5. **Recover:** Restore critical services first from clean backups/baselines, verify stability, and communicate status.
