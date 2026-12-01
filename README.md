# SCANNING-LAB 6

# LAB 6: SCANNING
* **Name:** Jad Nafis bin Jefri
* **Student ID:** 52215226018
* **Class**: L01:B01
* **Subject:** Vulnerability Analysis
---

## LAB A: NMAP

**1.1 Environment and Local HTTP Server Setup**


<img width="624" height="232" alt="image" src="https://github.com/user-attachments/assets/b8ed25e8-587e-4194-a9da-a7d0c5468980" />

**1.2 Basic Port Scan**


<img width="624" height="320" alt="image" src="https://github.com/user-attachments/assets/398c8b05-b577-412f-b06e-67bd119d09d1" />

**1.3 Service & Version Detection (-sV)**


<img width="624" height="172" alt="image" src="https://github.com/user-attachments/assets/3ad8cf32-1da5-412b-90b0-f876613fd743" />

* Difference: Instead of guessing http-alt, Nmap sends probes to grab the service banner and identifies the exact software: SimpleHTTPServer /

**1.4 Verbose Output (-v):**


<img width="624" height="304" alt="image" src="https://github.com/user-attachments/assets/208247bc-0a54-4e4b-b041-b8e7d0ab3469" />

  * Difference: Displays real-time scanning progress, Nmap's reasoning (e.g., Discovered open port 8000/tcp on 127.0.0.1), scan timing, and packet statistics

**1.5 TCP Connect Scan (-sT):**


<img width="624" height="164" alt="image" src="https://github.com/user-attachments/assets/b2cb06c8-adeb-4921-87c1-17644d96845b" />

* Difference: Unlike the default SYN scan (-sS, which requires sudo and leaves the handshake half-open), -sT completes the full TCP 3-way handshake (SYN $\rightarrow$ SYN/ACK $\rightarrow$ ACK). It produces the same port state result (open), but is slower and noisier because the application logs the full connection.

**1.6 Top 100 common ports (-F):**


<img width="624" height="263" alt="image" src="https://github.com/user-attachments/assets/af5130a9-4b6c-4cde-8dc4-adf8a07710c7" />


**1.7 Scanning an Approved Target Site (Top 100 & 1–1000 Ports)**

* **Top 100 common ports (-F):**
  
  
  **<img width="624" height="263" alt="image" src="https://github.com/user-attachments/assets/25743a4f-48ac-414f-886d-b33f76783f33" />**

* **Ports 1 through 1000 (-p 1-1000):**
  
  
  **<img width="624" height="199" alt="image" src="https://github.com/user-attachments/assets/d97f3cd4-0ec9-4025-a8f7-2df19e7ae7c3" />**

* **Aggressive Scan (-A): Combines OS detection, version detection, script scanning, and traceroute (nmap -A -T4 scanme.nmap.org)**
  
  
  **<img width="975" height="684" alt="image" src="https://github.com/user-attachments/assets/69b2768f-2501-493c-af40-d6a9aaaff569" />**


---

## LAB B: METASPLOIT

**1.0 Launch the Metasploit console in Kali:**


<img width="433" height="451" alt="image" src="https://github.com/user-attachments/assets/5a3ad2a3-32f8-4e78-9af4-acc54c1afa0d" />

**1.2 Search for port scanning modules:**


<img width="975" height="435" alt="image" src="https://github.com/user-attachments/assets/076f81ae-4485-4abe-a447-c56566bf61aa" />

**1.3 Select the TCP SYN scanner module (auxiliary/scanner/portscan/syn):**

<img width="950" height="120" alt="image" src="https://github.com/user-attachments/assets/197dcf2e-1edf-41f2-8361-71295a5379a6" />

