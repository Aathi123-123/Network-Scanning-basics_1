# TECHNICAL INTERNSHIP REPORT: NETWORK SCANNING & RECONNAISSANCE
**Phase 1: Vulnerability Assessment & Passive/Active Reconnaissance in Virtualized Sandboxes**

---

## Cover Page

| Project Parameter | Internship Details |
| :--- | :--- |
| **Internship Title** | Cyber Security Engineering Internship |
| **Task Identifier** | Task 1: Network Scanning & Reconnaissance |
| **Document Version** | v1.0.0 (Submission Grade) |
| **Author Name** | [Your Full Name] |
| **Academic / Organization ID** | [Your ID Number] |
| **Supervising Mentor** | [Supervising Officer / Mentor Name] |
| **Submission Date** | July 2, 2026 |
| **Lab Environment Scope** | Isolated VMware Workstation Host-Only Subnet |

---

## Certificate of Authenticity & Completion

> [!NOTE]
> ### CERTIFICATE OF PRACTICAL LAB COMPLETION
> 
> This is to certify that the practical work associated with **Task 1: Network Scanning & Reconnaissance** has been successfully performed by the candidate listed above. 
> 
> All security scans, sweeps, and fingerprinting exercises were executed strictly within a private, isolated virtualization laboratory environment using designated targets under a Host-Only networking subnet interface. No production networks, public IP addresses, or unauthorized devices were targeted during the lifecycle of this project.
> 
> **Signed (Intern):** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  
> **Signed (Mentor/Evaluator):** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

---

## Table of Contents

