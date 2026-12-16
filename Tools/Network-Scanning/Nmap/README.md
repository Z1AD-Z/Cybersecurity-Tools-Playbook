
<div align="center">

<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTuY-vC3s3-oIWF-zu-W33V9YC76fHyHeSsAyFwFNqeVQ&s=10" alt="Nmap Logo" width="180"/>

# Nmap Field Guide

### Junior Pentester Reference Notes

**Network Discovery · Port Scanning · Service Enumeration · Reconnaissance**

[![Nmap](https://img.shields.io/badge/Tool-Nmap-2E8B57?style=flat-square)](https://nmap.org/)
[![Category](https://img.shields.io/badge/Category-Network_Scanning-blue?style=flat-square)](https://nmap.org/book/man.html)
[![Documentation](https://img.shields.io/badge/Type-Technical_Reference-orange?style=flat-square)](https://nmap.org/book/man.html)
[![Purpose](https://img.shields.io/badge/Purpose-Educational-purple?style=flat-square)](https://nmap.org/)

*Learn. Practice. Document.*

</div>

---

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. Port Architecture and Fundamentals](#2-port-architecture-and-fundamentals)
  - [2.1 Port Number Ranges](#21-port-number-ranges)
  - [2.2 Common Service Ports](#22-common-service-ports)
- [3. Understanding Nmap Scan Types](#3-understanding-nmap-scan-types)
  - [3.1 TCP SYN Scan](#31-tcp-syn-scan)
  - [3.2 TCP Connect Scan](#32-tcp-connect-scan)
  - [3.3 UDP Scan](#33-udp-scan)
  - [3.4 NULL, FIN, and Xmas Scans](#34-null-fin-and-xmas-scans)
- [4. Understanding Port States](#4-understanding-port-states)
- [5. Essential Nmap Commands and Options](#5-essential-nmap-commands-and-options)
  - [5.1 Target and Port Specification](#51-target-and-port-specification)
  - [5.2 Host Discovery](#52-host-discovery)
  - [5.3 Service and OS Enumeration](#53-service-and-os-enumeration)
  - [5.4 Timing and Performance](#54-timing-and-performance)
  - [5.5 Output Formats](#55-output-formats)
- [6. Firewall and IDS Evasion Options](#6-firewall-and-ids-evasion-options)
- [7. Nmap Scripting Engine](#7-nmap-scripting-engine-nse)
  - [7.1 NSE Script Categories](#71-nse-script-categories)
  - [7.2 Locating NSE Scripts](#72-locating-nse-scripts)
  - [7.3 Useful NSE Scripts](#73-useful-nse-scripts)
- [8. Standard Pentesting Reconnaissance Workflow](#8-standard-pentesting-reconnaissance-workflow)
- [9. Understanding Nmap Output](#9-understanding-nmap-output)
- [10. Practical Tips and Best Practices](#10-practical-tips-and-best-practices)
- [11. Quick Reference](#11-quick-reference)
- [12. References](#12-references)

---

# 1. Introduction

**Nmap (Network Mapper)** is an open-source network exploration and security auditing tool used to discover hosts, identify open ports, detect services, and gather information about network infrastructure.

It is widely used by network administrators, security engineers, penetration testers, and cybersecurity researchers.

Nmap helps answer important reconnaissance questions:

- Which hosts are active on a network?
- Which ports are open?
- What services are running?
- Which versions of those services are exposed?
- What operating system might a target be running?
- Are there known weaknesses or misconfigurations worth investigating?

### Primary Capabilities

| Capability | Description |
|---|---|
| Host Discovery | Identifies active devices on a network. |
| Port Scanning | Determines which ports are open, closed, or filtered. |
| Service Detection | Identifies services and their versions. |
| OS Detection | Estimates the operating system of a target. |
| Script Scanning | Automates network discovery and security checks through NSE. |
| Network Mapping | Helps understand the systems and services within an environment. |
| Firewall Analysis | Helps identify how network filtering affects scan results. |

### Basic Command Syntax

```bash
nmap [Scan Type] [Options] <target>
```

Example:

```bash
nmap 192.168.1.10
```

This performs a default scan against the specified target.

**Important:** Nmap identifies network behaviour through probes and responses. Results are observations and estimates, not absolute guarantees about the target.

---

# 2. Port Architecture and Fundamentals

A **port** is a logical communication endpoint used by transport protocols such as TCP and UDP.

Ports allow multiple network services to communicate using the same IP address.

For example, a single server might provide:

- HTTP on TCP port 80.
- HTTPS on TCP port 443.
- SSH on TCP port 22.
- DNS on UDP port 53.

TCP and UDP maintain separate port-number spaces.

### 2.1 Port Number Ranges

TCP and UDP use 16-bit port numbers.

The full numerical range is:

```text
0–65535
```

Port 0 is reserved for special purposes and is not normally used as a service port.

The conventional usable service-port range is:

```text
1–65535
```

IANA divides the port-number space into three categories:

| Category | Range | Description |
|---|---:|---|
| System / Well-Known Ports | 0–1023 | Ports assigned through IANA's more restrictive registration procedures. |
| User / Registered Ports | 1024–49151 | Ports available for registered applications and services. |
| Dynamic / Private Ports | 49152–65535 | Ports generally used for temporary or private communication. |

**Note:** These ranges describe registration categories, not a guarantee that a particular port is running a particular service.

### 2.2 Common Service Ports

| Port | Protocol | Service | Typical Purpose |
|---:|---|---|---|
| 20 | TCP | FTP-Data | FTP data transfer in active mode. |
| 21 | TCP | FTP | File Transfer Protocol control. |
| 22 | TCP | SSH | Secure remote administration. |
| 23 | TCP | Telnet | Unencrypted remote terminal access. |
| 25 | TCP | SMTP | Email transmission. |
| 53 | TCP/UDP | DNS | Domain Name System. |
| 67/68 | UDP | DHCP | Dynamic IP configuration. |
| 80 | TCP | HTTP | Web traffic. |
| 110 | TCP | POP3 | Email retrieval. |
| 135 | TCP | MS-RPC | Microsoft RPC endpoint mapper. |
| 139 | TCP | NetBIOS-SSN | NetBIOS session service. |
| 143 | TCP | IMAP | Email retrieval. |
| 161 | UDP | SNMP | Network monitoring and management. |
| 389 | TCP/UDP | LDAP | Directory services. |
| 443 | TCP | HTTPS | HTTP over TLS. |
| 445 | TCP | SMB | Windows file and resource sharing. |
| 3306 | TCP | MySQL | MySQL database service. |
| 3389 | TCP/UDP | RDP | Remote Desktop Protocol. |
| 5432 | TCP | PostgreSQL | PostgreSQL database service. |
| 5900 | TCP | VNC | Remote desktop access. |
| 8080 | TCP | HTTP-Alt | Common alternative web port. |

**Security note:** A port number does not prove which application is running. Service detection and further investigation are required.

---

# 3. Understanding Nmap Scan Types

Nmap supports several scanning techniques. The appropriate technique depends on the target environment, privileges, network behaviour, and assessment objectives.

### 3.1 TCP SYN Scan

**Flag:** `-sS`

Also known as a **Half-Open Scan** or SYN Scan.

This technique sends a TCP SYN packet to determine whether a port is listening without completing the normal TCP three-way handshake.

#### Behaviour

```text
Nmap                         Target
 |                              |
 | -------- SYN --------------> |
 |                              |
 | <------ SYN-ACK ------------ |  Port Open
 |                              |
 | -------- RST --------------> |
```

For a closed port:

```text
Nmap                         Target
 |                              |
 | -------- SYN --------------> |
 |                              |
 | <------- RST --------------- |  Port Closed
```

| Port Condition | Typical Response | Nmap Result |
|---|---|---|
| Open | SYN-ACK | open |
| Closed | RST | closed |
| Filtered | No response or relevant ICMP error | filtered |

**Characteristics:**

- Does not complete the TCP three-way handshake.
- Usually faster than a full TCP connect scan.
- Requires raw-packet privileges on typical Unix-like systems.
- May reduce application-level connection logging.
- Can still be detected by firewalls, IDS, and IPS solutions.

Example:

```bash
sudo nmap -sS 192.168.1.10
```

### 3.2 TCP Connect Scan

**Flag:** `-sT`

The TCP Connect Scan uses the operating system's `connect()` system call to establish a complete TCP connection.

It performs the normal three-way handshake:

```text
Client                         Server
  |                               |
  | -------- SYN ---------------> |
  |                               |
  | <------ SYN-ACK ------------- |
  |                               |
  | -------- ACK ---------------> |
  |                               |
  |       Connection Established  |
```

| Port Condition | Typical Result |
|---|---|
| Open | Connection succeeds. |
| Closed | Connection is refused, typically through RST. |
| Filtered | Connection times out or receives a filtering response. |

**Characteristics:**

- Completes the TCP handshake.
- Does not require raw-packet privileges.
- Is commonly used when SYN scanning is unavailable.
- May generate connection records in application logs.
- Can be more noticeable to applications than a SYN scan.

Example:

```bash
nmap -sT 192.168.1.10
```

When sufficient privileges are unavailable, Nmap normally uses TCP Connect Scan as its default TCP scanning method.

### 3.3 UDP Scan

**Flag:** `-sU`

UDP is a connectionless transport protocol. Unlike TCP, it does not establish a three-way handshake.

Nmap sends UDP probes and analyzes the responses.

| Port Condition | Typical Response | Nmap Result |
|---|---|---|
| Open | UDP response | open |
| Closed | ICMP Type 3, Code 3 | closed |
| Filtered | Relevant ICMP unreachable or administrative-prohibition message | filtered |
| Unknown | No response | open\|filtered |

A silent UDP port does not automatically mean that it is open.

Some services simply do not respond to empty or unexpected UDP requests.

**Characteristics:**

- Does not use a TCP handshake.
- Can be significantly slower than TCP scanning.
- Often affected by ICMP rate limiting.
- Benefits from targeted port selection.
- Typically requires elevated privileges for raw-packet scanning.

Example:

```bash
sudo nmap -sU 192.168.1.10
```

For faster UDP reconnaissance, scan a smaller number of common ports:

```bash
sudo nmap -sU --top-ports 50 192.168.1.10
```

### 3.4 NULL, FIN, and Xmas Scans

These techniques manipulate TCP flags to examine how a target responds to unusual TCP packets.

They are based on TCP behaviour described in the relevant protocol specifications.

#### NULL Scan

**Flag:** `-sN`

Sends a TCP packet with no flags enabled.

```text
TCP Flags: None
```

#### FIN Scan

**Flag:** `-sF`

Sends a TCP packet with only the FIN flag enabled.

```text
TCP Flags: FIN
```

#### Xmas Scan

**Flag:** `-sX`

Sends a TCP packet with FIN, PSH, and URG flags enabled.

```text
TCP Flags: FIN + PSH + URG
```

The Xmas name comes from the packet having several flags switched on, resembling a Christmas tree.

#### Response Behaviour

| Scan Type | Flag | No Response | RST Response |
|---|---|---|---|
| NULL | `-sN` | open\|filtered | closed |
| FIN | `-sF` | open\|filtered | closed |
| Xmas | `-sX` | open\|filtered | closed |

Relevant ICMP unreachable responses can indicate a filtered state.

**Limitations:**

- These scans depend on how the target TCP stack implements the relevant protocol behaviour.
- Many Windows systems and other non-conforming systems can return RST responses regardless of whether a port is open.
- These techniques do not reliably bypass modern security controls.
- They are less useful when the target does not follow the expected TCP behaviour.

Examples:

```bash
sudo nmap -sN 192.168.1.10
```

```bash
sudo nmap -sF 192.168.1.10
```

```bash
sudo nmap -sX 192.168.1.10
```

---

# 4. Understanding Port States

Nmap uses different states to describe how a target responds to scanning probes.

A port state is Nmap's interpretation of observed network behaviour, not necessarily a permanent property of the port.

| State | Meaning | Explanation |
|---|---|---|
| open | A service is listening. | The port accepts connections or responds to suitable probes. |
| closed | No service is listening. | The host is reachable, but no application is accepting connections on that port. |
| filtered | Filtering prevents a clear result. | A firewall or network filter prevents Nmap from determining whether the port is open or closed. |
| unfiltered | The port responds, but its open/closed state is unknown. | Commonly associated with ACK scanning. |
| open\|filtered | Nmap cannot distinguish between open and filtered. | Usually caused by a lack of response to a probe. |
| closed\|filtered | Nmap cannot distinguish between closed and filtered. | This result can occur with certain specialized scans. |

### Understanding --reason

The `--reason` option displays the response or network observation that caused Nmap to assign a particular state.

Example:

```bash
sudo nmap -sS --reason 192.168.1.10
```

Possible reasons include:

- `syn-ack`
- `reset`
- `no-response`
- `port-unreach`

This option is useful when investigating why Nmap classified a port in a particular way.

---

# 5. Essential Nmap Commands and Options

This section provides commonly used commands and switches for network reconnaissance and service enumeration.

## 5.1 Target and Port Specification

| Option | Description | Example |
|---|---|---|
| `-p 80` | Scan one port. | `nmap -p 80 <target>` |
| `-p 1-999` | Scan an inclusive port range. | `nmap -p 1-999 <target>` |
| `-p 1000-1500` | Scan another inclusive range. | `nmap -p 1000-1500 <target>` |
| `-p-` | Scan ports 1–65535. | `nmap -p- <target>` |
| `-p 0` | Explicitly scan port 0. | `nmap -p 0 <target>` |
| `--top-ports <N>` | Scan the N most common ports in Nmap's service database. | `nmap --top-ports 100 <target>` |
| `-F` | Perform a fast scan of fewer common ports. | `nmap -F <target>` |
| `-iL <file>` | Read targets from a file. | `nmap -iL targets.txt` |

Example: Scan a specific set of ports.

```bash
nmap -p 22,80,443,445 192.168.1.10
```

Example: Scan every conventional port.

```bash
sudo nmap -p- 192.168.1.10
```

**Important:** `-p-` scans TCP ports when used with a TCP scan type. For a full UDP port scan, specify UDP scanning with `-sU -p-`.

## 5.2 Host Discovery

Host discovery helps identify which systems are active before performing more detailed scanning.

### Ping Sweep

**Flag:** `-sn`

Performs host discovery without conducting a port scan.

```bash
nmap -sn 192.168.1.0/24
```

This is useful for identifying active hosts within a network range.

### Skip Host Discovery

**Flag:** `-Pn`

Treats specified targets as online and skips the normal host-discovery phase.

```bash
nmap -Pn 192.168.1.10
```

Useful when discovery probes are blocked by a firewall.

**Important:** `-Pn` does not make a target reachable. It simply tells Nmap not to exclude it based on host-discovery results.

### Disable DNS Resolution

**Flag:** `-n`

Prevents Nmap from performing DNS resolution.

```bash
nmap -n 192.168.1.10
```

This can reduce unnecessary DNS traffic and sometimes improve scan speed.

## 5.3 Service and OS Enumeration

### Service and Version Detection

**Flag:** `-sV`

Attempts to determine the services and software versions running on open ports.

```bash
nmap -sV 192.168.1.10
```

Useful for identifying:

- Web server software.
- SSH implementations.
- FTP services.
- Database services.
- Other exposed applications.

### Operating System Detection

**Flag:** `-O`

Uses TCP/IP stack fingerprinting to estimate the target operating system.

```bash
sudo nmap -O 192.168.1.10
```

OS detection is generally more effective when Nmap has access to both open and closed TCP ports.

### Default NSE Scripts

**Flag:** `-sC`

Runs the default collection of NSE scripts.

Equivalent to:

```bash
nmap --script=default 192.168.1.10
```

These scripts can provide additional information about detected services.

Not every default script is non-intrusive. Always review the scripts and obtain authorization before using them.

### Aggressive Detection

**Flag:** `-A`

Enables several advanced detection features:

- OS detection (`-O`).
- Service and version detection (`-sV`).
- Default NSE script scanning (`-sC`).
- Traceroute (`--traceroute`).

Example:

```bash
sudo nmap -A 192.168.1.10
```

**Note:** Aggressive mode is useful for deeper authorized lab enumeration, but it generates more traffic and should not automatically be used against production systems.

### Additional Script Options

| Option | Purpose |
|---|---|
| `--script <name>` | Runs a specific NSE script. |
| `--script <category>` | Runs scripts belonging to a category. |
| `--script-args <args>` | Supplies arguments to compatible scripts. |
| `--script-help <name>` | Displays help for scripts. |
| `--script-updatedb` | Updates the local script database. |

## 5.4 Timing and Performance

Nmap provides timing templates to control scan speed and aggressiveness.

The available templates range from `-T0` to `-T5`.

| Option | Name | General Behaviour |
|---|---|---|
| `-T0` | Paranoid | Extremely slow scanning. |
| `-T1` | Sneaky | Very slow scanning. |
| `-T2` | Polite | Slower scanning to reduce network impact. |
| `-T3` | Normal | Default timing behaviour. |
| `-T4` | Aggressive | Faster scanning on reasonably reliable networks. |
| `-T5` | Insane | Very aggressive timing; may sacrifice accuracy. |

Example:

```bash
nmap -T4 192.168.1.10
```

**Practical recommendation:** `-T4` is commonly useful in modern, reliable lab environments. It should not be assumed to be appropriate for every production network.

### Minimum Packet Rate

```bash
nmap --min-rate 1000 192.168.1.10
```

Attempts to maintain a minimum packet transmission rate.

Higher rates can increase scan speed, but may also cause packet loss, congestion, or unreliable results.

Use rate controls carefully.

## 5.5 Output Formats

Saving scan results is essential for documentation, reporting, and later analysis.

| Option | Format | Description |
|---|---|---|
| `-oN <file>` | Normal | Human-readable Nmap output. |
| `-oX <file>` | XML | Structured output suitable for automated processing. |
| `-oG <file>` | Grepable | Legacy line-oriented output designed for simple text searches. |
| `-oA <basename>` | All major formats | Saves normal, XML, and grepable output. |

### Examples

Save normal output:

```bash
nmap -oN scan_results.nmap 192.168.1.10
```

Save XML output:

```bash
nmap -oX scan_results.xml 192.168.1.10
```

Save grepable output:

```bash
nmap -oG scan_results.gnmap 192.168.1.10
```

Save all three major formats:

```bash
nmap -oA initial_scan 192.168.1.10
```

This creates:

```text
initial_scan.nmap
initial_scan.xml
initial_scan.gnmap
```

**Recommendation:** Prefer XML for structured integrations and automated processing. Grepable output remains useful for simple legacy text-processing tasks, but it is deprecated in the official documentation.

---

# 6. Firewall and IDS Evasion Options

Nmap includes options that change packet characteristics or source information.

These features are useful for understanding packet filtering, evaluating security monitoring, and testing firewall configurations in authorized environments.

They do not guarantee invisibility or successful bypass of modern security controls.

| Option | Description | Important Limitation |
|---|---|---|
| `--data-length <bytes>` | Appends a specified amount of random data to probes. | Does not guarantee evasion of traffic detection. |
| `-f` | Fragments IP packets into smaller pieces. | Firewalls and IDS/IPS may reassemble or normalize fragments. |
| `-D RND:5` | Uses five random decoy addresses alongside the real scanning address. | Does not guarantee concealment and may create confusing logs. |
| `--source-port <port>` | Specifies the source port used for probes. | Only exposes weaknesses in incorrectly configured filtering rules. |
| `-g <port>` | Alternative short option for setting a source port. | Has the same limitations as `--source-port`. |

### Examples

Append packet data:

```bash
nmap --data-length 25 <authorized-target>
```

Fragment probes:

```bash
sudo nmap -f <authorized-target>
```

Use random decoys:

```bash
sudo nmap -D RND:5 <authorized-target>
```

Specify a source port:

```bash
sudo nmap --source-port 53 <authorized-target>
```

### Security Considerations

These features should be studied in controlled environments to understand how security devices inspect and classify network traffic.

A packet's source port, size, or fragmentation behaviour does not automatically make it trustworthy or legitimate.

Never use these options to conceal unauthorized activity or bypass network controls without explicit permission.

---

# 7. Nmap Scripting Engine (NSE)

The **Nmap Scripting Engine (NSE)** extends Nmap by allowing scripts to automate network discovery, service enumeration, vulnerability checks, and other tasks.

NSE scripts are written in the Lua programming language.

They can automate repetitive checks and provide additional information that standard port scanning may not reveal.

### 7.1 NSE Script Categories

NSE scripts belong to one or more categories.

| Category | Purpose |
|---|---|
| `auth` | Authentication-related checks and enumeration. |
| `broadcast` | Uses broadcast requests for network discovery. |
| `brute` | Performs authentication brute-force testing. |
| `default` | Scripts selected for the default script scan. |
| `discovery` | Gathers additional information about hosts and services. |
| `dos` | Tests related to denial-of-service conditions. |
| `exploit` | Scripts that attempt exploitation. |
| `intrusive` | Scripts with increased operational risk or potential impact. |
| `malware` | Checks for malware-related indicators and behaviours. |
| `safe` | Scripts classified as unlikely to crash services or consume significant resources. |
| `version` | Used as part of service and version detection. |
| `vuln` | Checks for known vulnerabilities. |

**Important:** The categories are not a universal guarantee of safety. NSE scripts are not executed in a sandbox. Review individual scripts before running them, especially against production systems.

### 7.2 Locating NSE Scripts

On many Debian-based Linux installations, NSE scripts are stored in:

```text
/usr/share/nmap/scripts/
```

The script database is commonly located at:

```text
/usr/share/nmap/scripts/script.db
```

Installation paths can differ between operating systems and package managers.

Find SMB-related scripts on a typical Linux installation:

```bash
ls /usr/share/nmap/scripts/*smb*
```

Search the local script database:

```bash
grep -i "smb" /usr/share/nmap/scripts/script.db
```

Update the NSE script database after installing or updating scripts:

```bash
sudo nmap --script-updatedb
```

### 7.3 Useful NSE Scripts

#### FTP Anonymous Login Check

Script:

```text
ftp-anon.nse
```

Purpose:

Checks whether an FTP server permits anonymous login.

If anonymous access is permitted, the script can retrieve a directory listing and identify writable files.

Example:

```bash
nmap -p 21 --script ftp-anon <target>
```

Limit the displayed directory entries:

```bash
nmap -p 21 --script ftp-anon --script-args ftp-anon.maxlist=50 <target>
```

The default maximum is 20 entries. A negative value disables the listing limit, while `0` disables the listing entirely.

A successful anonymous login can indicate an access-control misconfiguration.

#### SMB OS Discovery

Script:

```text
smb-os-discovery.nse
```

Purpose:

Attempts to identify information about a system through SMB.

It may reveal:

- Operating system information.
- Computer name.
- Domain name.
- Forest name.
- NetBIOS information.
- Workgroup.
- System time.

Example:

```bash
nmap -p 139,445 --script smb-os-discovery <target>
```

This can be useful when investigating Windows systems and SMB-enabled infrastructure.

The script can use anonymous access or supplied valid credentials, depending on the target and configuration.

### General NSE Usage

Run a specific script:

```bash
nmap --script ftp-anon <target>
```

Run a script category:

```bash
nmap --script discovery <target>
```

Run default scripts:

```bash
nmap -sC <target>
```

Run version detection and scripts together:

```bash
nmap -sV -sC <target>
```

Always check the official NSE documentation for the selected script's requirements, behaviour, and potential impact.

---

# 8. Standard Pentesting Reconnaissance Workflow

A structured reconnaissance process helps avoid unnecessary scans and keeps results organized.

The following workflow is designed for authorized penetration-testing labs.

## Phase 1 — Host Discovery

Identify active systems within the target network.

```bash
nmap -sn 10.66.151.0/24 -oA live_hosts
```

Purpose:

- Identify active hosts.
- Reduce the list of systems requiring detailed enumeration.
- Save the results for later analysis.

## Phase 2 — Full TCP Port Discovery

Scan the full conventional TCP port range against an identified host.

```bash
sudo nmap -sS -Pn -p- --min-rate 1000 10.66.151.88 -oA initial_full_tcp
```

Purpose:

- `-sS`: TCP SYN Scan.
- `-Pn`: Skip host discovery.
- `-p-`: Scan ports 1–65535.
- `--min-rate 1000`: Request a minimum probe rate.
- `-oA`: Save all major output formats.

**Note:** The minimum-rate setting is intentionally aggressive. Adjust it based on the network, lab conditions, and assessment authorization.

## Phase 3 — Targeted Service Enumeration

After identifying open ports, investigate only those services.

Example:

```bash
sudo nmap -sC -sV -O -Pn -p 21,22,80,445 --reason 10.66.151.88 -oA targeted_enum
```

Purpose:

- Identify service names and versions.
- Run default NSE scripts.
- Estimate the target operating system.
- Display the reason for port-state classification.
- Save the results for further analysis.

## Phase 4 — UDP Port Triage

Investigate common UDP ports separately.

```bash
sudo nmap -sU -Pn --top-ports 50 -T4 10.66.151.88 -oA udp_top50
```

Purpose:

- Examine frequently used UDP ports.
- Identify potential UDP services.
- Reduce the time required for initial UDP reconnaissance.

UDP scans may take longer because some systems rate-limit ICMP responses or do not respond to unexpected probes.

## Workflow Summary

```text
        Host Discovery
              |
              v
      Identify Live Hosts
              |
              v
    Full TCP Port Discovery
              |
              v
       Identify Open Ports
              |
              v
   Targeted Service Enumeration
              |
              v
       OS and NSE Analysis
              |
              v
       UDP Port Triage
              |
              v
     Analyze and Document
```

---

# 9. Understanding Nmap Output

A typical Nmap port table may look like this:

```text
PORT     STATE     SERVICE    VERSION
21/tcp   open      ftp        vsftpd 3.x
22/tcp   open      ssh        OpenSSH 8.x
80/tcp   open      http       Apache httpd
443/tcp  filtered  https      -
445/tcp  closed    microsoft-ds -
```

### Interpreting the Output

| Field | Meaning |
|---|---|
| PORT | Port number and transport protocol. |
| STATE | Nmap's interpretation of the port's state. |
| SERVICE | Service name associated with the port. |
| VERSION | Detected application and version information. |

### Important Observations

**Open ports**

Identify services that may require further investigation.

**Closed ports**

Indicate that the host responded but no service is listening on that port.

**Filtered ports**

Indicate that a firewall or other network filtering mechanism prevents Nmap from establishing the port state.

**Service versions**

Can help identify outdated software and guide further vulnerability research.

However, detected versions are not proof that a particular vulnerability exists.

Additional validation is necessary before reporting a security weakness.

---

# 10. Practical Tips and Best Practices

### Before Scanning

- Confirm that the target is within your authorized scope.
- Identify the network range and relevant systems.
- Understand whether production services could be affected.
- Select scan techniques appropriate for the environment.

### During Scanning

- Start with host discovery and targeted port selection.
- Increase scan scope progressively.
- Avoid unnecessarily aggressive timing.
- Review NSE scripts before execution.
- Monitor the impact of scanning on the network.

### After Scanning

- Save results in a structured format.
- Verify important findings.
- Investigate unexpected service exposure.
- Document the commands and options used.
- Keep scan evidence associated with the correct target and assessment.

### Common Mistakes

| Mistake | Better Practice |
|---|---|
| Assuming every open port is vulnerable. | Investigate the actual service and configuration. |
| Assuming every silent UDP port is open. | Interpret `open\|filtered` correctly. |
| Using `-A` against every target. | Start with focused scans and expand when justified. |
| Treating detected versions as definitive. | Validate version information independently. |
| Scanning all 65,535 ports immediately. | Choose an efficient discovery strategy based on scope. |
| Running all NSE scripts without review. | Select scripts based on the investigation objective. |
| Ignoring firewall behaviour. | Use `--reason` and compare results carefully. |
| Failing to save scan results. | Use `-oA` or XML output for reproducibility. |

---

# 11. Quick Reference

## Essential Commands

| Command | Purpose |
|---|---|
| `nmap <target>` | Default scan. |
| `nmap -sn <target>` | Host discovery only. |
| `nmap -Pn <target>` | Skip host discovery. |
| `nmap -p 80 <target>` | Scan one port. |
| `nmap -p- <target>` | Scan all conventional ports. |
| `nmap -sS <target>` | TCP SYN Scan. |
| `nmap -sT <target>` | TCP Connect Scan. |
| `nmap -sU <target>` | UDP Scan. |
| `nmap -sN <target>` | NULL Scan. |
| `nmap -sF <target>` | FIN Scan. |
| `nmap -sX <target>` | Xmas Scan. |
| `nmap -sV <target>` | Service and version detection. |
| `nmap -O <target>` | OS detection. |
| `nmap -sC <target>` | Default NSE scripts. |
| `nmap -A <target>` | Aggressive detection. |
| `nmap --reason <target>` | Display port-state reasons. |
| `nmap -T4 <target>` | Aggressive timing template. |
| `nmap --top-ports 100 <target>` | Scan the 100 most common ports. |
| `nmap -oA scan <target>` | Save all major output formats. |

## Important Flag Combinations

```bash
# Host discovery
nmap -sn <network/CIDR>

# Common TCP ports
sudo nmap -sS --top-ports 1000 <target>

# Full TCP port scan
sudo nmap -sS -p- <target>

# Service and version detection
sudo nmap -sV <target>

# Default script scanning
sudo nmap -sC <target>

# Targeted service enumeration
sudo nmap -sC -sV -p <ports> <target>

# OS detection
sudo nmap -O <target>

# TCP and UDP scanning
sudo nmap -sS -sU -p T:80,443,U:53,161 <target>

# Save results in all major formats
sudo nmap -oA scan_results <target>
```

---

# 12. References

Official documentation and trusted technical resources:

| Resource | Description |
|---|---|
| [Nmap Official Website](https://nmap.org/) | Main project website and downloads. |
| [Nmap Reference Guide](https://nmap.org/book/man.html) | Complete command-line reference. |
| [Nmap Network Scanning Book](https://nmap.org/book/) | Detailed explanation of network discovery and scanning. |
| [Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html) | Technical explanation of scan methods. |
| [Nmap Scripting Engine](https://nmap.org/book/man-nse.html) | NSE functionality and script categories. |
| [NSE Script Documentation](https://nmap.org/nsedoc/) | Individual NSE script documentation. |
| [Nmap Output](https://nmap.org/book/man-output.html) | Scan output formats and reporting. |
| [IANA Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml) | Official port number assignments. |

---

<div align="center">

**Learn. Practice. Document.**


</div>
