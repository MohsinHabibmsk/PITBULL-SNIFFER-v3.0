# 🐕 PITBULL SNIFFER - NETWORK PREDATOR v3.0

![Banner](https://via.placeholder.com/800x200/8B0000/FFFFFF?text=PITBULL+SNIFER)  
*(Replace with a screenshot of the banner + live sniffing if you add one later)*

**A powerful, stylish, and easy-to-use network packet sniffer** with dramatic ASCII art and colored output. Perfect for learning, debugging, or ethical network analysis.

## ✨ Features

- **10 Hunting Modes**: TCP, DNS, UDP, HTTPS, HTTP (with POST body detection), SSH, SMB, RDP, FTP, or **ALL interesting ports** (recommended)
- Real-time colored output with timestamps
- Automatic HTTP request parsing (GET/POST + Host + URL)
- DNS query display
- Saves captured packets to **.pcap** file (open with Wireshark)
- Beautiful Pitbull-themed banner with typing effect
- Ctrl+C → auto-save option

## ⚠️ Important Warnings

- **Run as Administrator** (required for raw packet capture)
- **Use only on networks you own or have explicit permission** to monitor
- This tool is for **educational, debugging, and authorized security testing** only
- Unauthorized packet sniffing may be illegal in your country

## 📋 Requirements

- Python 3.8+
- `scapy`
- `colorama`

```bash
pip install scapy colorama
