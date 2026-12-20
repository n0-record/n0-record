<div align="center">

<h1>
  <code>&gt;_ n0-record</code>
</h1>

<b><code>security researcher // offensive tooling · network forensics · SIEM engineering</code></b>

<br/><br/>

<a href="https://github.com/n0-record"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=800&color=00FF41&center=true&vCenter=true&width=800&height=45&lines=root%40n0-record%3A~%24+whoami;I+build+tools+to+break+things+(responsibly);I+speak+fluent+packet;if+it+has+a+login%2C+it+has+a+problem;subdomains+have+nowhere+to+hide;your+firewall+is+more+of+a+suggestion;I+read+error+logs+for+fun;sleep+is+a+deprecated+feature;I+find+bugs+by+existing+near+them" alt="Typing SVG" /></a>

<br/>

<a href="https://github.com/n0-record?tab=followers"><img src="https://img.shields.io/github/followers/n0-record?label=followers&style=flat-square&labelColor=0d1117&color=00ff41&logo=github&logoColor=00ff41" alt="followers"/></a>
<a href="https://github.com/n0-record?tab=repositories"><img src="https://img.shields.io/github/stars/n0-record?label=stars&style=flat-square&labelColor=0d1117&color=00ff41&logo=github&logoColor=00ff41" alt="stars"/></a>
<img src="https://komarev.com/ghpvc/?username=n0-record&label=profile+views&style=flat-square&color=00ff41&labelColor=0d1117" alt="profile views"/>

</div>

---

## `$ whoami`

```yaml
name:      Annexure  # aka n0-record
role:      Security Researcher & Tool Builder
focus:     [offensive tooling, recon automation, network forensics, SIEM engineering]
builds:    recon pipelines · scanners · PCAP analyzers · SIEM utilities
currently: building IngesteGuage — measuring SIEM ingestion per log source
rules:     authorized targets only. always.
motto:     "If it shouldn't be found, I'll find it."
```

---

## `$ cat ~/recon/pipeline.md`

My bug-bounty recon tools chain into one workflow. Each step's output is the next step's input:

```mermaid
flowchart LR
    T(["🎯 *.target.com"]) --> A["<b>Sub_Recon</b><br/>enumerate subdomains"]
    A --> B["<b>SUBtl_Check</b><br/>httpx probe → alive hosts"]
    B --> C["<b>Subdomain_Takeover</b><br/>test for takeovers"]
    A -.-> S["<b>SleepRecon</b><br/>throttled overnight scans"]

    classDef tool fill:#0d1117,stroke:#00ff41,color:#00ff41,stroke-width:1px
    classDef target fill:#00ff41,stroke:#00ff41,color:#0d1117
    class A,B,C,S tool
    class T target
```

---

## `$ ls ~/tools`

### 🛰️ Recon & Bug Bounty

