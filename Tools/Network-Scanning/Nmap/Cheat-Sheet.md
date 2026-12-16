
<div align="center">

# Nmap Cheat Sheet

### Quick Command Reference for Network Scanning & Reconnaissance

[![Tool](https://img.shields.io/badge/Tool-Nmap-2E8B57?style=flat-square)](https://nmap.org/)
[![Category](https://img.shields.io/badge/Category-Network_Scanning-blue?style=flat-square)](https://nmap.org/book/man.html)
[![Reference](https://img.shields.io/badge/Type-Quick_Reference-orange?style=flat-square)](https://nmap.org/)

**Learn. Practice. Document.**

</div>

---

## Table of Contents

- [1. Basic Syntax](#1-basic-syntax)
- [2. Target Specification](#2-target-specification)
- [3. Port Specification](#3-port-specification)
- [4. Host Discovery](#4-host-discovery)
- [5. Scan Types](#5-scan-types)
- [6. Service and OS Detection](#6-service-and-os-detection)
- [7. NSE Scripts](#7-nse-scripts)
- [8. Port States](#8-port-states)
- [9. Timing and Performance](#9-timing-and-performance)
- [10. Output and Reporting](#10-output-and-reporting)
- [11. Useful Combined Commands](#11-useful-combined-commands)
- [12. Common Ports](#12-common-ports)
- [13. Important Reminders](#13-important-reminders)
- [14. Official References](#14-official-references)

---

# 1. Basic Syntax

```bash
nmap [Scan Type] [Options] <target>
```

Examples:

```bash
nmap 192.168.1.10
nmap scanme.nmap.org
sudo nmap -sS 192.168.1.10
```

**Privilege note:** On Linux, raw-packet scanning generally requires root privileges. Without sufficient privileges, Nmap commonly uses TCP Connect Scan.

---

# 2. Target Specification

| Command | Description |
|---|---|
| `nmap 192.168.1.10` | Scan one IP address. |
| `nmap 192.168.1.1 192.168.1.10` | Scan multiple IP addresses. |
| `nmap 192.168.1.1-50` | Scan an IP address range. |
| `nmap 192.168.1.0/24` | Scan an entire subnet. |
| `nmap scanme.nmap.org` | Scan a hostname. |
| `nmap -iL targets.txt` | Read targets from a file. |
| `nmap --exclude 192.168.1.10 192.168.1.0/24` | Exclude a target from a scan. |

---

# 3. Port Specification

| Option | Description |
|---|---|
| `-p 80` | Scan port 80. |
| `-p 22,80,443` | Scan selected ports. |
| `-p 1-1000` | Scan ports 1–1000. |
| `-p-` | Scan TCP ports 1–65535. |
| `-p 0` | Scan port 0 explicitly. |
| `--top-ports 100` | Scan the 100 most common ports. |
| `-F` | Fast scan using fewer common ports. |
| `-p U:53,161,T:22,80,443` | Scan selected UDP and TCP ports. |

Examples:

```bash
nmap -p 80 192.168.1.10

nmap -p 22,80,443 192.168.1.10

nmap -p 1-1000 192.168.1.10

sudo nmap -p- 192.168.1.10

sudo nmap -sU --top-ports 50 192.168.1.10
```

**Remember:** TCP and UDP use separate port-number spaces. Use the appropriate scan type when scanning each protocol.

---

# 4. Host Discovery

| Option | Description |
|---|---|
| `-sn` | Host discovery only; disables port scanning. |
| `-Pn` | Skip host discovery and treat targets as online. |
| `-n` | Disable DNS resolution. |
| `-PS` | TCP SYN discovery probes. |
| `-PA` | TCP ACK discovery probes. |
| `-PU` | UDP discovery probes. |
| `-PR` | ARP discovery on local Ethernet networks. |

### Common Examples

**Ping Sweep:**

```bash
nmap -sn 192.168.1.0/24
```

**Skip Host Discovery:**

```bash
nmap -Pn 192.168.1.10
```

**Disable DNS Resolution:**

```bash
nmap -n 192.168.1.10
```

**ARP Discovery:**

```bash
sudo nmap -PR -sn 192.168.1.0/24
```

---

# 5. Scan Types

| Scan Type | Flag | Description |
|---|---|---|
| TCP SYN Scan | `-sS` | Half-open TCP scan. |
| TCP Connect Scan | `-sT` | Completes the TCP handshake. |
| UDP Scan | `-sU` | Scans UDP ports. |
| NULL Scan | `-sN` | Sends TCP packets without flags. |
| FIN Scan | `-sF` | Sends TCP packets with FIN set. |
| Xmas Scan | `-sX` | Sends TCP packets with FIN, PSH, and URG set. |
| ACK Scan | `-sA` | Helps map firewall filtering rules. |

### Examples

```bash
sudo nmap -sS 192.168.1.10

nmap -sT 192.168.1.10

sudo nmap -sU 192.168.1.10

sudo nmap -sN 192.168.1.10

sudo nmap -sF 192.168.1.10

sudo nmap -sX 192.168.1.10

sudo nmap -sA 192.168.1.10
```

### Important Scan Behaviour

| Scan | Open Port | Closed Port |
|---|---|---|
| SYN | SYN-ACK | RST |
| Connect | Successful connection | Connection refused, typically RST |
| UDP | UDP response, if provided | ICMP Type 3, Code 3 |
| NULL | No response: `open\|filtered` | RST |
| FIN | No response: `open\|filtered` | RST |
| Xmas | No response: `open\|filtered` | RST |
| ACK | `unfiltered` if responsive | `unfiltered` if responsive |

**Note:** NULL, FIN, and Xmas scan interpretations depend on target TCP-stack behaviour. They cannot reliably distinguish open ports from silently filtered ports.

---

# 6. Service and OS Detection

| Option | Description |
|---|---|
| `-sV` | Detect service names and versions. |
| `-O` | Attempt operating system detection. |
| `-sC` | Execute default NSE scripts. |
| `-A` | Enable OS detection, version detection, default scripts, and traceroute. |
| `--reason` | Display why Nmap assigned a port state. |
| `--open` | Show only open or potentially open ports. |
| `-v` | Increase output verbosity. |
| `-vv` | Increase verbosity further. |

### Examples

**Service and Version Detection:**

```bash
nmap -sV 192.168.1.10
```

**Operating System Detection:**

```bash
sudo nmap -O 192.168.1.10
```

**Default NSE Scripts:**

```bash
nmap -sC 192.168.1.10
```

**Aggressive Detection:**

```bash
sudo nmap -A 192.168.1.10
```

**Combined Service Enumeration:**

```bash
sudo nmap -sC -sV -O -p 22,80,443 192.168.1.10
```

**Show Port-State Reasons:**

```bash
nmap --reason 192.168.1.10
```

---

# 7. NSE Scripts

Nmap Scripting Engine (NSE) extends Nmap's capabilities using Lua scripts.

### Essential Options

| Option | Description |
|---|---|
| `-sC` | Run default NSE scripts. |
| `--script <name>` | Execute a specific script. |
| `--script <category>` | Execute scripts from a category. |
| `--script-args <args>` | Supply script arguments. |
| `--script-help <name>` | Display script documentation. |
| `--script-updatedb` | Update the local script database. |

### Useful NSE Categories

| Category | Purpose |
|---|---|
| `default` | Scripts selected for default scans. |
| `discovery` | Information gathering and enumeration. |
| `safe` | Scripts classified as unlikely to crash services or consume significant resources. |
| `auth` | Authentication-related checks. |
| `brute` | Authentication brute-force testing. |
| `vuln` | Vulnerability checks. |
| `intrusive` | Scripts with potentially disruptive behaviour. |
| `exploit` | Exploitation-related scripts. |

### Useful Scripts

**FTP Anonymous Login:**

```bash
nmap -p 21 --script ftp-anon <target>
```

**SMB OS Discovery:**

```bash
nmap -p 139,445 --script smb-os-discovery <target>
```

**Vulnerability Checks:**

```bash
nmap --script vuln <authorized-target>
```

**Run a Specific Script with Arguments:**

```bash
nmap -p 21 --script ftp-anon --script-args ftp-anon.maxlist=50 <target>
```

**Important:** NSE scripts are not sandboxed. Review their behaviour and potential impact before execution.

---

# 8. Port States

| State | Meaning |
|---|---|
| `open` | A service is accepting connections or responding to suitable probes. |
| `closed` | The host responds, but no service is listening. |
| `filtered` | Filtering prevents Nmap from determining whether the port is open or closed. |
| `unfiltered` | The port responds, but its open/closed state is unknown. |
| `open\|filtered` | Nmap cannot distinguish between an open port and a filtered port. |
| `closed\|filtered` | Nmap cannot distinguish between a closed port and a filtered port. |

### Quick Interpretation

- `SYN-ACK` → Usually indicates an open TCP port during a SYN scan.
- `RST` → Usually indicates a closed TCP port.
- `ICMP Port Unreachable` → Usually indicates a closed UDP port.
- `No response` → May indicate filtering or an open/filtered state, depending on scan type.

---

# 9. Timing and Performance

| Option | Timing Template | Behaviour |
|---|---|---|
| `-T0` | Paranoid | Extremely slow. |
| `-T1` | Sneaky | Very slow. |
| `-T2` | Polite | Reduced network impact. |
| `-T3` | Normal | Default timing. |
| `-T4` | Aggressive | Faster scanning on reliable networks. |
| `-T5` | Insane | Very aggressive; may reduce accuracy. |

Example:

```bash
nmap -T4 192.168.1.10
```

### Additional Performance Options

| Option | Description |
|---|---|
| `--min-rate <N>` | Set a desired minimum packet transmission rate. |
| `--max-rate <N>` | Limit the maximum packet transmission rate. |
| `--host-timeout <time>` | Stop scanning a host after the specified duration. |

Example:

```bash
nmap --max-rate 500 192.168.1.10
```

Use timing options carefully. Faster does not always mean more accurate.

---

# 10. Output and Reporting

| Option | Output Format | Description |
|---|---|---|
| `-oN <file>` | Normal | Human-readable output. |
| `-oX <file>` | XML | Structured output. |
| `-oG <file>` | Grepable | Legacy text-oriented output. |
| `-oA <name>` | All major formats | Saves normal, XML, and grepable output. |

### Examples

```bash
nmap -oN results.nmap <target>

nmap -oX results.xml <target>

nmap -oG results.gnmap <target>

nmap -oA scan_results <target>
```

The `-oA` option creates:

```text
scan_results.nmap
scan_results.xml
scan_results.gnmap
```

**Recommendation:** Prefer XML for structured integrations. Grepable output is deprecated in current Nmap documentation.

---

# 11. Useful Combined Commands

### 1. Host Discovery

```bash
nmap -sn 192.168.1.0/24 -oA live_hosts
```

### 2. Common TCP Ports

```bash
sudo nmap -sS --top-ports 1000 -T4 <target>
```

### 3. Full TCP Port Scan

```bash
sudo nmap -sS -Pn -p- <target> -oA full_tcp
```

### 4. Targeted Service Enumeration

```bash
sudo nmap -sC -sV -p 22,80,443,445 <target> -oA targeted_enum
```

### 5. OS Detection

```bash
sudo nmap -O <target>
```

### 6. Top 50 UDP Ports

```bash
sudo nmap -sU -Pn --top-ports 50 <target> -T4 -oA udp_scan
```

### 7. TCP and UDP Port Selection

```bash
sudo nmap -sS -sU -p T:22,80,443,U:53,161 <target>
```

### 8. Detailed Scan with Reasons

```bash
sudo nmap -sS -sV -O --reason <target>
```

---

# 12. Common Ports

| Port | Service | Protocol |
|---:|---|---|
| 21 | FTP | TCP |
| 22 | SSH | TCP |
| 23 | Telnet | TCP |
| 25 | SMTP | TCP |
| 53 | DNS | TCP/UDP |
| 67/68 | DHCP | UDP |
| 80 | HTTP | TCP |
| 110 | POP3 | TCP |
| 135 | MS-RPC | TCP |
| 139 | NetBIOS | TCP |
| 143 | IMAP | TCP |
| 161 | SNMP | UDP |
| 389 | LDAP | TCP/UDP |
| 443 | HTTPS | TCP |
| 445 | SMB | TCP |
| 3306 | MySQL | TCP |
| 3389 | RDP | TCP/UDP |
| 5432 | PostgreSQL | TCP |
| 5900 | VNC | TCP |
| 8080 | HTTP-Alt | TCP |

---

# 13. Important Reminders

- Always confirm authorization and scope before scanning.
- TCP and UDP ports must be considered separately.
- An open port does not automatically indicate a vulnerability.
- A service banner does not prove that the reported software version is accurate.
- `open|filtered` does not mean the port is confirmed open.
- UDP scans can be slow due to response rate limiting.
- NSE scripts can have side effects; inspect them before use.
- Save scan results so that findings can be reproduced and documented.

---

# 14. Official References

- [Nmap Official Website](https://nmap.org/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html)
- [Nmap Scripting Engine](https://nmap.org/book/man-nse.html)
- [NSE Script Documentation](https://nmap.org/nsedoc/)
- [IANA Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)

---

<div align="center">

**Learn. Practice. Document.**

*Cybersecurity Tools Playbook*

</div>
