# Nmap Command Reference Guide
---

This document provides a technical reference for the Nmap (Network Mapper) command-line interface commands used during the **Network Scanning & Reconnaissance** internship task.

Nmap is an open-source tool used for network discovery, security auditing, and vulnerability assessment. Each scan command below was executed from the Attacker Machine (**Kali Linux**: `192.168.153.133`) against the Target Machine (**Metasploitable 2**: `192.168.153.129`) or the subnet (**Host-Only Network**: `192.168.153.0/24`).

---

## Command Matrix Summary

| Scan Type | Nmap Command Syntax | Under-the-Hood Network Packets | Purpose |
| :--- | :--- | :--- | :--- |
| **Host Discovery** | `nmap -sn 192.168.153.0/24` | ARP Requests & ICMP Echo | Identify active hosts on the subnet |
| **Basic TCP Scan** | `nmap -sS 192.168.153.129` | TCP SYN (Stealth / Half-open) | Determine state of top 1,000 TCP ports |
| **Service Version Detection** | `nmap -sV -T4 192.168.153.129` | TCP Handshake + Banner Grabbing | Identify application names and version numbers |
| **OS Detection** | `nmap -O --osscan-guess 192.168.153.129` | TCP/UDP Stack Fingerprinting | Analyze TCP window size, TTL, and DF bits |
| **Aggressive Scan** | `nmap -A -T4 192.168.153.129` | SYN + Version + OS + Traceroute + NSE | Broad recon (OS, Services, Scripts, Traceroute) |
| **Full Port Scan** | `nmap -p- -T4 192.168.153.129` | TCP SYN on all 65,535 ports | Scan every possible port for hidden services |

---

## Detailed Command Explanations

### 1. Host Discovery (Ping Sweep)
This scan is designed to locate active devices within a target IP block without conducting port scans, reducing noise and network traffic.

*   **Syntax:**
    ```bash
    nmap -sn 192.168.153.0/24 -oN scans/host_discovery.txt
    ```
*   **Purpose:** To map out the subnet range `192.168.153.0/24` and discover which IP addresses are active and responding.
*   **Flag Breakdown:**
    *   `-sn`: Disable port scanning (historically known as `-sP`). Instructs Nmap to perform host discovery only.
    *   `192.168.153.0/24`: The target range in CIDR notation (256 IP addresses).
    *   `-oN scans/host_discovery.txt`: Saves the output in normal (readable) format to the specified text file.
*   **Under the Hood (Mechanics):**
    *   When scanning a local ethernet network (as is the case here with the VMware Host-Only subnet), Nmap uses **ARP requests** rather than ICMP, because ARP is faster and cannot be blocked by host firewalls within the same subnet.
    *   For external/non-local networks, Nmap sends an ICMP Echo Request, a TCP SYN packet to port 443, a TCP ACK packet to port 80, and an ICMP Timestamp Request.
*   **Expected Output Description:**
    Nmap lists all IP addresses that responded, along with their MAC addresses and associated network card vendor names (e.g., "VMware" or "Intel").
    ```text
    Nmap scan report for 192.168.153.129
    Host is up (0.00035s latency).
    MAC Address: 00:0C:29:XX:XX:XX (VMware)
    ```
*   **Practical Use:** Executed at the very beginning of a penetration test or audit to narrow down the target scope, avoiding wasted time scanning inactive IP addresses.

---

### 2. Basic TCP Port Scan (Stealth SYN Scan)
The standard and most popular scanning method. It is fast, scanning thousands of ports per second on a fast network, and relatively unobtrusive.

*   **Syntax:**
    ```bash
    nmap -sS 192.168.153.129 -oN scans/basic_tcp_scan.txt
    ```
*   **Purpose:** To scan the default top 1,000 TCP ports on the target host to determine if they are Open, Closed, or Filtered.
*   **Flag Breakdown:**
    *   `-sS`: Performs a TCP SYN (Stealth / Half-Open) scan.
    *   `192.168.153.129`: The target IP address.
    *   `-oN scans/basic_tcp_scan.txt`: Redirects output to a file in the `scans/` directory.
