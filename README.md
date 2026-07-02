# Cybersecurity Internship: Network Scanning & Reconnaissance
---

[![Security - Reconnaissance](https://img.shields.io/badge/Security-Reconnaissance-blueviolet?style=for-the-badge&logo=shield)](https://github.com/)
[![Tool - Nmap](https://img.shields.io/badge/Tool-Nmap-blue?style=for-the-badge&logo=nmap)](https://nmap.org/)
[![Lab - VMware](https://img.shields.io/badge/Lab-VMware%20Workstation-orange?style=for-the-badge&logo=vmware)](https://www.vmware.com/)
[![License - MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

## Project Overview

This repository documents the completion of **Task 1: Network Scanning & Reconnaissance** as part of a professional Cyber Security Internship. The goal of this task is to design a secure, isolated virtualization lab environment, perform host discovery, scan ports, detect services and operating systems, analyze network configurations, and document the vulnerabilities of target systems.

The targets scanned were inside an authorized, self-contained local virtual lab containing a known vulnerable machine (**Metasploitable 2**) targeted from a security auditing platform (**Kali Linux**).

*   **Principal Engineer:** [Your Name / GitHub Profile]
*   **Detailed Lab Report:** [REPORT.md](REPORT.md)
*   **Command Line Reference:** [commands.md](commands.md)

---

## Objectives

1.  **Isolate & Setup:** Establish a secure, host-only virtualization subnet to prevent scan traffic from leaking onto production networks.
2.  **Host Discovery:** Perform network sweeps to discover active nodes on the subnet.
3.  **Port Scanning:** Scan active hosts to determine open, closed, and filtered TCP ports.
4.  **Service Fingerprinting:** Detect version numbers of services running on open ports.
5.  **Operating System Detection:** Map OS kernel fingerprints to evaluate potential targets.
6.  **Vulnerability Mapping:** Correlate identified services and versions to known CVEs and misconfigurations.
7.  **Documentation:** Author clear, professional-grade cybersecurity reports and reference guides.

---

## Lab Environment & Topology

### Lab Configurations
*   **Hypervisor:** VMware Workstation
*   **Network Type:** Host-Only Subnet (`VMnet1`)
*   **IP Subnet:** `192.168.153.0/24`
*   **Attacker Machine:** Kali Linux (`192.168.153.133`)
*   **Target Machine:** Metasploitable 2 (`192.168.153.129`)

### Network Topology

```mermaid
graph TD
    subgraph "VMware Workstation Host-Only Subnet (192.168.153.0/24)"
        A[Attacker: Kali Linux<br>IP: 192.168.153.133] <--> |Internal Virtual Switch VMnet1| B(Target: Metasploitable 2<br>IP: 192.168.153.129)
    end
    C[Host System / Internet] -.->|Isolated - Traffic Blocked| B
    C -.->|Isolated - Traffic Blocked| A
```

---

## Tools & Nmap Features Used

*   **Nmap (Network Mapper):** Core scanner used for host discovery, port scanning, and OS detection.
    *   `Host Discovery (-sn)`: Ping sweeping to map active machines.
    *   `Stealth SYN Scan (-sS)`: Half-open scanning to discover open ports silently.
    *   `Service Version Detection (-sV)`: Banner grabbing to map applications.
    *   `Operating System Detection (-O)`: Analyzing IP/TCP headers to map the OS kernel.
    *   `Nmap Scripting Engine (NSE)`: Automation of light security scripts.
    *   `Aggressive Scan (-A)`: Combines OS, version, script scanning, and traceroute.
    *   `Full Port Scan (-p-)`: Scans all 65,535 TCP ports.
*   **Zenmap:** GUI frontend for Nmap (used for graphical scan layout analysis).

---

## Project Structure

```
Network-Scanning-Internship/
├── README.md               # Project overview, lab specs, and quick references (This File)
├── REPORT.md               # Comprehensive 12-15 page equivalent internship report
├── commands.md             # Nmap CLI manual with flag breakdowns and packets details
├── LICENSE                 # MIT Open-Source License
├── .gitignore              # Ignores temp files, backup files, and system junk
├── scans/                  # Saved raw scan output files (.txt format)
└── screenshots/            # Directory containing step-by-step screenshot proofs
```

---

## Commands Summary

Below is a summary of the primary scans executed. For a detailed breakdown of flags and the network packet dynamics of these commands, refer to [commands.md](commands.md).

| Step | Scan Objective | Command |
| :--- | :--- | :--- |
| **1** | Host Discovery | `nmap -sn 192.168.153.0/24` |
| **2** | Basic TCP Port Scan | `nmap -sS 192.168.153.129` |
| **3** | Service Version Detection | `nmap -sV -T4 192.168.153.129` |
| **4** | OS Fingerprinting | `nmap -O --osscan-guess 192.168.153.129` |
| **5** | Aggressive Auditing | `nmap -A -T4 192.168.153.129` |
| **6** | Full Port Scan (65k Ports) | `nmap -p- -T4 192.168.153.129` |

---

## Key Results & Findings

Scans of the target host (**Metasploitable 2**: `192.168.153.129`) revealed a highly insecure default configuration with multiple legacy cleartext services, obsolete daemon versions, and known high-risk backdoors.

### High-Risk Findings Table

| Port | Service | Software Version | Risk Assessment | Identified Vulnerability Vector |
| :--- | :--- | :--- | :--- | :--- |
| **21** | FTP | `vsftpd 2.3.4` | **Critical** | Contains a known backdoor (CVE-2011-2523) allowing command execution. |
| **23** | Telnet | `Linux telnetd` | **High** | Cleartext management console; credentials can be sniffed. |
| **25** | SMTP | `Postfix` | **Medium** | Information disclosure (user enumeration allowed). |
| **80** | HTTP | `Apache HTTPD 2.2.8` | **High** | Outdated web server hosting vulnerable PHP scripts (Mutillidae/DVWA). |
| **139/445**| NetBIOS/SMB | `Samba 3.X` | **Critical** | Vulnerable to remote code execution (e.g., Samba `usermap_script`). |
| **1099** | RMI Registry | `Java RMI` | **Critical** | Default configuration allows arbitrary class loading / code execution. |
| **2049** | NFS | `Network File System` | **High** | Misconfigured exports allowing root access to the target filesystem. |
| **3306** | MySQL | `MySQL 5.0.51a` | **High** | Exposes database configuration; weak default credentials risk database compromise. |
| **5900** | VNC | `vnc-obj` | **Critical** | Configured with weak default passwords ("password") allowing total desktop takeover. |

For a complete scan inventory and technical breakdown of vulnerabilities, see [REPORT.md](REPORT.md).

---

## Professional Skills Acquired

*   **Virtual Lab Engineering:** Configuring isolated Host-Only networking subnets to safely host penetration testing scenarios without internet egress leaks.
*   **Packet Mechanics Recognition:** Understanding TCP SYN, ACK, RST handshake patterns, and timing optimizations in scanning.
*   **Service Versioning & Banner Analysis:** Querying daemons, analyzing banners, and matching service versions to security advisories.
*   **OS Fingerprinting Interpretations:** Analyzing TCP/IP stack replies to identify operating system kernels.
*   **Vulnerability Remediation Planning:** Compiling hardening checklists, firewall rules, and migration steps for legacy protocols.

---

## Ethical Considerations & Disclaimer

This project was performed in a fully isolated virtualization lab under a controlled, private subnet environment. No production networks, public systems, or unauthorized assets were scanned. 

### Legal Disclaimer
> [!IMPORTANT]
> The materials, commands, and results contained in this repository are for educational, security training, and professional portfolio purposes only. Conducting network scans against targets without prior written authorization is illegal and violates the Computer Fraud and Abuse Act (CFAA) and international cyber crime laws. The author assumes no liability for misuse of the techniques described in this repository.
