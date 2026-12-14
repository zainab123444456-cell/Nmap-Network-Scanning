# Network Scanning and Host Discovery using Nmap

**Course:** Introduction to Cybersecurity  
**Assignment:** 3 – Practical Assignment (Nmap)  
**Environment:** Kali Linux (virtual machine) | Nmap 7.99  
**Targets:** `127.0.0.1` (localhost) and `10.0.2.0/24` (my own lab network)

> ⚠️ **Ethical note:** All scans in this project were run only on my own machine and my own virtual lab network. Never scan systems or networks you do not own or do not have written permission to test.

---

## Table of Contents

1. [Introduction and Overview](#1-introduction-and-overview)
2. [Purpose, Features and Importance](#2-purpose-features-and-importance)
3. [Installation and Configuration](#3-installation-and-configuration)
4. [Functionalities and Usage](#4-functionalities-and-usage)
5. [Practical Demonstrations](#5-practical-demonstrations)
6. [Summary of Results](#6-summary-of-results)
7. [Real-World Use Cases](#7-real-world-use-cases)
8. [Common Issues and Troubleshooting](#8-common-issues-and-troubleshooting)
9. [Best Practices](#9-best-practices)
10. [Conclusion and Learning Outcomes](#10-conclusion-and-learning-outcomes)
11. [References](#11-references)
12. [Repository Structure](#12-repository-structure)

---

## 1. Introduction and Overview

**Nmap** (Network Mapper) is a free and open-source tool for **network discovery and security auditing**. It sends specially made packets to a target and studies the replies to find out:

- which devices are alive on a network,
- which **ports** are open on them,
- which **services and versions** are running, and
- which **operating system** the target is probably using.

Think of a building: Nmap checks which doors (ports) are open and what is behind each door (service). Security teams use it to see what an attacker could see.

In this project Nmap 7.99 was used on Kali Linux to scan the local machine and the virtual lab network.

---

## 2. Purpose, Features and Importance

### Purpose
To map a network and find which hosts, ports and services are exposed, so that unnecessary exposure can be closed.

### Key Features
| Feature | Description |
|---|---|
| Host discovery | Finds which devices are alive on a network |
| Port scanning | Finds open, closed and filtered ports |
| Service and version detection | Identifies the software and version behind an open port (`-sV`) |
| OS detection | Guesses the operating system from network behaviour (`-O`) |
| Nmap Scripting Engine (NSE) | Runs scripts for extra checks such as banners (`--script`) |
| Output formats | Saves results to text, XML or grepable files (`-oN`, `-oX`, `-oG`) |
| Flexible targets | Single IP, ranges and CIDR notation (e.g. `10.0.2.0/24`) |

### Importance in Cybersecurity
- It is usually the **first step** of a security assessment (reconnaissance).
- It shows the **attack surface**: every open port is a possible way in.
- It helps administrators check that firewalls and services are set up as intended.
- It is free, fast, well documented and trusted by security professionals.

---

## 3. Installation and Configuration

Nmap is **pre-installed on Kali Linux**. To check it:

```bash
nmap --version
```

![Nmap version](01-nmap-version.png)  
*Figure 1: Nmap version 7.99 is installed on Kali Linux.*

If Nmap is not installed (for example on Debian or Ubuntu):

```bash
sudo apt update
sudo apt install nmap -y
```

No extra configuration is needed. Some scans (such as OS detection) need administrator rights, so they are run with `sudo`.

---

## 4. Functionalities and Usage

### Basic syntax
```
nmap [options] [target]
```

### Common options used in this project
| Option | Meaning |
|---|---|
| *(none)* | Scan the 1000 most common TCP ports |
| `-p 22` | Scan only port 22 |
| `-p-` | Scan all 65535 ports |
| `-sV` | Detect service versions |
| `-O` | Detect the operating system (needs `sudo`) |
| `-sC` | Run the default NSE scripts |
| `--script banner` | Run the banner script |
| `-oN file.txt` | Save the result in a normal text file |
| `-sn` | Host discovery only (no port scan) |

### Port states
| State | Meaning |
|---|---|
| **open** | A service is listening and accepting connections |
| **closed** | The port is reachable but no service is listening |
| **filtered** | A firewall blocks Nmap, so the state is unknown |

---

## 5. Practical Demonstrations

### Task 1: Basic scan of localhost
```bash
nmap 127.0.0.1
```

![Basic scan](02-basic-scan.png)  
*Figure 2: Default scan of localhost.*

**Analysis:** The host is up with almost zero latency, because the scan stays on my own machine. All 1000 scanned ports are **closed**, which means no service was listening. Fewer open ports means a smaller attack surface. The scan took 0.13 seconds.

---

### Task 2: Start a service and scan again
To have something to find, the SSH service was started:
```bash
sudo systemctl start ssh
nmap 127.0.0.1
```

![SSH open](03-scan-with-ssh-open.png)  
*Figure 3: Port 22 (ssh) is now open.*

**Analysis:** The result changed from 1000 closed ports to **999 closed and 1 open**: `22/tcp open ssh`. This shows that Nmap correctly reports which services are running.

---

### Task 3: Service and version detection
```bash
nmap -sV 127.0.0.1
```

![Service version](04-service-version.png)  
*Figure 4: Version detection of the SSH service.*

**Analysis:** Nmap found **OpenSSH 10.3p1 (Debian 4), protocol 2.0** on port 22 and guessed the system is Linux. Knowing the exact version is important because an attacker (or a tester) can look up known vulnerabilities for that version.

---

### Task 4: Scanning specific and all ports
```bash
nmap -p 22 127.0.0.1
nmap -p- 127.0.0.1
```

![Port scans](05-port-scans.png)  
*Figure 5: Scan of port 22 only, then of all 65535 ports.*

**Analysis:** `-p 22` checked only SSH and finished in 0.10 seconds. `-p-` checked all 65535 ports (0.77 seconds) and found 65534 closed and only SSH open. On real systems `-p-` can find services on unusual ports that the default scan misses.

---

### Task 5: Operating system detection
```bash
sudo nmap -O 127.0.0.1
```

![OS detection](06-os-detection.png)  
*Figure 6: OS detection on localhost.*

**Analysis:** Nmap reported *"No exact OS matches"* and printed a **TCP/IP fingerprint**. This is common on localhost because the traffic never travels over a real network. The network distance is **0 hops**, because the target is my own machine. The scan took about 12 seconds because Nmap sends many test packets. OS detection is a good guess, not a guarantee.

---

### Task 6: Nmap Scripting Engine (NSE)
```bash
nmap -sC -p 22 127.0.0.1
nmap --script banner -p 22 127.0.0.1
```

![NSE scripts](07-nse-scripts.png)  
*Figure 7: Default scripts and the banner script on port 22.*

**Analysis:** The default scripts (`-sC`) printed no extra information for this service, which shows that not every script gives output on every system. The **banner** script returned `SSH-2.0-OpenSSH_10.3p1 Debian-4`, the same version found by `-sV`. A banner that shows the exact version is a small information leak, because it helps attackers.

---

### Task 7: Saving results to a file
```bash
nmap -sV -oN scan-result.txt 127.0.0.1
cat scan-result.txt
```

![Save output](08-save-output.png)  
*Figure 8: Scan result saved to scan-result.txt and displayed with cat.*

**Analysis:** The result was saved to a text file that also records the exact command and time of the scan. Saved results are useful for reports and for comparing scans over time.

---

### Task 8: Host discovery on the lab network
First the IP of the machine was checked, then the network was scanned:
```bash
hostname -I
nmap -sn 10.0.2.0/24
```

![Host discovery](09-host-discovery.png)  
*Figure 9: Host discovery of the 10.0.2.0/24 network.*

**Analysis:** My Kali machine has the IP `10.0.2.15`, so the network range is `10.0.2.0/24` (256 addresses). Nmap found **3 hosts up**: `10.0.2.2` and `10.0.2.3` (the gateway and DNS of the virtual network, MAC vendor shown as *QEMU virtual NIC*) and `10.0.2.15` (my own machine). The scan took 7.23 seconds.

> **Lesson learned:** My first attempt used the wrong range (`192.168.1.0/24`). Nmap then reported all 256 addresses as "up", which is not a real result. This is a false positive that appears when the scanned range does not belong to the network you are on. Always check your own IP with `hostname -I` before choosing the range.

**Clean-up:** After the practicals the SSH service was stopped again:
```bash
sudo systemctl stop ssh
```

---

## 6. Summary of Results

| Task | Command | Result |
|---|---|---|
| Basic scan | `nmap 127.0.0.1` | 1000 closed ports |
| After starting SSH | `nmap 127.0.0.1` | 22/tcp open ssh, 999 closed |
| Version detection | `nmap -sV 127.0.0.1` | OpenSSH 10.3p1 Debian 4 |
| All ports | `nmap -p- 127.0.0.1` | Only port 22 open |
| OS detection | `sudo nmap -O 127.0.0.1` | No exact match, 0 hops |
| Banner script | `nmap --script banner -p 22 127.0.0.1` | SSH-2.0-OpenSSH_10.3p1 Debian-4 |
| Host discovery | `nmap -sn 10.0.2.0/24` | 3 hosts up |

---

## 7. Real-World Use Cases

- **Network inventory:** Finding all devices on a company network.
- **Penetration testing:** Reconnaissance before testing a system.
- **Firewall checks:** Confirming that only the intended ports are reachable.
- **Finding rogue devices or services:** Spotting unknown devices or forgotten services.
- **Vulnerability assessment:** Finding software versions that need patching (often together with tools like Nessus).
- **Incident response:** Checking which ports an infected machine has open.
- **Learning and labs:** Practising scanning safely on my own network.

---

## 8. Common Issues and Troubleshooting

| Problem | Cause | Solution |
|---|---|---|
| `nmap: command not found` | Nmap is not installed | `sudo apt update && sudo apt install nmap -y` |
| OS detection fails or asks for root | `-O` needs raw packet access | Run with `sudo` |
| All 1000 ports "closed" | No service is running | Normal result. Start a service to test |
| Every address shows "up" in a host discovery | Wrong network range scanned | Check your IP with `hostname -I` and use the right range |
| Scan is slow | Large range, `-p-` or `-sV` | Scan fewer targets or ports, or be patient |
| Scripts print nothing | The script found nothing for that service | Try another script such as `--script banner` |
| Ports show "filtered" | A firewall is blocking probes | Check firewall rules or the network path |
| Very long output | Large network scanned | Use `\| tail -15` or save with `-oN` |

---

## 9. Best Practices

- Scan **only** systems and networks you own or have written permission to scan.
- Check your own IP and the correct range before a network scan.
- Start with light scans, then go deeper (`-sV`, `-O`, scripts).
- Save results with `-oN` or `-oX` for reports and comparison.
- Stop services you do not need after testing.
- Do not rely only on OS and version guesses; confirm important findings.
- Combine Nmap with a vulnerability scanner for a fuller picture.

---

## 10. Conclusion and Learning Outcomes

Nmap was used to map my local machine and the virtual lab network. The basic scan found no open ports, and after starting SSH, Nmap found port 22 and identified OpenSSH 10.3p1 on Linux. Host discovery found three hosts on the lab network.

**Learning outcomes**
- Understood what Nmap is and why it is used in cybersecurity.
- Ran basic, specific-port and full-port scans.
- Used version detection, OS detection and NSE scripts.
- Saved scan results to a file.
- Performed host discovery and learned to avoid false results by using the correct range.
- Learned troubleshooting steps and responsible scanning practices.

---

## 11. References

1. Nmap Project, *Nmap Reference Guide* – https://nmap.org/book/man.html
2. Nmap Project, *Nmap Network Scanning* (official book) – https://nmap.org/book/
3. Nmap Project, *Nmap Scripting Engine* – https://nmap.org/book/nse.html
4. Kali Linux Documentation – https://www.kali.org/docs/

---

## 12. Repository Structure

```
Nmap-Network-Scanning/
├── README.md
├── Nmap_Final_Report.pdf
├── 01-nmap-version.png
├── 02-basic-scan.png
├── 03-scan-with-ssh-open.png
├── 04-service-version.png
├── 05-port-scans.png
├── 06-os-detection.png
├── 07-nse-scripts.png
├── 08-save-output.png
└── 09-host-discovery.png
```