| Tool | What it does | Stack |
|---|---|---|
| [**SUBtl_Check**](https://github.com/n0-record/SUBtl_Check) | Probes subdomain lists with ProjectDiscovery `httpx` and keeps only the live hosts, with status codes. Has a slow mode for rate-limited targets. | `Bash` `httpx` |
| [**SleepRecon**](https://github.com/n0-record/SleepRecon) | Runs scans in the background or overnight, throttled to stay within bug-bounty program rules. | `Bash` `subfinder` |
| [**Sub_Recon**](https://github.com/n0-record/Sub_Recon) <sup>fork</sup> | Wildcard subdomain recon for beginners. | `Bash` |
| [**Subdomain_Takeover**](https://github.com/n0-record/Subdomain_Takeover) <sup>fork</sup> | Tests a list of subdomains for possible takeovers. | `Python` |

### 📡 Network & Forensics

| Tool | What it does | Stack |
|---|---|---|
| [**Correlated-Threat-Analysis**](https://github.com/n0-record/Correlated-Threat-Analysis) | GUI that correlates PCAPs with Suricata/Zeek alerts to find the infected host, hostname, user account, malicious URLs and payload hashes. Optional AbuseIPDB reputation lookup and JSON export. | `Python` `pyshark` `Tkinter` |
| [**PasScan**](https://github.com/n0-record/PasScan) | Finds nearby Wi-Fi networks, captures traffic with `tshark` when connected to the target AP, and analyzes the protocol hierarchy of stored captures. | `Python` `tshark` |
| [**NetworkScanner**](https://github.com/n0-record/NetworkScanner) | Multithreaded port scanner for a single host or a whole network, with OS and service detection. | `Python` |

### 🧱 SIEM & Blue Team

| Tool | What it does | Stack |
|---|---|---|
| [**IngesteGuage**](https://github.com/n0-record/IngesteGuage) | Measures how much SIEM ingestion each log type on a host generates, using its real logs: EPS, KB/s, projected GB/day. Useful for sizing, licence estimates and finding noisy sources. Standard library only, Windows and Linux. | `Python` |
| [**FortiSIEM-Graph-Music-Synth-Wave**](https://github.com/n0-record/FortiSIEM-Graph-Music-Synth-Wave) | Tampermonkey userscript that animates FortiSIEM bar charts. | `JavaScript` |

### 🔒 Privacy & Web

| Tool | What it does | Stack |
|---|---|---|
| [**Org Redactor**](https://github.com/n0-record/Static_Sites) · [▶ live](https://domdact.netlify.app/) | Removes an organization's domains, names, handles, emails and tracking IDs from text before you share it, with a review step before copying. | `HTML` `JS` |
| [**Security News Dashboard**](https://github.com/n0-record/Static_Sites) · [▶ live](https://thecompleterss.netlify.app/) | Pulls security news feeds into one live dashboard. | `HTML` `JS` |
| [**MetdataRV**](https://github.com/n0-record/MetdataRV) | Views or removes file metadata (location, camera details, timestamps) using `exiftool`. | `Python` |
| [**Annoyance_Handler**](https://github.com/n0-record/Annoyance_Handler) | Lightweight Chrome ad blocker built on Manifest V3's Declarative Net Request API. | `JavaScript` |

<details>
<summary><b>📦 more in the lab</b></summary>
<br/>

- [**Enhancing_my_Linux**](https://github.com/n0-record/Enhancing_my_Linux): battery alert service, open-directory scraper, paste-block bypass
- [**GenDectAI**](https://github.com/n0-record/GenDectAI): voice-based gender detection experiment
- [**Static_Sites**](https://github.com/n0-record/Static_Sites): small static sites deployed on Netlify, including [MarvelARC](https://marvel-arc.netlify.app/)
- [**CodSoft**](https://github.com/n0-record/CodSoft): projects from my CodSoft internship
- [**Random-Programs**](https://github.com/n0-record/Random-Programs): Java practice programs

</details>

---

## `$ cat /etc/stack`

<table>
<tr>
<td valign="top" width="50%">

**Languages**<br/>
![Python](https://img.shields.io/badge/Python-0d1117?style=for-the-badge&logo=python&logoColor=00ff41)
![Bash](https://img.shields.io/badge/Bash-0d1117?style=for-the-badge&logo=gnubash&logoColor=00ff41)
![JavaScript](https://img.shields.io/badge/JavaScript-0d1117?style=for-the-badge&logo=javascript&logoColor=00ff41)
![Java](https://img.shields.io/badge/Java-0d1117?style=for-the-badge&logo=openjdk&logoColor=00ff41)

**Offensive**<br/>
![Kali](https://img.shields.io/badge/Kali-0d1117?style=for-the-badge&logo=kalilinux&logoColor=00ff41)
![Metasploit](https://img.shields.io/badge/Metasploit-0d1117?style=for-the-badge&logo=metasploit&logoColor=00ff41)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-0d1117?style=for-the-badge&logo=burpsuite&logoColor=00ff41)
![Nmap](https://img.shields.io/badge/Nmap-0d1117?style=for-the-badge&logoColor=00ff41)
![ProjectDiscovery](https://img.shields.io/badge/httpx_·_subfinder-0d1117?style=for-the-badge&logo=go&logoColor=00ff41)

**CTF**<br/>
![Hack The Box](https://img.shields.io/badge/Hack_The_Box-0d1117?style=for-the-badge&logo=hackthebox&logoColor=00ff41)
![TryHackMe](https://img.shields.io/badge/TryHackMe-0d1117?style=for-the-badge&logo=tryhackme&logoColor=00ff41)
![OWASP](https://img.shields.io/badge/OWASP-0d1117?style=for-the-badge&logo=owasp&logoColor=00ff41)

</td>
<td valign="top" width="50%">

**Network & Forensics**<br/>
![Wireshark](https://img.shields.io/badge/Wireshark-0d1117?style=for-the-badge&logo=wireshark&logoColor=00ff41)
![TShark](https://img.shields.io/badge/TShark_·_pyshark-0d1117?style=for-the-badge&logo=wireshark&logoColor=00ff41)
![Suricata / Zeek](https://img.shields.io/badge/Suricata_·_Zeek-0d1117?style=for-the-badge&logoColor=00ff41)

**SIEM / Blue Team**<br/>
![Splunk](https://img.shields.io/badge/Splunk-0d1117?style=for-the-badge&logo=splunk&logoColor=00ff41)
![FortiSIEM](https://img.shields.io/badge/FortiSIEM-0d1117?style=for-the-badge&logo=fortinet&logoColor=00ff41)

**Infra**<br/>
![Linux](https://img.shields.io/badge/Linux-0d1117?style=for-the-badge&logo=linux&logoColor=00ff41)
![Ubuntu](https://img.shields.io/badge/Ubuntu-0d1117?style=for-the-badge&logo=ubuntu&logoColor=00ff41)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-0d1117?style=for-the-badge&logo=raspberrypi&logoColor=00ff41)
![pfSense](https://img.shields.io/badge/pfSense-0d1117?style=for-the-badge&logo=pfsense&logoColor=00ff41)

</td>
</tr>
</table>

---

## `$ tail -f /var/log/contributions`

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/n0-record/n0-record/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/n0-record/n0-record/output/snake-light.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/n0-record/n0-record/output/snake-dark.svg" />
</picture>
</div>

---

<div align="center">

`recon → enumerate → exploit → report → repeat`

<sub>⚠️ Everything here is for authorized security testing, research and education. Only test what you own or have written permission to test.</sub>

</div>