**1.4 View and configure the required parameters (use 127.0.0.1 for localhost, or scanme.nmap.org and run**

* **Command:** 'show option,set RHOSTS 127.0.0.1,set PORTS 8000,set THREADS 20'
* **Command:** 'Run'
  

<img width="975" height="722" alt="image" src="https://github.com/user-attachments/assets/1a56af24-c051-4f69-8ac6-7925e0907760" />

  * Is the result the same? Yes, the open ports discovered (e.g., 127.0.0.1:8000 - TCP OPEN) match Nmap's port state findings because both tools send raw TCP SYN packets and listen for SYN/ACK responses without completing the 3-way handshake
  * Metasploit's portscan/syn module is strictly a fast, multi-threaded port state checker—it only reports TCP OPEN and does not perform banner grabbing, service/version fingerprinting (-sV), or OS detection like Nmap does.



## LAB C: FILE ANALYSIS

**1.1 Analyse packet1.pcap and find the flag**


<img width="975" height="860" alt="image" src="https://github.com/user-attachments/assets/3303f397-d681-41a9-b2db-3e11ac17d673" />

**1.2 Copy the data and encode the hexadecimal to text using https://cryptii.com/pipes/hex-decoder/**

* **The text**: 'U1VDVEYyMDIze2FpX2lzX2Nvb2x9'
  

<img width="662" height="709" alt="image" src="https://github.com/user-attachments/assets/d995933e-2216-4021-9f7d-ff95fcae36cc" />

**1.3** Copy the text and decode to base64 format using https://www.base64decode.org/**

* **Flag**: 'SUCTF2023{ai_is_cool}'
  

<img width="692" height="704" alt="image" src="https://github.com/user-attachments/assets/9567e296-bb57-4129-ad99-ecedf96e5a95" />

**2.0 Analyse packet2.pcap and find the flag**

* **Find the keyword**: 'ftp-data'
  

<img width="811" height="650" alt="image" src="https://github.com/user-attachments/assets/e1a66184-5b06-4932-a5bf-df6274126377" />

**2.1 Right-click on the data packet and choose follow, then click TCP stream**


<img width="811" height="608" alt="image" src="https://github.com/user-attachments/assets/713b7a39-abfa-48c6-9845-56dfa21bea5c" />

**2.2 Copy the URL and paste it into Firefox**


<img width="975" height="200" alt="image" src="https://github.com/user-attachments/assets/4f9395cf-96af-40e9-afe9-83d0a0ddc3ab" />

**2.3 The Flag:**


<img width="975" height="459" alt="image" src="https://github.com/user-attachments/assets/45433908-9cb8-40ff-a897-b856b33cad68" />

**3.0 Interpret an Nmap Output**

**Questions**

**Q1: What can an attacker do with each port?**

* **21/tcp (ftp – vsftpd 2.3.4)**
  
  * Test for anonymous login, sniff cleartext usernames/passwords on the network, upload malicious payloads/web shells, or trigger known backdoor behavior.

* **22/tcp (ssh – OpenSSH 5.3p1)**

  * Attempt password brute-forcing or credential stuffing for remote shell access, enumerate valid accounts, or use an established session for port    forwarding/pivoting.

* **80/tcp (http – Apache 2.2.8)**

  * Browse the web application, enumerate hidden directories/files, probe for web flaws (such as SQL injection, cross-site scripting, or file upload bugs), or target web server weaknesses.

* **139/tcp (netbios-ssn) & 445/tcp (microsoft-ds)**

  * Enumerate shared folders, user accounts, or system details; capture or relay authentication hashes; or attempt remote code execution over SMB.

**Q2: What vulnerabilities are likely present based on the version?**

* **vsftpd 2.3.4 (21/tcp):**
  
  * Associated with CVE-2011-2523, a well-known compromised source backdoor that opens a listening shell when triggered during FTP authentication.
  
* **OpenSSH 5.3p1 (22/tcp)**:
  
  * An outdated release that can expose older cryptographic configurations and has been studied alongside username enumeration weaknesses such as CVE-2018-15473 (depending on exact build/patches).
  
* **Apache 2.2.8 (80/tcp)**:
  
  * An old, end-of-life HTTP server version associated with historical flaws such as CVE-2011-3192 (Apache HTTP Server byte-range denial of service) and legacy module issues.
  
* **Windows 7 SP1 SMB (139/tcp & 445/tcp):**
  
  * Windows 7 SP1 (build 7601) is end-of-life and, if unpatched with SMBv1 active, is famously associated with MS17-010 / CVE-2017-0144 (EternalBlue) remote code execution.

**Q3: Which one is the highest risk and why?**

* Primary Highest Risk: 445/tcp (microsoft-ds / SMB on Windows 7 SP1) is generally the highest overall risk because unauthenticated remote exploitation can grant high-level system control and enable rapid worm-like spread across an internal network on an unsupported operating system.
* Alternative / Co-Critical Note: 21/tcp (vsftpd 2.3.4) is also severe in lab/assessment contexts because an unauthenticated backdoor can yield a direct shell if present and reachable. State your primary choice clearly and explain why unauthenticated remote compromise + end-of-life status elevates the risk.

**Q4: What attack path can be built from this?**

1. Initial Access: Target 445/tcp (SMB) or 21/tcp (FTP) to gain initial footholds or remote command/shell access.
2. Discovery & Credential Access: Enumerate shares/users over 139/tcp and 445/tcp or inspect application/config data via 80/tcp to gather credentials or hashes.
3. Lateral Movement & Pivoting: Reuse discovered credentials or SSH keys against 22/tcp or other hosts on the network.
4. Persistence: Add a backdoor account, scheduled task, or startup entry to maintain access.

**Q5: What should be the remediation?**
* Upgrade / Decommission End-of-Life Software: Move off Windows 7 SP1 to a supported OS, upgrade Apache (2.2.8) and OpenSSH (5.3p1) to supported versions, and replace vsftpd 2.3.4 with a patched/current service.
* Disable Unneeded & Insecure Protocols: Turn off SMBv1, disable unused NetBIOS/FTP services where unnecessary, and prefer encrypted alternatives (such as SFTP over SSH rather than plaintext FTP).
* Harden Access & Firewall Rules: Restrict ports 21, 22, 80, 139, and 445 to authorized networks/hosts, enforce strong passwords or key-based authentication on SSH, and apply security updates consistently.


**4.0 Identify the OS (OS Fingerprinting) - TTL**
* Image 1 (ttl=64): Linux / Unix — Ping output from localhost shows ttl=64 with zero hops, matching a Linux/Unix host.
* Image 2 (Time to live: 255): Cisco IOS / Network Device — Wireshark ICMP detail shows Time to live: 255, matching a network router or switch stack.
* Image 3 (ttl=128): Windows — Ping reply shows ttl=128, matching a Windows host.

**5.0 Analyse the Nessus file**

<img width="1600" height="520" alt="WhatsApp Image 2026-12-02 at 00 38 41" src="https://github.com/user-attachments/assets/22800d05-816d-4adf-8a4e-fbcfcf2016f9" />


<img width="1600" height="638" alt="WhatsApp Image 2026-12-02 at 00 38 51" src="https://github.com/user-attachments/assets/1e768f9e-dce8-47b1-a890-194a7a266d87" />

**Q1: What is the affected Port number?**

* Port 8009

**Q2: What is the affected protocol?**

* TCP transport protocol running the AJP13 (Apache JServ Protocol v1.3) service (8009 / tcp / ajp13), which Nessus explicitly confirmed it exploited in the scan output.

**Q3: What is the CVSS Score of the vulnerability found?**

* CVSS v3.0 Base Score: 9.8 (Critical severity)

* CVSS v3.0 Vector: CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H

* CVSS v3.0 Temporal Score: 8.8

* CVSS v2.0 Base Score: 7.5 (Temporal: 5.9)

**Q4: Can you find any exploit related to this vulnerability?**

* Yes—Nessus lists Exploit Available: true, Exploit Ease: Exploits are available, and Exploited by Nessus: true. Public exploits and proof-of-concept (PoC) scripts are widely available for authorized security testing and lab environments:
* Metasploit Framework: Ghostcat file read/inclusion module exploiting CVE-2020-1938.
* Exploit-DB: EDB-49039 — Apache Tomcat - AJP 'Ghostcat' File Read/Inclusion (Metasploit).
* GitHub PoCs: Multiple Python scripts for testing arbitrary file read/inclusion (such as reading

**Q5: Find a CVE for this vulnerability.**

* CVE-2020-1938 (the primary Apache Tomcat "Ghostcat" AJP file read/inclusion vulnerability)

* CVE-2020-1745 (the related AJP file inclusion vulnerability in Red Hat Undertow)
