*   **Under the Hood (Mechanics):**
    1.  The attacker sends a **TCP SYN** packet to a specific port on the target.
    2.  If the port is **open**, the target responds with a **SYN-ACK** packet.
    3.  The attacker immediately responds with a **RST (Reset)** packet to tear down the connection before a full three-way handshake is completed. This prevents the target application from logging the connection attempt.
    4.  If the port is **closed**, the target responds with a **RST** packet.
    5.  If the port is **filtered**, the target's firewall drops the packet (no response is returned, or an ICMP unreachable error is sent).
*   **Expected Output Description:**
    A list of open ports, their transport protocol (TCP), the service associated with them, and their state.
    ```text
    PORT     STATE SERVICE
    21/tcp   open  ftp
    22/tcp   open  ssh
    23/tcp   open  telnet
    80/tcp   open  http
    ```
*   **Practical Use:** Ideal for gathering a quick list of open ports on target hosts. Because it doesn't establish a full connection, it avoids triggering simple application-level logs.

---

### 3. Service Version Detection
Port scanning alone only tells us what services are registered to run on specific ports (e.g. port 80 = HTTP). Version detection determines what application is *actually* running on those ports.

*   **Syntax:**
    ```bash
    nmap -sV -T4 192.168.153.129 -oN scans/service_version_detection.txt
    ```
*   **Purpose:** To query open ports on the target host and extract service banner information to identify specific software versions.
*   **Flag Breakdown:**
    *   `-sV`: Enables service version detection.
    *   `-T4`: Set the Nmap timing template to "Aggressive" (speeds up scanning; scale ranges from `-T0` to `-T5`).
    *   `192.168.153.129`: The target IP address.
*   **Under the Hood (Mechanics):**
    Nmap connects to open ports and listens for initial welcome messages (banners). If the service is silent, Nmap sends custom probes defined in its `nmap-service-probes` database and compares the response signatures to match specific application versions.
*   **Expected Output Description:**
    An expanded output table showing the service version numbers.
    ```text
    PORT     STATE SERVICE VERSION
    21/tcp   open  ftp     vsftpd 2.3.4
    22/tcp   open  ssh     OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
    80/tcp   open  http    Apache httpd 2.2.8 ((Ubuntu) DAV/2)
    ```
*   **Practical Use:** Crucial for vulnerability assessment. Identifying the exact service version (e.g., `vsftpd 2.3.4`) allows security researchers to cross-reference known CVE public databases for exploitable security flaws.

---

### 4. Operating System Detection
Identifies the operating system and hardware characteristics of the target machine.

*   **Syntax:**
    ```bash
    nmap -O --osscan-guess 192.168.153.129 -oN scans/os_detection.txt
    ```
*   **Purpose:** To discover the exact operating system and kernel version running on the target.
*   **Flag Breakdown:**
    *   `-O`: Enables operating system detection.
    *   `--osscan-guess`: Instructs Nmap to guess the OS matches more aggressively if it cannot find an exact match in its signature database.
*   **Under the Hood (Mechanics):**
    Nmap sends a series of TCP and UDP packets to open and closed ports on the target. It analyzes details in the responses, such as:
    *   TCP Window Size
    *   IP Time-To-Live (TTL) values
    *   Don't Fragment (DF) bit configuration
    *   TCP Options order and values
    These parameters vary by OS kernel implementation, forming a fingerprint that Nmap compares against its database of thousands of OS signatures.
*   **Expected Output Description:**
    Details of OS matches, accuracy percentages, device types, and network distance.
    ```text
    Device type: general purpose
    Running: Linux 2.6.X
    OS CPE: cpe:/o:linux:linux_kernel:2.6
    OS details: Linux 2.6.9 - 2.6.33
    Network Distance: 1 hop
    ```
