# SCANNING-LAB 6

# LAB 6: SCANNING
* **Name:** Jad Nafis bin Jefri
* **Student ID:** 52215226018
* **Class**: L01:B01
* **Subject:** Vulnerability Analysis
---

## 1. LAB A: NMAP

**1.1 Environment and Local HTTP Server Setup**

<img width="624" height="232" alt="image" src="https://github.com/user-attachments/assets/b8ed25e8-587e-4194-a9da-a7d0c5468980" />

**1.2 Basic Port Scan**

<img width="975" height="320" alt="image" src="https://github.com/user-attachments/assets/398c8b05-b577-412f-b06e-67bd119d09d1" />

**1.3 Service & Version Detection (-sV)**

<img width="624" height="172" alt="image" src="https://github.com/user-attachments/assets/3ad8cf32-1da5-412b-90b0-f876613fd743" />

**1.4 Verbose Output (-v):**

<img width="624" height="304" alt="image" src="https://github.com/user-attachments/assets/208247bc-0a54-4e4b-b041-b8e7d0ab3469" />

  * Difference: Instead of guessing http-alt, Nmap sends probes to grab the service banner and identifies the exact software: SimpleHTTPServer /

**1.5 TCP Connect Scan (-sT):**

<img width="624" height="164" alt="image" src="https://github.com/user-attachments/assets/b2cb06c8-adeb-4921-87c1-17644d96845b" />

* Difference: Displays real-time scanning progress, Nmap's reasoning (e.g., Discovered open port 8000/tcp on 127.0.0.1), scan timing, and packet statistics.

**1.6 Top 100 common ports (-F):**

<img width="624" height="263" alt="image" src="https://github.com/user-attachments/assets/af5130a9-4b6c-4cde-8dc4-adf8a07710c7" />

* Difference: Unlike the default SYN scan (-sS, which requires sudo and leaves the handshake half-open), -sT completes the full TCP 3-way handshake (SYN $\rightarrow$ SYN/ACK $\rightarrow$ ACK). It produces the same port state result (open), but is slower and noisier because the application logs the full connection.

**1.7 Scanning an Approved Target Site (Top 100 & 1–1000 Ports)**

* **Top 100 common ports (-F):**
  
  **<img width="624" height="263" alt="image" src="https://github.com/user-attachments/assets/25743a4f-48ac-414f-886d-b33f76783f33" />**

* **Ports 1 through 1000 (-p 1-1000):**
  
  **<img width="624" height="199" alt="image" src="https://github.com/user-attachments/assets/d97f3cd4-0ec9-4025-a8f7-2df19e7ae7c3" />**

* **Aggressive Scan (-A): Combines OS detection, version detection, script scanning, and traceroute (nmap -A -T4 scanme.nmap.org)**
  
  **<img width="975" height="684" alt="image" src="https://github.com/user-attachments/assets/69b2768f-2501-493c-af40-d6a9aaaff569" />**


---

## 2. LAB B: METASPLOIT

**2.1 Launch the Metasploit console in Kali:**

<img width="433" height="451" alt="image" src="https://github.com/user-attachments/assets/5a3ad2a3-32f8-4e78-9af4-acc54c1afa0d" />

**2.2 Search for port scanning modules:**

<img width="975" height="435" alt="image" src="https://github.com/user-attachments/assets/076f81ae-4485-4abe-a447-c56566bf61aa" />

**2.3 Select the TCP SYN scanner module (auxiliary/scanner/portscan/syn):**

<img width="950" height="120" alt="image" src="https://github.com/user-attachments/assets/197dcf2e-1edf-41f2-8361-71295a5379a6" />

**2.4 View and configure the required parameters (use 127.0.0.1 for localhost, or scanme.nmap.org and run**

* **Command:** 'show option,set RHOSTS 127.0.0.1,set PORTS 8000,set THREADS 20'
* **Command:** 'Run'

<img width="975" height="722" alt="image" src="https://github.com/user-attachments/assets/1a56af24-c051-4f69-8ac6-7925e0907760" />

  * Is the result the same? Yes, the open ports discovered (e.g., 127.0.0.1:8000 - TCP OPEN) match Nmap's port state findings because both tools send raw TCP SYN packets and listen for SYN/ACK responses without completing the 3-way handshake
  * Metasploit's portscan/syn module is strictly a fast, multi-threaded port state checker—it only reports TCP OPEN and does not perform banner grabbing, service/version fingerprinting (-sV), or OS detection like Nmap does.



## 3. LAB C: 












