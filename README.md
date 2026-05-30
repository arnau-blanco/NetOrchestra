# NetOrchestra 🎼

> **A web-based platform that orchestrates a full ARP Spoofing + Man-in-the-Middle attack — and demonstrates how a VPN renders it completely useless.**

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-009688)
![Scapy](https://img.shields.io/badge/Scapy-2.5%2B-orange)
![License](https://img.shields.io/badge/license-MIT-green)

---

## What is NetOrchestra?

NetOrchestra is a cybersecurity proof-of-concept built for a university project on Network Architecture. It provides a clean, visual web dashboard that controls a real ARP Spoofing attack against a victim machine on a local network — no terminal required.

The goal is to demonstrate two things:

1. **How easy it is to intercept unencrypted traffic** on a LAN using ARP Spoofing
2. **How a VPN completely neutralizes the attack** — even when the attacker is still active

---

## Demo

| Phase | What happens |
|-------|-------------|
| 🔴 **Attack ON** | Kali poisons Ubuntu's ARP cache. All HTTP traffic is intercepted and visible in Wireshark |
| 🟢 **VPN ON** | WireGuard tunnel activated on Ubuntu. Wireshark now shows only encrypted UDP — nothing readable |
| ⬛ **Attack STOP** | NetOrchestra dashboard stops the attack cleanly |

---

## Architecture

```
┌─────────────────────┐         REST API          ┌──────────────────────────┐
│   Windows (Chrome)  │ ──────────────────────── ▶ │   Kali-Attacker          │
│   Dashboard         │   http://192.168.222.128   │   FastAPI + Uvicorn      │
│   HTML / CSS / JS   │          :8000             │   Scapy (real ARP pkts)  │
└─────────────────────┘                            └──────────┬───────────────┘
                                                              │  eth0
                                                              │  ARP Spoofing
                                                   ┌──────────▼───────────────┐
                                                   │   VMware NAT Network     │
                                                   │   192.168.222.0/24       │
                                                   │                          │
                                                   │  Kali    .128 (attacker) │
                                                   │  Ubuntu  .129 (victim)   │
                                                   │  Gateway .2              │
                                                   └──────────────────────────┘
```

### Three-layer design

| Layer | Stack | Role |
|-------|-------|------|
| **Frontend** | HTML + CSS + JavaScript | Dashboard with START/STOP controls and real-time log |
| **Backend** | Python · FastAPI · Scapy | REST API that crafts and sends real ARP packets |
| **Network** | VMware NAT · 2 VMs | Isolated lab environment for safe demonstration |

---

## How ARP Spoofing Works

ARP (Address Resolution Protocol) maps IP addresses to MAC addresses on a LAN. It has **no authentication** — any device can send a fake ARP reply claiming to be someone else.

NetOrchestra exploits this by:

1. Sending fake ARP replies to the **victim** → "The gateway's MAC is mine"
2. Sending fake ARP replies to the **gateway** → "The victim's MAC is mine"
3. Enabling **IP forwarding** on Kali so the victim keeps connectivity
4. All traffic now flows through Kali — the Man-in-the-Middle

```
BEFORE:
  Ubuntu (victim) ──────────────────▶ Gateway (real MAC)

AFTER ARP Spoofing:
  Ubuntu (victim) ──▶ Kali (attacker) ──▶ Gateway
                         👁️ sees everything
```

### ARP Cache — poisoned

```
# Before attack (Ubuntu)
192.168.222.2    ether  00:50:56:e2:0b:b0   ← Gateway real MAC
192.168.222.128  ether  00:0c:29:19:60:fd   ← Kali real MAC

# After attack (Ubuntu)
192.168.222.2    ether  00:0c:29:19:60:fd   ← Now points to Kali ⚠️
192.168.222.128  ether  00:0c:29:19:60:fd   ← Same MAC = MITM active
```

---

## The Defense — WireGuard VPN

With WireGuard active on Ubuntu, all traffic is encrypted inside a UDP tunnel. The ARP Spoofing attack is **still running** — but it becomes completely useless.

```
# Wireshark on Kali — WITHOUT VPN
Source           Destination      Protocol  Info
192.168.222.129  192.168.222.128  HTTP      GET / HTTP/1.1        ← readable ⚠️
192.168.222.128  192.168.222.129  HTTP      HTTP/1.0 200 OK       ← readable ⚠️

# Wireshark on Kali — WITH VPN active
Source           Destination      Protocol   Info
192.168.222.129  192.168.222.128  WireGuard  Transport Data       ← encrypted ✅
192.168.222.128  192.168.222.129  WireGuard  Handshake Response   ← encrypted ✅
```

> *"The difference between secure and insecure is one layer of encryption."*

---

## Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| Python | 3.10+ | Backend language |
| FastAPI | 0.100+ | REST API framework |
| Uvicorn | 0.23+ | ASGI server |
| Scapy | 2.5+ | Craft and send ARP packets |
| WireGuard | 1.0+ | VPN tunnel for defense demo |
| Wireshark | 4.x | Network traffic analysis |
| VMware Workstation | 17+ | Isolated lab environment |
| Kali Linux | 2024+ | Attacker VM |
| Ubuntu | 26.04 | Victim VM |

---

## Project Structure

```
netorchestra/
├── main.py                          # FastAPI backend — ARP Spoofing engine
├── netorchestra_dashboard.html      # Web dashboard (frontend)
├── README.md                        # This file
└── docs/
    ├── screenshots/
    │   ├── dashboard_attacking.png  # Dashboard with attack active
    │   ├── arp_before.png           # ARP table before attack
    │   ├── arp_after.png            # ARP table poisoned
    │   ├── wireshark_http.png       # HTTP traffic intercepted
    │   └── wireshark_vpn.png        # Encrypted WireGuard traffic
    └── architecture_diagram.png
```

---

## Getting Started

### Requirements

- VMware Workstation with two VMs on the same NAT network
  - **Kali Linux** — `192.168.222.128` (attacker)
  - **Ubuntu** — `192.168.222.129` (victim)
- Python 3.10+ on Kali
- Python 3.x on Windows (to serve the dashboard)

### Installation

**1. Clone the repository**
```bash
git clone https://github.com/arnau-blanco/netorchestra.git
cd netorchestra
```

**2. Install Python dependencies on Kali**
```bash
pip install fastapi uvicorn scapy
```

**3. Start the backend on Kali**
```bash
sudo python3 -m uvicorn main:app --host 0.0.0.0 --port 8000
```

**4. Serve the dashboard on Windows**
```bash
python -m http.server 3000
```

**5. Open the dashboard**
```
http://localhost:3000/netorchestra_dashboard.html
```

**6. Start the victim HTTP server on Ubuntu**
```bash
python3 -m http.server 8080
```

---

## Running the Demo

### Phase 1 — The Attack

1. Open Wireshark on Kali → interface `eth0` → filter `arp`
2. Check ARP table on Ubuntu: `arp -n` → note the real MACs
3. Click **START ATTACK** on the dashboard
4. Check ARP table again → both IPs now share Kali's MAC
5. Switch Wireshark filter to `http`
6. Run `curl http://192.168.222.129:8080` on Ubuntu
7. Watch the HTTP request appear in Wireshark on Kali

### Phase 2 — The Defense

1. Start WireGuard on Kali (server):
```bash
sudo wg-quick up wg0
```

2. Start WireGuard on Ubuntu (client):
```bash
sudo wg-quick up wg0
```

3. Run curl again on Ubuntu
4. Wireshark now shows **WireGuard encrypted packets** — no HTTP visible
5. Click **STOP** on the dashboard

---

## API Reference

The backend exposes three REST endpoints:

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/ataque/start` | Start ARP Spoofing attack |
| `POST` | `/api/ataque/stop` | Stop the attack and restore ARP tables |
| `GET` | `/api/logs` | Fetch real-time attack logs |

---

## Key Concepts

**Why does ARP Spoofing work?**
ARP was designed in 1982 for trusted local networks. It has no cryptographic authentication — devices blindly accept any ARP reply, even unsolicited ones. This is a fundamental protocol vulnerability, not a software bug.

**Why does VPN fix it?**
A VPN encrypts all traffic before it leaves the device. Even if the attacker intercepts every packet, they only see encrypted binary data. The content — URLs, credentials, cookies — is completely hidden.

**Why WireGuard?**
WireGuard is a modern VPN protocol that is significantly simpler and faster than OpenVPN or IPSec. It uses state-of-the-art cryptography (ChaCha20, Poly1305, Curve25519) and can be set up in minutes.

---

## Ethical Disclaimer

> This project was built strictly for **educational purposes** in a fully isolated lab environment (local VMs, no internet exposure). ARP Spoofing on networks you do not own is **illegal**. All tests were performed on virtual machines controlled by the author.

---

## Author

**Arnau Blanco** — [@arnau-blanco](https://github.com/arnau-blanco)

*Network Architecture · 2025-2026 · Final Project*