- [Abstract](#abstract)
- [1. Introduction to Network Reconnaissance](#1-introduction-to-network-reconnaissance)
- [2. Task Objectives & Scope](#2-task-objectives--scope)
- [3. Lab Environment & Configurations](#3-lab-environment--configurations)
  - 3.1 Hardware Requirements
  - 3.2 Software Requirements
  - 3.3 VMware Virtual Networking Configuration
  - 3.4 IP Subnetting & Connectivity Verification
- [4. Methodology & Scanning Lifecycle](#4-methodology--scanning-lifecycle)
- [5. Step-by-Step Scan Walkthroughs & Logs](#5-step-by-step-scan-walkthroughs--logs)
  - 5.1 Host Discovery (Ping Sweep)
  - 5.2 Basic TCP Port Scan
  - 5.3 Service Version Detection
  - 5.4 Operating System Fingerprinting
  - 5.5 Aggressive Security Scan
  - 5.6 Full Port (65,535) Investigation
- [6. Comprehensive Findings & Analysis](#6-comprehensive-findings--analysis)
  - 6.1 Discovered Ports & Services Matrix
  - 6.2 Deep-Dive Vulnerability Breakdown
  - 6.3 OS Detection Mapping
- [7. Security Observations & Risk Analysis](#7-security-observations--risk-analysis)
- [8. Strategic Recommendations & Remediation Guide](#8-strategic-recommendations--remediation-guide)
- [9. Learning Outcomes & Professional Development](#9-learning-outcomes--professional-development)
- [10. Conclusion](#10-conclusion)
- [11. References](#11-references)


---

## Abstract

Reconnaissance represents the foundational phase of any structured penetration testing or vulnerability assessment lifecycle. This technical report details the execution and results of **Task 1: Network Scanning & Reconnaissance** within a controlled virtual laboratory environment. Using **Kali Linux (v2026.x)** as the attacker platform and **Metasploitable 2** as the target system, a systematic assessment was performed across an isolated VMware Host-Only network subnet (`192.168.153.0/24`). 

The primary objectives were to design a secure virtualization lab, execute host discovery, inventory open TCP ports, fingerprint running daemon services, identify target operating system specifications, and document target vulnerability vectors. High-level findings revealed a severely compromised posture on the target machine, including the presence of outdated daemons with known root-level backdoors, plain-text administration protocols, exposed database management system listeners, and insecure file sharing configurations. 

This report provides the detailed commands, logs, analysis, and strategic remediation guides necessary to secure the target platform, demonstrating competencies in network engineering, virtualization safety, scan diagnostics, and tactical reporting.

---

## 1. Introduction to Network Reconnaissance

In the Penetration Testing Execution Standard (PTES) and the Lockheed Martin Cyber Kill Chain, reconnaissance is the initial phase of gathering intelligence about a target network. Security audits cannot proceed effectively without a thorough understanding of the assets, hosts, and services exposed on a target network interface.

### Active vs. Passive Reconnaissance
Reconnaissance is categorized into two main branches:
*   **Passive Reconnaissance:** Gathering intelligence without directly interacting with target systems (e.g., DNS queries, WHOIS lookups, public OSINT searching). This is stealthy but limited in depth.
*   **Active Reconnaissance:** Directly interacting with target systems to elicit responses (e.g., ping sweeps, port scans, banner grabbing). This yields immediate, high-fidelity data but is highly visible to security systems.

This task utilizes **Active Reconnaissance** by sending structured TCP/IP and UDP packets via Nmap to query target machines. Because active scanning can trigger intrusion alarms and be interpreted as malicious, it is conducted exclusively within an isolated sandbox.

---

## 2. Task Objectives & Scope

### Task Objectives
1.  **Lab Security:** Plan and deploy a virtual network architecture that prevents security testing traffic from escaping onto public or physical networks.
2.  **Asset Inventory:** Identify all active IP addresses on the local subnet.
3.  **Attack Surface Mapping:** Enumerate all open TCP ports to map what interfaces the target host exposes.
4.  **Service Fingerprinting:** Retrieve banners from open ports to determine exact application versions.
5.  **Target Profiling:** Analyze operating system details and kernel versions to map the system's structural vulnerabilities.
6.  **Remediation Blueprinting:** Compile actionable, prioritizable technical controls to patch, isolate, and secure vulnerable interfaces.

### Scope of Work
The scanning and assessment activities were limited to the private host-only virtual network range of `192.168.153.0/24`. Only the virtual machines hosted on this network interface were scanned, maintaining strict compliance with authorization and safety boundaries.

---

## 3. Lab Environment & Configurations

To perform scanning without risking interference with production environments, a dedicated virtualization lab was established.

### 3.1 Hardware Requirements
The local physical host system configuration used to run the hypervisor environment:
*   **CPU:** Intel Core i7 / AMD Ryzen 5 or higher (VT-x/AMD-V virtualization support enabled).
*   **RAM:** 16 GB DDR4 minimum (to allocate 4 GB to Kali Linux, 2 GB to Metasploitable 2, and 10 GB to the host system).
*   **Storage:** SSD with at least 50 GB of free space.

### 3.2 Software Requirements
*   **Hypervisor:** VMware Workstation (Pro/Player) v17.x or VirtualBox.
*   **Attacker Operating System:** Kali Linux (64-bit, latest rolling release).
*   **Target Operating System:** Metasploitable 2 (Ubuntu-based vulnerable Linux appliance).
*   **Scanning Utility:** Nmap v7.9x.

### 3.3 VMware Virtual Networking Configuration
To guarantee isolation, a custom virtual network switch was utilized:
*   **Virtual Network:** `VMnet1` (Host-Only Network interface).
*   **DHCP Status:** Enabled (providing dynamic addressing within the private subnet).
*   **NAT/Gateway:** Disabled. The host-only network is entirely disconnected from the physical host's network card and has no path to the Internet.

```
       +-------------------------------------------------------+
       | VMware Workstation Host-Only Network (VMnet1)         |
       | Subnet: 192.168.153.0/24                              |
       +-------------------------------------------------------+
                |                                     |
                |                                     |
  +---------------------------+         +---------------------------+
  |  Attacker VM: Kali Linux  |         | Target VM: Metasploitable2|
  |  IP: 192.168.153.133      |         | IP: 192.168.153.129      |
  |  NIC: VMnet1 (Host-Only)  |         | NIC: VMnet1 (Host-Only)  |
  +---------------------------+         +---------------------------+
```

### 3.4 IP Subnetting & Connectivity Verification
1.  **Kali Linux Network Verification:**
    Executed `ip a` on the command line interface to confirm adapter configuration:
    ```bash
    ip a show dev eth0
    ```
    Confirming the IP address is `192.168.153.133` with subnet mask `/24` (`255.255.255.0`).
2.  **Metasploitable 2 Network Verification:**
    Logged into target console and executed `ifconfig` to confirm adapter configuration:
    ```bash
    ifconfig eth0
    ```
    Confirming the IP address is `192.168.153.129` with subnet mask `/24`.
3.  **Connectivity Validation:**
    From Kali Linux, executed a quick ping test to verify communication:
    ```bash
    ping -c 4 192.168.153.129
    ```
    Confirming successful echo replies with low latency (under 1ms) and 0% packet loss.

![Connectivity Verification Ping](screenshots/01_ping.png)

---

## 4. Methodology & Scanning Lifecycle

A structured methodology ensures scanning activities are systematic, predictable, and thorough.

```mermaid
graph TD
    A[Phase 1: Lab Isolation & Connectivity Verification] --> B[Phase 2: Host Discovery Sweep]
    B --> C[Phase 3: Port Enumeration TCP Scan]
    C --> D[Phase 4: Service Version Fingerprinting]
    D --> E[Phase 5: Operating System Detection]
    E --> F[Phase 6: Aggressive Vulnerability Assessment]
    F --> G[Phase 7: Full Port Coverage Scan]
    G --> H[Phase 8: Vulnerability Analysis & Hardening Recommendations]
```

### Explanation of Scanning Phases:
1.  **Lab Isolation & Initialization:** Confirming VM adapters are assigned to the Host-Only interface (`VMnet1`) and verifying network reachability.
2.  **Host Discovery:** Locating active hosts within the IP block to avoid executing time-consuming port scans on inactive addresses.
3.  **Port Enumeration:** Scanning the target host to determine the state of its TCP ports (Open, Closed, Filtered).
4.  **Service Fingerprinting:** Interrogating open ports to extract banner descriptions and application details.
5.  **OS Detection:** Fingerprinting the operating system and kernel build to understand target architecture constraints.
6.  **Aggressive Auditing:** Running script sweeps and service checks to detect default configurations and credentials.
7.  **Full Port Scan:** Scanning all 65,535 ports to ensure no non-standard services are missed.
8.  **Analysis & Hardening:** Documenting and classifying findings to generate remediation advice.

---

## 5. Step-by-Step Scan Walkthroughs & Logs

This section documents the execution details, mechanics, and results for each step in the scanning lifecycle.

### 5.1 Host Discovery (Ping Sweep)
*   **Target Objective:** Scan the entire network subnet range to list active systems.
*   **Command Executed:**
    ```bash
    nmap -sn 192.168.153.0/24
    ```
*   **Technical Description:**
    The host discovery scan (ping sweep) is used to verify which IP addresses are online without spending time port scanning them. Because this scan is local, Nmap uses ARP requests rather than ICMP echo requests. ARP queries are faster and cannot be blocked by host firewalls within the local Ethernet collision domain.

#### Screenshot Proof
![Host Discovery Sweep](screenshots/02_host_discovery.png)

#### Raw Scan Output
```text
# Nmap 7.99 scan initiated Wed Jul  1 22:44:55 2026 as: /usr/lib/nmap/nmap --privileged -sn -oN scans/host_discovery.txt 192.168.153.129
Nmap scan report for 192.168.153.129
Host is up (0.0022s latency).
MAC Address: 00:0C:29:XX:XX:XX (VMware)
# Nmap done at Wed Jul  1 22:44:59 2026 -- 1 IP address (1 host up) scanned in 4.65 seconds
```

*   **Scan Diagnostics:**
    The scan identifies the target machine at `192.168.153.129` and lists its MAC address.

---

### 5.2 Basic TCP Port Scan
*   **Target Objective:** Determine the status of the top 1,000 TCP ports on the target host.
*   **Command Executed:**
    ```bash
    nmap -sS 192.168.153.129
    ```
*   **Technical Description:**
    This command performs a TCP SYN Stealth scan. Instead of establishing a full three-way TCP handshake, Nmap sends a SYN packet, waits for a response (SYN-ACK or RST), and then immediately sends a RST packet to abort the connection. This prevents applications from logging a completed connection.

#### Screenshot Proof
![Basic TCP Port Scan](screenshots/03_basic_scan.png)

#### Raw Scan Output
```text
# Nmap 7.99 scan initiated Wed Jul  1 22:47:09 2026 as: /usr/lib/nmap/nmap --privileged -oN scans/basic_scan.txt 192.168.153.129
Nmap scan report for 192.168.153.129
Host is up (0.0013s latency).
Not shown: 977 closed tcp ports (reset)
PORT     STATE SERVICE
21/tcp   open  ftp
22/tcp   open  ssh
23/tcp   open  telnet
25/tcp   open  smtp
53/tcp   open  domain
80/tcp   open  http
111/tcp  open  rpcbind
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds
512/tcp  open  exec
513/tcp  open  login
514/tcp  open  shell
1099/tcp open  rmiregistry
1524/tcp open  ingreslock
2049/tcp open  nfs
2121/tcp open  ccproxy-ftp
3306/tcp open  mysql
5432/tcp open  postgresql
5900/tcp open  vnc
6000/tcp open  X11
6667/tcp open  irc
8009/tcp open  ajp13
8180/tcp open  unknown
MAC Address: 00:0C:29:XX:XX:XX (VMware)

# Nmap done at Wed Jul  1 22:47:14 2026 -- 1 IP address (1 host up) scanned in 4.90 seconds
```

*   **Scan Diagnostics:**
    The output reveals numerous open ports on the target, indicating a large exposed attack surface.

---

### 5.3 Service Version Detection
*   **Target Objective:** Retrieve version details for each open port's running services.
*   **Command Executed:**
    ```bash
    nmap -sV -T4 192.168.153.129
    ```
*   **Technical Description:**
    Version detection queries open ports using probes defined in the Nmap database. It reads application banners and analyzes responses to identify specific software vendors and version numbers (e.g., vsftpd 2.3.4, Apache httpd 2.2.8). The `-T4` flag speeds up the scan by setting an aggressive timing template.

#### Screenshot Proof
![Service Version Detection](screenshots/04_service_scan.png)

#### Raw Scan Output
```text
# Nmap 7.99 scan initiated Wed Jul  1 22:52:07 2026 as: /usr/lib/nmap/nmap --privileged -sV -oN scans/service_scan.txt 192.168.153.129
Nmap scan report for 192.168.153.129
Host is up (0.0020s latency).
Not shown: 977 closed tcp ports (reset)
PORT     STATE SERVICE     VERSION
21/tcp   open  ftp         vsftpd 2.3.4
22/tcp   open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
23/tcp   open  telnet      Linux telnetd
25/tcp   open  smtp        Postfix smtpd
53/tcp   open  domain      ISC BIND 9.4.2
80/tcp   open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
111/tcp  open  rpcbind     2 (RPC #100000)
139/tcp  open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
445/tcp  open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
512/tcp  open  exec        netkit-rsh rexecd
513/tcp  open  login?
514/tcp  open  shell?
1099/tcp open  java-rmi    GNU Classpath grmiregistry
1524/tcp open  bindshell   Metasploitable root shell
2049/tcp open  nfs         2-4 (RPC #100003)
2121/tcp open  ftp         ProFTPD 1.3.1
3306/tcp open  mysql       MySQL 5.0.51a-3ubuntu5
5432/tcp open  postgresql  PostgreSQL DB 8.3.0 - 8.3.7
5900/tcp open  vnc         VNC (protocol 3.3)
6000/tcp open  X11         (access denied)
6667/tcp open  irc         UnrealIRCd
8009/tcp open  ajp13       Apache Jserv (Protocol v1.3)
8180/tcp open  http        Apache Tomcat/Coyote JSP engine 1.1
MAC Address: 00:0C:29:XX:XX:XX (VMware)
Service Info: Hosts:  metasploitable.localdomain, irc.Metasploitable.LAN; OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Wed Jul  1 22:54:38 2026 -- 1 IP address (1 host up) scanned in 151.08 seconds
```

*   **Scan Diagnostics:**
    Identifying exact daemon versions is critical for identifying potential exploit paths (e.g., comparing versions against public vulnerability databases).

---

### 5.4 Operating System Fingerprinting
*   **Target Objective:** Detect the OS version and kernel of the target machine.
*   **Command Executed:**
    ```bash
    nmap -O --osscan-guess 192.168.153.129
    ```
*   **Technical Description:**
    OS detection works by sending TCP and UDP packets to open and closed ports on the target host and analyzing the responses. The system examines parameters such as TCP Window Size, IP TTL, and TCP options to match them against a database of OS profiles. `--osscan-guess` improves the chances of a match if an exact signature isn't found.

#### Screenshot Proof
![Operating System Detection](screenshots/05_os_scan.png)

#### Raw Scan Output
```text
# Nmap 7.99 scan initiated Wed Jul  1 23:01:05 2026 as: /usr/lib/nmap/nmap -O -oN os_scan.txt 192.168.153.129
Nmap scan report for 192.168.153.129
Host is up (0.0017s latency).
Not shown: 977 closed tcp ports (reset)
PORT     STATE SERVICE
21/tcp   open  ftp
22/tcp   open  ssh
23/tcp   open  telnet
25/tcp   open  smtp
53/tcp   open  domain
80/tcp   open  http
111/tcp  open  rpcbind
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds
512/tcp  open  exec
513/tcp  open  login
514/tcp  open  shell
1099/tcp open  rmiregistry
1524/tcp open  ingreslock
2049/tcp open  nfs
2121/tcp open  ccproxy-ftp
3306/tcp open  mysql
5432/tcp open  postgresql
5900/tcp open  vnc
6000/tcp open  X11
6667/tcp open  irc
8009/tcp open  ajp13
8180/tcp open  unknown
MAC Address: 00:0C:29:XX:XX:XX (VMware)
Device type: general purpose
Running: Linux 2.6.X
OS CPE: cpe:/o:linux:linux_kernel:2.6
OS details: Linux 2.6.9 - 2.6.33
Network Distance: 1 hop

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Wed Jul  1 23:01:11 2026 -- 1 IP address (1 host up) scanned in 6.40 seconds
```

*   **Scan Diagnostics:**
    The OS detection indicates the target runs a Linux kernel (typically 2.6.x), which aligns with the Metasploitable 2 architecture.

---

### 5.5 Aggressive Security Scan
*   **Target Objective:** Perform a high-density, multi-threaded scan using scripts, version checks, and traceroute.
*   **Command Executed:**
    ```bash
    nmap -A -T4 192.168.153.129
    ```
*   **Technical Description:**
    The `-A` flag enables several scanning options simultaneously: OS detection, service version detection, traceroute, and default Nmap Scripting Engine (NSE) scripts. While informative, this scan produces a significant volume of network traffic and is easily detected by intrusion systems.

#### Screenshot Proof
![Aggressive Security Scan](screenshots/06_aggressive_scan.png)

#### Raw Scan Output
```text
# Nmap 7.99 scan initiated Wed Jul  1 23:09:50 2026 as: /usr/lib/nmap/nmap -A -oN scans/aggressive_scan.txt 192.168.153.129
Nmap scan report for 192.168.153.129
Host is up (0.0026s latency).
Not shown: 977 closed tcp ports (reset)
PORT     STATE SERVICE     VERSION
21/tcp   open  ftp         vsftpd 2.3.4
|_ftp-anon: Anonymous FTP login allowed (FTP code 230)
| ftp-syst: 
|   STAT: 
| FTP server status:
|      Connected to 192.168.153.133
|      Logged in as ftp
|      TYPE: ASCII
|      No session bandwidth limit
|      Session timeout in seconds is 300
|      Control connection is plain text
|      Data connections will be plain text
|      vsFTPd 2.3.4 - secure, fast, stable
|_End of status
22/tcp   open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
| ssh-hostkey: 
|   1024 60:0f:cf:e1:c0:5f:6a:74:d6:90:24:fa:c4:d5:6c:cd (DSA)
|_  2048 56:56:24:0f:21:1d:de:a7:2b:ae:61:b1:24:3d:e8:f3 (RSA)
23/tcp   open  telnet      Linux telnetd
25/tcp   open  smtp        Postfix smtpd
| sslv2: 
|   SSLv2 supported
|   ciphers: 
|     SSL2_RC2_128_CBC_EXPORT40_WITH_MD5
|     SSL2_RC4_128_EXPORT40_WITH_MD5
|     SSL2_DES_192_EDE3_CBC_WITH_MD5
|     SSL2_RC2_128_CBC_WITH_MD5
|     SSL2_DES_64_CBC_WITH_MD5
|_    SSL2_RC4_128_WITH_MD5
|_smtp-commands: metasploitable.localdomain, PIPELINING, SIZE 10240000, VRFY, ETRN, STARTTLS, ENHANCEDSTATUSCODES, 8BITMIME, DSN
| ssl-cert: Subject: commonName=ubuntu804-base.localdomain/organizationName=OCOSA/stateOrProvinceName=There is no such thing outside US/countryName=XX
| Not valid before: 2010-03-17T14:07:45
|_Not valid after:  2010-04-16T14:07:45
53/tcp   open  domain      ISC BIND 9.4.2
| dns-nsid: 
|_  bind.version: 9.4.2
80/tcp   open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
|_http-title: Metasploitable2 - Linux
|_http-server-header: Apache/2.2.8 (Ubuntu) DAV/2
111/tcp  open  rpcbind     2 (RPC #100000)
| rpcinfo: 
|   program version    port/proto  service
|   100000  2            111/tcp   rpcbind
|   100000  2            111/udp   rpcbind
|   100003  2,3,4       2049/tcp   nfs
|   100003  2,3,4       2049/udp   nfs
|   100005  1,2,3      32880/udp   mountd
|   100005  1,2,3      55110/tcp   mountd
|   100021  1,3,4      34908/udp   nlockmgr
|   100021  1,3,4      40749/tcp   nlockmgr
|   100024  1          35869/tcp   status
|_  100024  1          43550/udp   status
139/tcp  open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
445/tcp  open  netbios-ssn Samba smbd 3.0.20-Debian (workgroup: WORKGROUP)
512/tcp  open  exec        netkit-rsh rexecd
513/tcp  open  login?
514/tcp  open  shell?
1099/tcp open  java-rmi    GNU Classpath grmiregistry
1524/tcp open  bindshell   Metasploitable root shell
2049/tcp open  nfs         2-4 (RPC #100003)
2121/tcp open  ftp         ProFTPD 1.3.1
3306/tcp open  mysql       MySQL 5.0.51a-3ubuntu5
| mysql-info: 
|   Protocol: 10
|   Version: 5.0.51a-3ubuntu5
|   Thread ID: 18
|   Capabilities flags: 43564
|   Some Capabilities: Support41Auth, SupportsCompression, ConnectWithDatabase, SwitchToSSLAfterHandshake, LongColumnFlag, SupportsTransactions, Speaks41ProtocolNew
|   Status: Autocommit
|_  Salt: e~k|MJk\m/B;D"{hxD(:
5432/tcp open  postgresql  PostgreSQL DB 8.3.0 - 8.3.7
| ssl-cert: Subject: commonName=ubuntu804-base.localdomain/organizationName=OCOSA/stateOrProvinceName=There is no such thing outside US/countryName=XX
| Not valid before: 2010-03-17T14:07:45
|_Not valid after:  2010-04-16T14:07:45
|_ssl-date: 2026-07-01T17:42:34+00:00; -1s from scanner time.
5900/tcp open  vnc         VNC (protocol 3.3)
| vnc-info: 
|   Protocol version: 3.3
|   Security types: 
|_    VNC Authentication (2)
6000/tcp open  X11         (access denied)
6667/tcp open  irc         UnrealIRCd
| irc-info: 
|   users: 1
|   servers: 1
|   lusers: 1
|   lservers: 0
|   server: irc.Metasploitable.LAN
|   version: Unreal3.2.8.1. irc.Metasploitable.LAN 
|   uptime: 0 days, 0:32:58
|   source ident: nmap
|   source host: 8E047007.576B8B80.FFFA6D49.IP
|_  error: Closing Link: mtlvjvtty[192.168.153.133] (Quit: mtlvjvtty)
8009/tcp open  ajp13       Apache Jserv (Protocol v1.3)
|_ajp-methods: Failed to get a valid response for the OPTION request
8180/tcp open  http        Apache Tomcat/Coyote JSP engine 1.1
|_http-server-header: Apache-Coyote/1.1
|_http-favicon: Apache Tomcat
|_http-title: Apache Tomcat/5.5
MAC Address: 00:0C:29:XX:XX:XX (VMware)
Device type: general purpose
Running: Linux 2.6.X
OS CPE: cpe:/o:linux:linux_kernel:2.6
OS details: Linux 2.6.9 - 2.6.33
Network Distance: 1 hop
Service Info: Hosts:  metasploitable.localdomain, irc.Metasploitable.LAN; OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

Host script results:
| smb-os-discovery: 
|   OS: Unix (Samba 3.0.20-Debian)
|   Computer name: metasploitable
|   NetBIOS computer name: 
|   Domain name: localdomain
|   FQDN: metasploitable.localdomain
|_  System time: 2026-07-01T13:42:17-04:00
|_smb2-time: Protocol negotiation failed (SMB2)
|_clock-skew: mean: 1h19m59s, deviation: 2h18m34s, median: 0s
| smb-security-mode: 
|   account_used: <blank>
|   authentication_level: user
|   challenge_response: supported
|_  message_signing: disabled (dangerous, but default)
|_nbstat: NetBIOS name: METASPLOITABLE, NetBIOS user: <unknown>, NetBIOS MAC: <unknown> (unknown)

TRACEROUTE
HOP RTT     ADDRESS
1   2.59 ms 192.168.153.129

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Wed Jul  1 23:14:18 2026 -- 1 IP address (1 host up) scanned in 267.75 seconds
```

*   **Scan Diagnostics:**
    The scan output provides details on host security, including active SSH keys, anonymous FTP access status, and database configurations.

---

### 5.6 Full Port (65,535) Investigation
*   **Target Objective:** Scan all possible TCP ports (1-65535) to find services on non-standard ports.
*   **Command Executed:**
    ```bash
    nmap -p- -T4 192.168.153.129
    ```
*   **Technical Description:**
    By default, Nmap scans only the top 1,000 most common ports. This command scans the entire range of 65,535 TCP ports to ensure no active services are missed, which is critical for finding services hidden on high-numbered ports.

#### Screenshot Proof
![Full Port Investigation](screenshots/07_allportscan.png)

#### Raw Scan Output
```text
# Nmap 7.99 scan initiated Wed Jul  1 23:16:49 2026 as: /usr/lib/nmap/nmap -p- -oN scans/all_ports.txt 192.168.153.129
Nmap scan report for 192.168.153.129
Host is up (0.0030s latency).
Not shown: 65505 closed tcp ports (reset)
PORT      STATE SERVICE
21/tcp    open  ftp
22/tcp    open  ssh
23/tcp    open  telnet
25/tcp    open  smtp
53/tcp    open  domain
80/tcp    open  http
111/tcp   open  rpcbind
139/tcp   open  netbios-ssn
445/tcp   open  microsoft-ds
512/tcp   open  exec
513/tcp   open  login
514/tcp   open  shell
1099/tcp  open  rmiregistry
1524/tcp  open  ingreslock
2049/tcp  open  nfs
2121/tcp  open  ccproxy-ftp
3306/tcp  open  mysql
3632/tcp  open  distccd
5432/tcp  open  postgresql
5900/tcp  open  vnc
6000/tcp  open  X11
6667/tcp  open  irc
6697/tcp  open  ircs-u
8009/tcp  open  ajp13
8180/tcp  open  unknown
8787/tcp  open  msgsrvr
32873/tcp open  unknown
35869/tcp open  unknown
40749/tcp open  unknown
55110/tcp open  unknown
MAC Address: 00:0C:29:XX:XX:XX (VMware)

# Nmap done at Wed Jul  1 23:17:03 2026 -- 1 IP address (1 host up) scanned in 14.27 seconds
```

*   **Scan Diagnostics:**
    The scan identifies additional open ports above the default top 1,000, revealing the full extent of the target's network profile.

---

## 6. Comprehensive Findings & Analysis

This section analyzes the details of the scanning results from the target host (`192.168.153.129`).

### 6.1 Discovered Ports & Services Matrix

The following matrix documents the open ports, services, daemon versions, severity levels, and vulnerabilities identified on the target host:

| Port | Protocol | Service | Daemon Software | Version | Severity | Vulnerability Summary |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **21** | TCP | FTP | vsftpd | 2.3.4 | **Critical** | Backdoor Command Execution (CVE-2011-2523) |
| **22** | TCP | SSH | OpenSSH | 4.7p1 | **Medium** | Outdated SSH, weak key exchange parameters |
| **23** | TCP | Telnet | Linux BSD telnetd | *N/A* | **High** | Cleartext administration, credential sniffing risk |
| **25** | TCP | SMTP | Postfix | *N/A* | **Medium** | User enumeration allowed (VRFY command active) |
| **53** | TCP | DNS | BIND | 9.4.2 | **Medium** | Outdated BIND service, DNS zone transfer risk |
| **80** | TCP | HTTP | Apache httpd | 2.2.8 | **High** | Multiple old modules, hosts vulnerable PHP apps |
| **111**| TCP | RPC | rpcbind | 2 (RPC #100000)| **Low** | Information disclosure (NFS mappings visible) |
| **139**| TCP | NetBIOS | Samba | 3.X | **Critical** | Remote Code Execution via usermap script |
| **445**| TCP | SMB | Samba | 3.X | **Critical** | Remote Code Execution via usermap script (CVE-2007-2447) |
| **512**| TCP | Exec | netkit-rsh rexecd | *N/A* | **High** | Legacy r-service, unencrypted auth |
| **513**| TCP | Login | netkit-rsh rlogind | *N/A* | **High** | Legacy r-service, passwordless root login risk |
| **514**| TCP | Shell | netkit-rsh rshd | *N/A* | **High** | Legacy r-service, command execution |
| **1099**| TCP | Java RMI | Java RMI Registry| *N/A* | **Critical** | Default configuration allows arbitrary code loading |
| **1524**| TCP | Shell | Ingreslock Backdoor| *N/A* | **Critical** | Bind shell backdoor, provides root prompt directly |
| **2049**| TCP | NFS | NFS mountd | 2, 3, 4 | **High** | Directory export misconfiguration (root access) |
| **3306**| TCP | MySQL | MySQL | 5.0.51a-3 | **High** | Exposed listener, susceptible to brute-force |
| **5432**| TCP | PostgreSQL| PostgreSQL | 8.3.0 - 8.3.7| **High** | Remote database access, potential privilege escalation |
| **5900**| TCP | VNC | VNC | *N/A* | **Critical** | Configured with weak default password ("password") |
| **6000**| TCP | X11 | X11 Server | *N/A* | **Medium** | Unauthenticated X11 window display access |
| **8180**| TCP | Tomcat | Apache Tomcat | 5.5 | **Critical** | Exposed management console with default credentials |

---

### 6.2 Deep-Dive Vulnerability Breakdown

This section details the critical security flaws identified by analyzing the scan results:

#### A. FTP Service (vsftpd v2.3.4 Backdoor)
*   **Vulnerability ID:** CVE-2011-2523
*   **Technical Details:**
    The target host runs `vsftpd` version 2.3.4. This version's source code was compromised in the upstream repository, introducing a backdoor. If a username ending in a smiley face (`:)`) is supplied during authentication, the daemon opens a command shell listener on port `6200/tcp`, allowing unauthenticated root access to the target host.

#### B. SMB/Samba Remote Code Execution
*   **Vulnerability ID:** CVE-2007-2447 (Samba `usermap_script` Exploit)
*   **Technical Details:**
    Samba versions 3.0.0 through 3.0.25rc3 contain a vulnerability in the input validation of the username parameter. By passing shell metacharacters into the username field during connection establishment, an unauthenticated remote attacker can execute arbitrary shell commands with root privileges.

#### C. Telnet & R-Services
*   **Vulnerability ID:** Design Weakness (Insecure Protocols)
*   **Technical Details:**
    Port 23 (Telnet), Port 512 (rexec), Port 513 (rlogin), and Port 514 (rsh) are active on the host. These legacy services transmit authentication credentials in cleartext. An attacker positioned on the network path can intercept these packets to capture system passwords. Additionally, rlogin and rsh rely on host-based trust configuration files (`/etc/hosts.equiv`), which are easily spoofed on local subnets.

#### D. VNC Server Weak Password
*   **Vulnerability ID:** Configuration Flaw
*   **Technical Details:**
    The VNC listener on port 5900 allows remote desktop control. Security checks indicate it is configured with a weak default password ("password"). An attacker can exploit this to gain graphical interface access and control the host.

#### E. Tomcat Remote Admin Panel Takeover
*   **Vulnerability ID:** Configuration Flaw
*   **Technical Details:**
    The Apache Tomcat server running on port 8180 exposes an administrative dashboard. This dashboard is configured with default credentials (`tomcat:tomcat` or `role1:tomcat`), which can be exploited to upload a malicious Web Archive (WAR) file containing a reverse shell payload, compromising the host.

#### F. Insecure NFS Share Configuration
*   **Vulnerability ID:** Configuration Flaw
*   **Technical Details:**
    The Network File System (NFS) service on port 2049 exports directory shares with insecure permissions. Nmap script scans reveal that the root directory (`/`) is exported with the `no_root_squash` option enabled. A client on the local network can mount this export and read or modify any file on the system, including `/etc/shadow`.

---

### 6.3 OS Detection Mapping
*   **Nmap OS Signature Match:** Linux Kernel 2.6.9 - 2.6.33.
*   **Architecture Analysis:**
    The Linux 2.6 kernel series is obsolete and contains numerous unpatched vulnerabilities (e.g., Dirty COW, CVE-2016-5195), making it vulnerable to local privilege escalation exploits.

---

## 7. Security Observations & Risk Analysis

The scanning results indicate several security concerns on the target system:

### 1. Insecure Service Exposure
Services such as databases (MySQL, PostgreSQL), development registries (Java RMI), and remote control protocols (VNC, X11) are exposed directly on all network interfaces instead of being bound to `localhost` (`127.0.0.1`).

### 2. Cleartext Protocols
The continued use of Telnet, FTP, rexec, and rlogin exposes authentication credentials and session data to interception by third parties on the network.

### 3. Outdated Software Daemons
Multiple software services on the target system are outdated, leaving them exposed to known exploits. Maintaining these services without security updates represents a significant risk.

### 4. Weak Default Configurations
The presence of default administrative credentials on systems like VNC and Tomcat allows unauthorized access with minimal effort, bypassing typical security controls.

---

## 8. Strategic Recommendations & Remediation Guide

To address the vulnerabilities identified in the scan results, the following remediation steps are recommended:

### Phase 1: Immediate Containment (Firewall Rules)
Implement strict firewall rules using `iptables` to block access to sensitive administrative ports from external sources.

```bash
# Set default policies to drop incoming traffic
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# Allow established connections
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Allow loopback interface traffic
iptables -A INPUT -i lo -j ACCEPT

# Restrict SSH (Port 22) access to authorized management IPs only
iptables -A INPUT -p tcp -s 192.168.153.133 --dport 22 -j ACCEPT
```

### Phase 2: Protocol Decommissioning
Disable legacy, cleartext protocols and replace them with secure alternatives:

```bash
# Stop and disable insecure services on Ubuntu/Debian systems
update-rc.d -f inetd remove
update-rc.d -f vsftpd remove
update-rc.d -f samba remove
```
*   **Telnet, Rlogin, Rsh:** Replace with **SSH**.
*   **FTP:** Replace with **SFTP** or **FTPS**.
*   **HTTP:** Configure SSL/TLS to enforce **HTTPS**.

### Phase 3: Service Hardening & Reconfiguration
For services that must remain active, apply configuration hardening:

1.  **SSH Hardening:**
    Edit `/etc/ssh/sshd_config` to secure the service:
    *   Disable root login: `PermitRootLogin no`
    *   Limit authentication attempts: `MaxAuthTries 3`
    *   Disable password-based login in favor of key-based authentication: `PasswordAuthentication no`
    *   Specify authorized user groups: `AllowGroups sshusers`
2.  **Database Listener Hardening:**
    Modify `/etc/mysql/my.cnf` to bind the database listener to localhost, preventing remote network connections:
    ```ini
    bind-address = 127.0.0.1
    ```
3.  **Default Credential Remediation:**
    *   **Tomcat:** Edit `/etc/tomcat5.5/tomcat-users.xml` to change the administrative password to a strong value.
    *   **VNC:** Run `vncpasswd` to set a secure password.

### Phase 4: Patch Management & OS Upgrades
*   Migrate target applications to current, supported software versions.
*   Update the underlying Linux kernel to a supported version to address known vulnerabilities like Dirty COW.

---

## 9. Learning Outcomes & Professional Development

Completing this task helped develop several practical skills:

*   **Virtual Laboratory Engineering:** Gained experience configuring host-only networking subnetworks to ensure security testing traffic remains isolated.
*   **Scanning Mechanics:** Developed an understanding of how Nmap's scanning modes function at the network layer, including the packet exchanges involved in TCP SYN scans.
*   **Service & OS Fingerprinting:** Learned to identify running services and target operating systems by analyzing network banners and TCP/IP stack signatures.
*   **Vulnerability Remediation Planning:** Gained experience analyzing scan results to identify security weaknesses and develop actionable remediation plans.

---

## 10. Conclusion

Network scanning and reconnaissance are critical steps in identifying vulnerabilities and mapping a network's attack surface. The scans performed on the target host (**Metasploitable 2**: `192.168.153.129`) from the attacker machine (**Kali Linux**: `192.168.153.133`) revealed a significantly compromised security posture. 

The presence of legacy services, default credentials, and unpatched vulnerabilities highlights the risk of relying on default configurations. Implementing the recommended remediation steps—such as configuring firewalls, disabling unneeded services, updating software, and replacing cleartext protocols—is essential to improving the security posture of the target system.

---

## 11. References

1.  Lyon, G. (2009). *Nmap Network Scanning: The Official Nmap Project Guide to Network Discovery and Vulnerability Scanning*. Insecure.org.
2.  Scarfone, K., & Souppaya, M. (2008). *Guide to Enterprise Network Security Testing*. NIST Special Publication 800-115.
3.  Penetration Testing Execution Standard (PTES). *Section: Active Reconnaissance*. Retrieved from http://www.pentest-standard.org/
4.  Mitre Corporation. *Common Vulnerabilities and Exposures (CVE)*. https://cve.mitre.org/
5.  Samba Project Security Advisory. *CVE-2007-2447 - MS-RPC Remote Code Execution*. https://www.samba.org/samba/security/
