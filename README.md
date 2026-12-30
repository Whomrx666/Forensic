# FORENSIC v5.0
![forensic preview](forensic.jpg)

<p align="center">
  <strong>Advanced Digital Forensics CLI for Termux (No Root) – 33 Real Modules</strong><br>
  <em>"Uncover the evidence hidden in every byte." – Mr.X</em>
</p>

## Introduction
**FORENSIC v5.0** is an advanced digital forensics and incident response framework built for security researchers, forensic analysts, and ethical hackers. It features **33 real operational modules** (30 Core + 3 Power Tools) performing genuine binary parsing, cryptographic hashing, SQLite database inspection, Shannon entropy & Chi-Square randomness testing, IOC extraction, JPG carving, polyglot detection, multi-threaded port scanning, and automated file triage with heuristic risk scoring. With its adaptive cyberpunk neon box-art interface, session counter, and built-in help guide, NEONFORENSIC runs smoothly on **Termux (Android)**, Linux, Windows, and macOS—**no root required**.

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python -y
$ git clone https://github.com/Whomrx666/Forensic.git
$ cd Forensic
$ python3 install.py
```

> **Note:** `Pillow` is optional and only required for Module 5 (EXIF Data Extraction). Module 8 (MX DNS lookup) uses `dig` if available, and Module 9 (Network Interfaces) uses `ip addr` or `ifconfig`.

## Run manually
```bash
$ python3 forensic.py
```

## Features
- **33 Real Forensics Modules** – 30 core analysis tools plus 3 Power Tools (Auto Triage, IOC Hunter, Folder Manifest).
- **Adaptive Cyberpunk Box UI** – Auto-adjusts box width and text wrapping to any terminal width (`wcwidth`/Unicode-aware).
- **Auto Triage & Risk Scoring** – Scans a file automatically for type mismatch, high entropy, embedded signatures, and secrets, producing a `0–100` heuristic risk bar.
- **IOC Hunter** – Extracts URLs, Emails, IPv4 addresses, AWS Keys, Google API Keys, JWTs, and Private Keys (auto-redacted).
- **Binary & Cryptographic Analysis** – MD5/SHA1/SHA256 hashing, magic bytes, ASCII strings, hex dump, Shannon entropy, Chi-Square randomness test, polyglot detection, and JPG carving.
- **SQLite Database Forensics** – List tables and preview table rows safely.
- **Network & Web Artifacts** – Multi-threaded port scanner (100 workers, custom ranges), DNS lookup, network interfaces, URL parser, MAC OUI vendor lookup, HTTP header parser, and User-Agent parser.
- **Folder Manifest & Duplicate Finder** – Recursively hashes all files in a directory with SHA256 and exports a CSV manifest while detecting duplicates.
- **Session Summary & Stylish Quit Screen** – Tracks executed modules and errors, displayed on exit with a neon ASCII art screen.
- **Built-in Interactive Help** – Press `H` in the menu to view detailed explanations and usage for every module.
- **Termux Optimized** – Lightweight, pure Python standard library (plus optional Pillow), works without root.

## Menu Options
| Key | Option | Description |
|-----|--------|-------------|
| `1–30` | Core Modules | Select any individual forensic module |
| `31–33` | Power Tools | Auto Triage, IOC Hunter, Folder Manifest |
| `H` | Help / Guide | Show module descriptions and how-to guides |
| `Q` | Quit / Exit | Exit gracefully with a session summary screen |

## Modules Overview

###  Power Tools
| #  | Module | Description |
|----|--------|-------------|
| 31 | Auto Triage | Automated scan: SHA256, true type vs extension mismatch, entropy, embedded signatures, IOC counts, and heuristic risk score (`0–100`) |
| 32 | IOC Hunter | Extract URLs, Emails, IPv4, AWS Keys, Google Keys, JWTs, and Private Keys from a file |
| 33 | Folder Manifest | Recursively hash all files (SHA256), detect duplicates, and save manifest to CSV |

###  File Analysis
| #  | Module | Description |
|----|--------|-------------|
| 01 | File Metadata | File size, modification time, access time, and permissions |
| 02 | Hash Generator | Compute MD5, SHA1, and SHA256 hashes |
| 03 | String Extractor | Extract printable ASCII strings with configurable minimum length |
| 04 | Magic Bytes | Identify true file type from header signatures |
| 05 | EXIF Data | Extract image EXIF metadata (requires Pillow) |
| 11 | PDF Meta | Parse PDF header metadata (`/Title`, `/Author`, `/Creator`) |
| 24 | Hex Dump | Display first 256 bytes in adaptive hex + ASCII view |
| 25 | ZIP Structure | List ZIP contents, file count, and detect corrupt entries |

###  Threat & Stego
| #  | Module | Description |
|----|--------|-------------|
| 10 | Stego Entropy | Calculate Shannon entropy to detect encrypted/stego payloads (`> 7.5` suspicious) |
| 13 | Hash DB Check | Compare file SHA256 against a JSON hash database |
| 18 | Encrypt Detect | Chi-Square randomness test to distinguish encrypted vs structured data |
| 26 | Polyglot Detect | Detect multiple embedded file signatures (JPEG/PDF/ZIP/PNG/ELF) |
| 27 | Freq Analysis | Top 5 letter frequency analysis on text files |
| 29 | JPG Carver | Carve complete JPG structures (`FF D8 FF` to `FF D9`) from raw dumps |

###  Network & Web
| #  | Module | Description |
|----|--------|-------------|
| 07 | Port Scanner | Multi-threaded TCP port scan (100 workers) with custom port/range support |
| 08 | DNS Lookup | Resolve A record and optional MX records via `dig` |
| 09 | Net Interfaces | Display local network interfaces via `ip addr` or `ifconfig` |
| 15 | URL Parser | Break down scheme, host, path, and query parameters |
| 19 | MAC Lookup | Resolve vendor/OUI from a MAC address |
| 23 | HTTP Header Parse | Parse raw HTTP request/response headers from a text file |
| 28 | UA Parser | Detect browser and OS from a User-Agent string |

###  Data & Utility
| #  | Module | Description |
|----|--------|-------------|
| 06 | Log Parser (IP) | Extract all unique IPv4 addresses from a log file |
| 12 | Timeline | Show last 15 modified files in a directory chronologically |
| 14 | Base64 Decode | Decode Base64 strings to plain text |
| 16 | JSON Viewer | Pretty-print JSON file content (up to 500 chars) |
| 17 | CSV Viewer | Preview the first 5 rows of a CSV file |
| 20 | Export Report | Export session report as JSON or CSV |
| 21 | SQLite Table List | List all tables in an SQLite database |
| 22 | SQLite Preview | Preview the first 5 rows of a specific SQLite table |
| 30 | Pass Strength | Evaluate password strength (`0–6` score with level rating) |

## Instructions
1. **Install** dependencies using the commands above.
2. **Run** `python3 forensic.py` to launch NEONFORENSIC.
3. **Wait for boot animation** – All modules load automatically.
4. **Select a module** – Enter a number (`1–33`), `H` for Help, or `Q` to Quit.
5. **Provide input** – Each module prompts for the required file path, target, or string inside a styled `INPUT` box.
6. **Review results** – Output is rendered in color-coded neon boxes (`MAGENTA`/`CYAN`/`GREEN`/`RED`).
7. **Press Enter** to continue after each module or help page.
8. **Exit** – Press `Q` or `Ctrl+C` to view the Session Summary and quit safely.

## Observation
This tool is intended for **educational, research, and authorized digital forensics purposes only**. Analyzing files, databases, networks, or systems you do not own or have explicit written permission to inspect is illegal and unethical. The author assumes **no responsibility** for any misuse, data loss, damage, or legal consequences arising from the use of this tool. Always obtain proper authorization before conducting any forensic investigation.

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=google-chrome)](https://whomrx.pages.dev)<br>
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)<br>
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)<br>
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)<br>
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)<br>
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)<br>
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)<br>
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)<br>
[![Bot](https://img.shields.io/badge/BOT-VISIT-red?style=for-the-badge&logo=probot)](https://whomrx-bot.pages.dev)<br>
[![Market](https://img.shields.io/badge/MARKET-VISIT-red?style=for-the-badge&logo=shopify)](https://whomrx-market.pages.dev)

**If you want to donate, click on the button**<br>
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-NeonForensic-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>