*   **Practical Use:** Enables attackers and defenders to tailor exploits or hardening strategies. For example, knowing a target runs Linux rather than Windows changes the exploitation payload strategy.

---

### 5. Aggressive Scan
An all-in-one command designed to perform comprehensive reconnaissance against a target.

*   **Syntax:**
    ```bash
    nmap -A -T4 192.168.153.129 -oN scans/aggressive_scan.txt
    ```
*   **Purpose:** To run service version detection, OS detection, Nmap Scripting Engine (NSE) basic scripts, and traceroute in a single command.
*   **Flag Breakdown:**
    *   `-A`: Activates aggressive scan options: OS detection (`-O`), version scanning (`-sV`), script scanning (`-sC`), and traceroute.
    *   `-T4`: Speeds up execution by adjusting timeout and parallel probe values.
*   **Under the Hood (Mechanics):**
    Combines the mechanics of SYN port scanning, version detection, and OS fingerprinting. Additionally, it executes the default suite of NSE scripts (which query services for basic details like SMB shares, HTTP directory structures, and SSL certificates) and runs an IP hops traceroute.
*   **Expected Output Description:**
    A very large, highly detailed log file. It contains service versions, OS details, default NSE script execution results (such as SSL keys, HTTP headers, SMB security modes), and route path details.
    ```text
    PORT   STATE SERVICE VERSION
    21/tcp open  ftp     vsftpd 2.3.4
    |_ftp-anon: Anonymous FTP login allowed (FTP code 230)
    | ftp-syst: 
    |_  SYST: UNIX Type: L8
    ```
*   **Practical Use:** Used when time is limited and the auditor wants a high-density footprint of the target's attack surface in one go. *Note: This scan is highly noisy and will easily trigger intrusion detection systems (IDS/IPS).*

---

### 6. Full Port Scan (All Ports)
Standard scans check only the top 1,000 most common ports. System administrators sometimes bind sensitive or custom interfaces to high, obscure port numbers to practice "security through obscurity."

*   **Syntax:**
    ```bash
    nmap -p- -T4 192.168.153.129 -oN scans/full_port_scan.txt
    ```
*   **Purpose:** To scan all 65,535 possible TCP ports to ensure no services are missed.
*   **Flag Breakdown:**
    *   `-p-`: Specifies that Nmap should scan all ports from 1 through 65535.
    *   `-T4`: Uses aggressive timing to ensure the scan of all 65,535 ports completes in a reasonable amount of time.
*   **Under the Hood (Mechanics):**
    Loops through the TCP SYN sequence for all 65,535 possible port destinations. Without the `-T4` or `-T5` timing flags, scanning all ports can take hours; with `-T4`, it completes in minutes on a local subnet.
*   **Expected Output Description:**
    Identical format to the basic TCP scan, but includes additional high-numbered ports that are open (e.g., port `8180`, `5432`, or custom ports).
    ```text
    PORT     STATE SERVICE
    ...
    8180/tcp open  unknown
    ```
*   **Practical Use:** Executed to ensure absolute coverage of the target's attack surface. If an administrator is running an alternative SSH daemon on port `2222` or a database on `60000`, this scan will expose it.

---

## Recommended Scanner Safety and Optimization Flags

When performing scans, professional cybersecurity engineers utilize adjustments to balance speed and stealth:

| Flag | Meaning | Use Case |
| :--- | :--- | :--- |
| `--max-rate <number>` | Caps packets sent per second | Avoids overwhelming networks/routers |
| `-p <ports>` | Specifies target ports (e.g., `-p 80,443`) | Scans only selected target services |
| `--script=<category>` | Runs specific Nmap NSE script categories | Executes targeted vulnerability tests (e.g., `--script=vuln`) |
| `-Pn` | Skips host discovery check (assumes host is online) | Avoids blocking if target blocks ICMP |
