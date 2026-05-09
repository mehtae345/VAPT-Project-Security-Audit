# Vulnerability Assessment & Penetration Testing (VAPT) Lab
This repository contains a full security audit report where I identified and exploited network-level vulnerabilities in a controlled lab environment.

## 🛠️ Lab Setup
* **Attacker:** Kali Linux (192.168.93.4)
* **Target:** Ubuntu (192.168.93.24)

## 🚀 Attack Lifecycle
### 1. Reconnaissance (Nmap)
Used `nmap -sV` to identify open ports and service versions.
* **Discovery:** Found **Port 21** open running **ProFTPD 1.3.3c**.

### 2. Exploitation (Metasploit)
Exploited the ProFTPD 1.3.3c backdoor to gain root-level access.
* **Tool:** Metasploit Framework.
* **Payload:** `cmd/unix/reverse`
* **Result:** Successfully gained a command shell session as **root**.

### 3. Resilience Testing (DoS)
Tested the system's ability to handle flood attacks.
* **Slowloris:** Exhausted sockets using keep-alive headers.
* **Hping3:** Simulated a SYN flood with randomized sources.

## 📁 Files in this Repository
* **VAPT_Report.pdf:** Detailed documentation of the entire process.
