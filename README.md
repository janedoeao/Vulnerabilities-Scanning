# Lab 6 Scanning Report

| | |
|---|---|
| **Name** | Alia Mardhiah binti Osmera |
| **Class** | B01-L01 |
| **Lab parts** | Lab A (Nmap), Lab B (Metasploit port scanning), Lab C (pcap file analysis) |

## Table of Contents

- [What is scanning?](#what-is-scanning)
  - [Environment](#environment)
  - [Targets (and permission)](#targets-and-permission)
- [Lab A: Nmap](#lab-a-nmap)
  - [Step 1: Prepare the target](#step-1-prepare-the-target)
  - [Step 2: Basic scan](#step-2-basic-scan)
  - [Step 3: Scan with different features](#step-3-scan-with-different-features)
    - [`-sV` (service version detection)](#-sv-service-version-detection)
    - [`-v` (verbose)](#-v-verbose)
    - [`-sT` (TCP connect scan)](#-st-tcp-connect-scan)
    - [Summary answer: Is there a difference?](#summary-answer-is-there-a-difference)
  - [Step 4: Scan another site](#step-4-scan-another-site)
    - [First 100 ports](#first-100-ports)
    - [Ports 1 to 1000](#ports-1-to-1000)
  - [Step 5: Other features from `nmap --help`](#step-5-other-features-from-nmap---help)
    - [`-F` (fast scan)](#-f-fast-scan)
  - [Lab A: what I learned](#lab-a-what-i-learned)
- [Lab B: Metasploit port scanning](#lab-b-metasploit-port-scanning)
  - [Step 1: Start Metasploit](#step-1-start-metasploit)
  - [Step 2: Search for port scanners](#step-2-search-for-port-scanners)
  - [Step 3: Choose the SYN scanner](#step-3-choose-the-syn-scanner)
  - [Step 4 to 6: Set the options](#step-4-to-6-set-the-options)
  - [Step 7: Run the scan](#step-7-run-the-scan)
  - [A problem I had on the way](#a-problem-i-had-on-the-way)
  - [What is the result? Is it the same as the result in Nmap?](#what-is-the-result-is-it-the-same-as-the-result-in-nmap)
- [Lab C: File analysis](#lab-c-file-analysis)
  - [Part 1: Flag in packet1.pcap](#part-1-flag-in-packet1pcap)
  - [Part 2: Transferred file in packet2.pcap](#part-2-transferred-file-in-packet2pcap)
  - [Part 3: Nmap output, TTL and Nessus](#part-3-nmap-output-ttl-and-nessus)
    - [Step 1: Open Nessus](#step-1-open-nessus)
    - [Step 2: Import the file](#step-2-import-the-file)
    - [Step 3: Read the results](#step-3-read-the-results)
    - [Step 4: Open the Ghostcat finding](#step-4-open-the-ghostcat-finding)
    - [Step 5: Look at the other Critical findings](#step-5-look-at-the-other-critical-findings)
    - [Step 6: Check how the scan was run](#step-6-check-how-the-scan-was-run)
    - [Step 7: Note the Open Port Re-check warning](#step-7-note-the-open-port-re-check-warning)
  - [Questions](#questions)
  - [Summary](#summary)
  - [Conclusion](#conclusion)
- [Overall conclusion](#overall-conclusion)

---

## What is scanning?

- After reconnaissance, scanning is the step where we actively send packets to a target to learn more. It tells us which hosts are alive, which ports are open, which services are running, and sometimes which version or OS they use. In short, it turns raw information like an IP address, into useful data like "port 22 is running OpenSSH".

### Environment

| Item | Value |
|---|---|
| Machine | Kali Linux (virtual machine) |
| Kali IP address (eth0) | 10.0.2.15 |
| Nmap | 7.991 |
| Metasploit | v6.5.7-dev |
| Python | 3.14 (used for the test web server) |
| Capture tool (Lab C) | Wireshark, Tenable Nessus |

### Targets (and permission)

I only scanned systems I was allowed to scan:
1. **My own Kali machine** (`localhost` / `10.0.2.15`), running a small web server I made myself.
2. **scanme.nmap.org**, a server the Nmap project provides for practice scanning.

---

## Lab A: Nmap

### Step 1: Prepare the target

First I updated Kali, then I built a small web server so I had a safe target. The commands were:

```bash
sudo apt update
mkdir lab && cd lab
mkdir http-server && cd http-server
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
python3 -m http.server 8000
```

**Why:** I need a service that I control. Python's `http.server` opens a web server on port 8000. I can check if Nmap finds the right result.

![Setting up the test server](images/a1-setup-server.png)

The server says `Serving HTTP on 0.0.0.0 port 8000`. `0.0.0.0` means it listens on all network interfaces of my machine. I left this terminal open, because the server stops when the terminal closes.

### Step 2: Basic scan

```bash
nmap -p 8000 localhost
```

![Basic Nmap scan](images/a2-nmap-basic.png)

Question: *What is the output?*

**Output:**
```
PORT     STATE SERVICE
8000/tcp open  http-alt
```

**Answer:** Port 8000 is **open**, and Nmap names the service `http-alt`. The host is up with very low latency (0.00051 s), and the scan finished in 0.15 seconds.

**Why or meaning:**
- `-p 8000` tells Nmap to test only port 8000. Without `-p`, Nmap scans its default 1000 most common ports.
- `open` means something accepted the connection, which is my Python server.
- `http-alt` is only Nmap's *guess*. Nmap has a list of well-known ports and their usual services, and 8000 is on the list as "alternate HTTP". It did not look at the service yet.

### Step 3: Scan with different features 

I ran the same scan with `-sV`, `-v` and `-sT`.

#### `-sV` (service version detection)

```bash
nmap -sV -p 8000 localhost
```

![Nmap -sV](images/a3-nmap-sV.png)

**Output:**
```
8000/tcp open  http  SimpleHTTPServer 0.6 (Python 3.14.10)
```
Question: *Is there a difference with the output?*

**Difference:** There is a new **version** column, and the service name changed from `http-alt` to `http`. Nmap now knows the exact software which are *SimpleHTTPServer 0.6 on Python 3.14.10*.

**Why:** With `-sV`, Nmap sends real probes to the open port and reads the reply (the banner). So it identifies what is really running, instead of guessing from the port number. This is why the scan took **6.93 seconds** instead of 0.15 seconds. It has more work to do.

**Why it matters for security:** Knowing the exact version lets an attacker or a defender look up known vulnerabilities (CVEs) for that version.

#### `-v` (verbose)

```bash
nmap -v -p 8000 localhost
```

![Nmap -v](images/a4-nmap-v.png)

**Difference:** The result table is the same `8000/tcp open http-alt`, but there is much more text about what Nmap is doing: DNS resolution, "Initiating SYN Stealth Scan", "Discovered open port 8000/tcp", and packet counts `Raw packets sent: 1 (44B) | Rcvd: 2 (88B)`.

**Why:** `-v` only increases the amount of information shown. It does not change the scan itself.

**Interesting point:** The verbose output says **SYN Stealth Scan**. So even when I did not choose a scan type, Nmap used the SYN scan. Nmap's default is a SYN scan when it has permission to send raw packets, and a TCP connect scan when it does not.

#### `-sT` (TCP connect scan)

```bash
nmap -sT -p 8000 localhost
```

![Nmap -sT](images/a5-nmap-sT.png)

**Difference:** The result is the same which is port 8000 open, `http-alt`, and it finished in 0.05 seconds.

**Why:** `-sT` completes the **full TCP 3-way handshake** which are SYN, then SYN/ACK, then ACK with the port, and then closes the connection. A SYN scan (`-sS`) stops half-way which mean it sends SYN, gets SYN/ACK, and then sends RST without finishing. So:

| Scan | How it works | Needs raw packets (root)? | Noise |
|---|---|---|---|
| `-sS` SYN (half-open) | SYN → SYN/ACK → RST | Yes | Less (the connection is never completed) |
| `-sT` TCP connect | SYN → SYN/ACK → ACK (full) | No | More (the application can log the connection) |

#### Summary answer: Is there a difference?

| Command | Port state | New information | Speed |
|---|---|---|---|
| `-p 8000` (basic) | open | Service guessed from the port number (`http-alt`) | 0.15 s |
| `-sV` | open | **Real service and version** (SimpleHTTPServer 0.6, Python 3.14.10) | 6.93 s (slowest) |
| `-v` | open | None, but **more text** about how the scan works | 0.08 s |
| `-sT` | open | None, but **a different method** (full handshake) | 0.05 s |

**Conclusion:** The port state is the same in every scan (open). Only `-sV` gives new information about the target. `-v` changes how much I can see, and `-sT` changes how the port is checked.

### Step 4: Scan another site

For this part I used **scanme.nmap.org**, the server that Nmap provides for testing.

#### First 100 ports

```bash
nmap --top-ports 100 scanme.nmap.org
```

![Top 100 ports on scanme.nmap.org](images/a7-scanme-top100.png)

**Result:** Port **22 (ssh)** and port **80 (http)** are open. Some ports such as 21, 23, 110, 111 and 8080 are *closed*. The other 90 ports are *filtered* which mean no response. The scan took 3.71 seconds.

**Why `--top-ports 100`:** It scans the 100 most commonly used ports, not ports 1 to 100. It is a quick way to check the likely services first.

#### Ports 1 to 1000

My first scan of ports 1-1000 with the default settings was very slow. Nmap showed this warning:

```
Warning: 45.33.32.156 giving up on port because retransmission cap hit (10).
```

**Why it was slow:** Most ports on scanme are **filtered**. A firewall silently drops the packets instead of replying. Nmap cannot tell if a packet was lost or dropped, so it sends the probe again, waits, and repeats up to 10 times for each port. With so many silent ports, the scan takes a long time.

Later on, I made it faster with these options:

```bash
nmap -T4 -n --max-retries 1 -p 1-1000 scanme.nmap.org
```

| Option | Meaning |
|---|---|
| `-T4` | Faster timing template |
| `-n` | Skip DNS lookups |
| `--max-retries 1` | Retry only once, so silent ports do not delay the scan |

![Ports 1-1000 on scanme.nmap.org](images/a6-scanme-1-1000.png)

**Result:** Only **22/tcp (ssh)** and **80/tcp (http)** are open. The other **998 ports are filtered**. The scan finished in **9.71 seconds**.

**Meaning:** The server exposes only SSH (remote login) and HTTP (web), which is a small attack surface. The firewall hides everything else by dropping packets. Dropping is also slower for a scanner than rejecting, which is part of how a firewall protects the server.

### Step 5: Other features from `nmap --help`

#### `-F` (fast scan)

```bash
nmap -F scanme.nmap.org
```

![Nmap -F](images/a9-scanme-F.png)

**Result:** Ports **22 (ssh)** and **80 (http)** are open. Several well-known ports are *filtered*: 25 (smtp), 135 (msrpc), 139 (netbios-ssn), 445 (microsoft-ds), and others. 88 ports are closed. The scan took 6.32 seconds.

**Why:** `-F` scans only the top 100 ports, so it is a fast way to get a first picture. The risk is that it misses services on unusual ports.

**Note:** `-F` and `--top-ports 100` use the same list of 100 ports. The two results list some ports as *closed* and some as *filtered* in different ways, because firewall responses and network conditions change between runs. So the exact table can look different each time. The important result stayed the same: 22 and 80 are open.

### Lab A: what I learned

- A basic scan tells me **whether** a port is open. `-sV` tells me **what** is running on it.
- The scan type (`-sT` vs `-sS`) changes how the target sees the scan, not what the port state is.
- Filtered ports (firewall drops) make scans slow, and options like `-T4` and `--max-retries` help.
- Only 2 ports were open on scanme.nmap.org, so the server's attack surface is small.

---

## Lab B: Metasploit port scanning

**What is Metasploit?** It is a large framework used for penetration testing. It has many *modules*. The `auxiliary/scanner` modules do scanning and information gathering and do not exploit anything. 

### Step 1: Start Metasploit

```bash
sudo msfconsole
```

![msfconsole started](images/b1-msfconsole.png)

I used `sudo` because some scanner modules need raw network access. The prompt `msf >` means Metasploit is ready.

### Step 2: Search for port scanners

```text
search portscan
```

![search portscan](images/b2-search-portscan.png)

The search shows several scanners: `ftpbounce`, `xmas`, `ack`, `tcp`, `syn` and others. The ones that scan TCP ports in a general way are:

| Module | What it does |
|---|---|
| `portscan/syn` | TCP SYN scan (half-open, "stealthy") |
| `portscan/tcp` | TCP connect scan (full handshake) |
| `portscan/ack` | ACK scan to map firewall rules |
| `portscan/xmas` | "Xmas" scan with unusual TCP flags |

### Step 3: Choose the SYN scanner

```text
use 6
```
- Number 6 was `auxiliary/scanner/portscan/syn` in my search result.

![use SYN module](images/b3-use-syn.png)

**Why SYN:** The lab asks for the SYN scan, because it is a stealthy way to find open TCP ports. It sends SYN, reads the reply, and never completes the connection.

### Step 4 to 6: Set the options

I used the **same target and port as in Nmap**: my own Kali machine, port 8000. The server listens on `0.0.0.0`, so it can be reached on `127.0.0.1` and also on my Kali IP address `10.0.2.15`.

```text
set RHOSTS 10.0.2.15
set PORTS 8000
set THREADS 20
show options
```

![Setting the options](images/b4-set-options.png)
![show options](images/b5-show-options.png)

| Option | Meaning | Value |
|---|---|---|
| `RHOSTS` | The target host(s) | 10.0.2.15 |
| `PORTS` | Ports to scan | 8000 |
| `THREADS` | How many scans run at the same time (the lab asks for 20) | 20 |

### Step 7: Run the scan

I used the **TCP connect module** (`portscan/tcp`), which opens a normal connection through the operating system and does not need packet capture:

```text
use auxiliary/scanner/portscan/tcp
set RHOSTS 10.0.2.15
set PORTS 8000
set THREADS 20
run
```

![TCP module result](images/b6-tcp-run-result.png)

**Result:**
```
[+] 10.0.2.15       - 10.0.2.15:8000 - TCP OPEN
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

### A problem I had on the way

When I tried to start the Python server a second time, I got `OSError: [Errno 98] Address already in use`.

![Address already in use](images/b0-address-in-use.png)

**Why:** The first server was still running and was using port 8000. Only one program can listen on a port at a time. It also showed that the port was already open, so I used the server that was already running.

### *What is the result? Is it the same as the result in Nmap?*

**Result:** Metasploit's TCP scan reported **`10.0.2.15:8000 - TCP OPEN`**.

**Is it the same as Nmap?** 
- Yes, the **final result is the same**. Both tools found that **port 8000 is open** on my Kali machine. Nmap used `localhost`, and Metasploit used `10.0.2.15`. These are two addresses of the same machine and the same server.

But there are differences between the tools:

| | Nmap | Metasploit (`portscan/syn` and `portscan/tcp`) |
|---|---|---|
| Port 8000 found open | Yes | Yes with the TCP module. The SYN module showed nothing in my VM. |
| Service name | Yes (`http-alt`), and the exact version with `-sV` (SimpleHTTPServer 0.6) | No, it only says `TCP OPEN` |
| Shows closed/filtered ports | Yes, in the table | No, it only lists open ports |
| Extra features | OS detection (`-O`), scripts, traceroute (`-A`) | A simple scanner. It is made to feed the larger framework (choosing exploits). |
| Speed in my test | Very fast | Fast, but needs more steps to set up |

**Conclusion:** Both tools use the same idea (TCP connection attempts), so they find the same open port. Nmap gives more detail about the target, and Metasploit's scanner is a simple helper inside a bigger framework. The SYN module also depends on packet capture, which is less reliable in a virtual machine than the TCP module.

---

## Lab C: File analysis

The files are `packet1.pcap`, `packet2.pcap` and `Network_Scan.nessus`.

### Part 1: Flag in packet1.pcap

In Wireshark, normal ping packets are 98 bytes long, but **packet 37** is only 70 bytes. It is an ICMP echo **reply** from 172.24.20.31 with no matching request, and it carries this data: `U1VDVEYyMDIze2FpX2lzX2Nvb2x9`.

![Packet 37 in Wireshark](images/c1-packet1-icmp-flag.png)

It looks like base64, so I decoded it:

```bash
echo U1VDVEYyMDIze2FpX2lzX2Nvb2x9 | base64 -d
```

![Packet 37 in Wireshark-1](images/decode-metasploit.png)

**Flag:** `SUCTF2023{ai_is_cool}`

**Why:** This is an ICMP covert channel. Data is hidden inside ping packets, because many firewalls allow ping traffic.

### Part 2: Transferred file in packet2.pcap

With the filter `ftp || ftp-data`, the traffic shows an anonymous FTP login and a download of `global_thermonuclear_war.gamerules.txt`. Following the TCP stream of the data channel shows the file content:

```
https://tinyurl.com/yr5zprz4
```

![Packet in Wireshark](images/c2-packet2-icmp-flag.png)
![Packet in Wireshark code](images/c2-packet2-result.png)

**Result of the link:** [write here what the page shows when you open it]

The chat messages on port 4444 and ports 8888 to 10112 look like movie dialogue and decoy traffic.

Then i decode it using a website: www.dcode.fr/tic-tac-toe-cipher 
And got the result which is **EXMACHINAAVA** or **EX MACHINA AVA**

![Packet in Wireshark flag](images/c2-packet2-flag.png)

### Part 3: Nmap output, TTL and Nessus

#### Step 1: Open Nessus

**How:**
1. Start the Nessus service on your computer.
2. Open `https://localhost:8834` in the browser and log in

!! Im using a student email to get a free access using this tools

#### Step 2: Import the file

**How:**
1. Go to **My Scans**.
2. Click **Import** (top right).
3. Choose `Network_Scan.nessus` and click **Open**.
4. A scan called **My Basic Network Scan** appears in the list.

**Why import?** The file already has all the results inside (ports, services, risks). Import lets you use Nessus's screens and filters, which are easier than reading raw XML.

![nessus](images/nessus-scan.png)

#### Step 3: Read the results

Open the scan. You will see three tabs:

| Tab | What it shows | Why it matters |
|---|---|---|
| **Hosts** | The target IP and its overall risk | Confirms which machine was scanned |
| **Vulnerabilities** | All findings sorted by severity | The main place to work |
| **Scan details** (or the info plugin) | Settings and time | Evidence of how the scan ran |

**Result:** **9 Critical, 7 High, 30 Medium, 6 Low, 131 Info.**

**How to read the colors:**

| Color | Severity | Meaning |
|---|---|---|
| Red | Critical | Fix first, an attacker can take over |
| Orange | High | Serious |
| Yellow | Medium | Fix later |
| Green | Low | Small risk |
| Blue | Info | Information only |

**Why look at severity first?** 
- There are 183 items. A good analyst fixes the Critical ones first, because they give the most danger for the least effort.

![nessus1](images/nessus-scan-1.png)

#### Step 4: Open the Ghostcat finding

**How:** In the **Vulnerabilities** tab, search for `Ghostcat` and click it.

| Item | Detail |
|---|---|
| Plugin | 134862, Apache Tomcat AJP Connector Request Injection (Ghostcat) |
| Port | 8009/tcp (AJP connector) |
| Severity | High |
| CVSS v3 / v2 | 9.8 / 7.5 |
| CVEs | CVE-2020-1938, CVE-2020-1745 |

**What it means:** 
- An attacker with no login can read files from the web app. If the server allows file upload, the attacker could upload JSP code and run commands on the server.

**Evidence from Nessus:** 
- The plugin output says Nessus was able to exploit the issue. It sent an AJP request and got back the `WEB-INF/web.xml` file.

**Fix:** 
- Require authorization on the AJP connector, or upgrade Tomcat to 7.0.100, 8.5.51, 9.0.31 or later.

**Why it is easy to miss:** 
- Port 8009 is the AJP door, not the normal web door (8180). Many people protect only the web door and forget the AJP door.

![nessus2](images/nessus-scan-2.png)
![nessus2](images/nessus-scan-3.png)

#### Step 5: Look at the other Critical findings

| Finding | Port | Why it is dangerous |
|---|---|---|
| NFS exported share (`/ *`) | 2049 | The whole root folder is shared with everyone |
| Bind shell backdoor | 1524 | A root shell waits with no login |
| UnrealIRCd backdoor | 6667 | A known backdoor, running as root |
| VNC password `password` | 5900 | Anyone can log in with a weak password |
| Debian weak SSH/SSL keys | 22, 25, 5432 | The keys can be guessed |

#### Step 6: Check how the scan was run

Open the plugin **Nessus Scan Information** (plugin 19506). It shows:

| Setting | Value |
|---|---|
| Scanner | Nessus Home 8.15.2 |
| Policy | Basic Network Scan |
| Credentialed checks | no |
| Safe checks | yes |
| CGI scanning / web application tests | disabled |
| Scan time | 522 seconds |

**Why this matters:** This tells how much to trust the result. The scan was **uncredentialed**, so Nessus only saw the outside of the machine. It could not check installed packages from the inside, so a real login would probably find even more problems.

#### Step 7: Note the Open Port Re-check warning

Plugin 10919 says ports **5432** and **25** were open at the start but closed later. The scan may have frozen these services.

### Questions

What is the affected Port number?

-> 8009 (the Apache JServ Protocol / AJP connector port).

What is the Affected protocol?

-> TCP (carrying the AJP — Apache JServ Protocol — connector traffic).

What is the CVSS Score of vulnerability found?

-> CVSS v3: 9.8CVSS v2: 7.5

Can you find any exploit related to this vulnerability?

-> Yes. Ghostcat is widely known and has public proof-of-concept (PoC) and exploit scripts such as Python scripts exploiting AJP file inclusion/read and, when paired with an upload vector, JSP remote code execution.

Find CVE for this vulnerability.

-> CVE-2020-1938 and CVE-2020-1745 as listed in my Ghostcat finding details.

### Summary

| Part | What I did | Result |
|---|---|---|
| 1 | Filtered `icmp && data.len != 56`, decoded Base64 | Flag `SUCTF2023{ai_is_cool}` |
| 2 | Followed the FTP data stream | File `global_thermonuclear_war.gamerules.txt` |
| 3 | Imported `Network_Scan.nessus` into Nessus | 9 Critical, 7 High, 30 Medium, 6 Low, 131 Info |

### Conclusion

I found the flag by looking for the one packet that was different from the normal ones, then decoded it with Base64. I found the transferred file by following the FTP stream, and I saw that FTP shows everything in clear text. In Nessus, I imported the saved scan and checked the severity levels, the Ghostcat finding and the scan settings. The main lesson is to look for what is different, and to check how a scan was run before trusting its results.

---

## Overall conclusion

In this lab I used two scanners and one file analysis task. Nmap and Metasploit both found the open port on my own web server, but Nmap gave much more information about the service. I also learned that scan type, timing and the environment (a VM and a firewall) change the speed and sometimes the result. The biggest lesson is that a scan only shows what is exposed. Open ports with old software versions are what makes a system easy to attack, so these services should be patched, replaced or blocked.
