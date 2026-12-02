# SonicModem OS v3.0 — Air-Gap Acoustic Transfer & DSP Suite

[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-0d9488?style=flat-square)](#)
[![Web Audio API](https://img.shields.io/badge/DSP-FSK%20%7C%20Mini--OFDM%20%7C%20FFT-f04e1f?style=flat-square)](#)
[![Error Control](https://img.shields.io/badge/FEC-Hamming(7%2C4)%20%2B%20CRC--8-4f46e5?style=flat-square)](#)
[![Crypto](https://img.shields.io/badge/Vault-AES--256--GCM-111827?style=flat-square)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-64748b?style=flat-square)](#)

> **Browser-native acoustic transceiver & Digital Signal Processing (DSP) studio — transmit smart cards, encrypted secrets, anti-proxy attendance beacons, WebRTC handshakes, and live audience triggers over raw sound waves with zero backend and zero external libraries.**

**[Launch Live Demo](https://suman-raj-19.github.io/sonic-modem/)** *(Works across any two devices with speakers & microphones, or toggle **Loopback** ON for instant single-device testing)*

---

## Why SonicModem v3.0?

Sound waves are not meant to replace chat apps — their real advantage is **zero-pairing, one-to-many physical room broadcast** where Wi-Fi, Bluetooth, and QR codes fall short:

| Scenario | Messaging Apps | QR Codes | SonicModem OS v3.0 |
| :--- | :--- | :--- | :--- |
| **Broadcast link to a 60-person hall** | Needs phone numbers / group | Back-row cameras cannot scan | 3-second audio chime reaches everyone simultaneously |
| **Stop proxy attendance** | Links get forwarded instantly | Photos get shared online | Rotating ultrasonic tokens require physical presence |
| **Share Wi-Fi / API keys safely** | Persists in cloud chat history | Visible over shoulders | Local AES-256-GCM + auto-shred from RAM |
| **Cross-platform quick pairing** | Requires login & internet | Manual scan & confirm | Pure browser-to-browser acoustic handshake |

---

## Core Application Modes

1. **SonicDrop (Smart Action Cards):** Beam structured payloads instead of raw plain text — **Wi-Fi Cards** (1-click password copy), **Clickable URLs**, **Digital Contact Cards**, **Sonic UPI Quick-Beam** (`upi://pay` deep links + copy VPA), **Text**, and **Small Files**.
2. **Anti-Proxy Attendance Beacon:** Broadcasts a time-locked cryptographic token rotating every **15 seconds** (FNV-1a hash over `session | epoch | secret`). Receiver devices verify physical presence within the active time window and export verified check-ins as **CSV**.
3. **Zero-Trace Encrypted Secret Vault:** Encrypts `.env` keys or passwords locally via the Web Crypto API (**PBKDF2-SHA256** + **AES-256-GCM**) before sound modulation. Receiver must enter the unlock PIN; decrypted secrets automatically zero out (`fill(0)`) from RAM after a `10s / 15s / 30s` countdown.
4. **Sonic Easter Egg (`.WAV` Audio Steganography):** Synthesizes a downloadable **48 kHz 16-bit PCM `.wav`** track carrying hidden links, coupon codes, or CTF flags for embedding inside YouTube videos, Reels, or Podcasts.
5. **Pro Lab (WebRTC Bridge, Live Sync & Proximity Lock):**
   - **Sonic-to-WebRTC P2P Pairing:** Beams a compact acoustic Room Token to auto-establish an `RTCPeerConnection` + `RTCDataChannel` for unlimited multi-MB file transfers.
   - **Multi-Room Audience Triggers:** Synchronize an entire room with live **Strobe Lightshows**, **Interactive Polls**, and **Stage Cues**.
   - **Proximity Auto-Lock Companion:** Monitors periodic acoustic presence pulses and engages a privacy blur lock screen if the paired phone leaves range (>5 seconds of silence).

---

## DSP, Networking & UX Engineering

- **4x Speed Mini-OFDM (Parallel Multi-Tone Modulation):** Switches from single-carrier FSK (`1 bit/symbol`) to **4 dual-rail parallel carrier pairs** (`4 bits/symbol`), multiplying throughput up to ~77 bps while preserving spectral separation.
- **Self-Healing Hamming(7,4) FEC + CRC-8 (`0x07`):** Automatically detects and repairs single-bit errors per nibble on the fly without waiting for retransmission. Includes a live **Simulate Bit Noise** switch to inject bit flips and prove live error recovery.
- **Two-Way Acoustic ACK & Auto-Retry (Mini-TCP):** Receiver transmits a dedicated `4.0 kHz` (Audible) / `20.45 kHz` (Ultrasonic) ACK tone upon `CRC-8 OK`; transmitter listens for confirmation and auto-retries up to 3 times if dropped.
- **Multi-Hop Acoustic Mesh Relay:** Packets carry a unique `PKT_ID` and `TTL`. Intermediate devices with **Mesh Relay** enabled automatically deduplicate and re-broadcast frames (`TTL - 1`) to extend room range.
- **Psychoacoustic Chime Masking:** Layers a soft sub-500 Hz A-major harmonic chord (`220 / 277.18 / 329.63 / 440 Hz`) below the data band so broadcasts sound pleasant without interfering with FFT carrier bins.
- **Interactive 3D FFT Waterfall & Hardware UI:** Vanilla HTML5 Canvas 3D perspective terrain (drag-to-orbit camera, 60 FPS render loop), 2D spectrum bar toggle, Ceramic Light / Obsidian Dark hardware console themes, **2-Second Auto Room-Noise Calibrator**, **Voice-to-Sonic Trigger** (Web Speech API), and **PWA Manifest**.

---

## System Architecture

```mermaid
flowchart LR
    A[Smart Payload / AES-256 Vault] --> B[Binary Frame + CRC-8]
    B --> C[Hamming 7,4 FEC Encoder]
    C --> D{Modulator}
    D -->|1x| E[FSK Sine Oscillator]
    D -->|4x| F[Mini-OFDM 4x Dual-Rail Oscillators]
    E & F --> G[Speaker / .WAV PCM / Loopback Bus]
    G -. Acoustic Air-Gap .-> H[Microphone -> 1024-pt FFT Analyser]
    H --> I[3D Waterfall Canvas + Peak Detector]
    I --> J[Hamming 7,4 Auto-Repair + CRC-8 Check]
    J --> K[Smart Action Card / WebRTC / ACK Tone / Mesh Relay]
```

---

## Protocol & Frequency Specification

### Packet Frame Format (7 Bytes Overhead + Payload)

| Field | Size | Purpose |
| :--- | :--- | :--- |
| **`TYPE`** | 1 Byte | Payload router (`0x01` Text, `0x02` File, `0x03` Wi-Fi, `0x04` URL, `0x05` Contact, `0x06` Trigger, `0x07` WebRTC, `0x08` UPI, `0x09` Attendance, `0x0A` Vault, `0x0B` Proximity) |
| **`PKT_ID`** | 1 Byte | Unique packet identifier for Mesh Relay loop prevention |
| **`TTL`** | 1 Byte | Remaining multi-hop relay count |
| **`FLAGS`** | 1 Byte | Bitmask (`bit 0`: ACK requested, `bit 1`: Hamming FEC active) |
| **`LEN`** | 2 Bytes | Big-endian payload byte length |
| **`PAYLOAD`** | `N` Bytes | UTF-8 structured data, binary file, or AES-256-GCM ciphertext (`[TTL_1B | SALT_4B | IV_12B | CIPHER]`) |
| **`CRC-8`** | 1 Byte | Polynomial `0x07` integrity checksum over header + payload |

> When **Hamming(7,4) FEC** is enabled, each byte splits into two 4-bit nibbles encoded as `7` bits each (`14 bits/byte`), correcting any single-bit flip inside every 7-bit codeword.

### Frequency Bands

| Carrier Role | Audible Profile (`0.7 – 4.3 kHz`) | Ultrasonic Profile (`16.4 – 20.9 kHz`) |
| :--- | :--- | :--- |
| **SYNC Preamble** | `1000 Hz` | `16800 Hz` |
| **FSK Bit `0` / Bit `1`** | `1600 Hz` / `2500 Hz` | `17850 Hz` / `18900 Hz` |
| **Mini-OFDM (4 Parallel Pairs)** | `1300/1600`, `1900/2200`, `2500/2800`, `3100/3400 Hz` | `17150/17500`, `17850/18200`, `18550/18900`, `19250/19600 Hz` |
| **END Delimiter** | `3700 Hz` | `20050 Hz` |
| **2-Way ACK Carrier** | `4000 Hz` | `20450 Hz` |

---

## Quick Start & Demo Walkthrough

### 1. Instant Single-Device Test (No Microphone Required)
1. Open the **[Live Demo](https://suman-raj-19.github.io/sonic-modem/)** (or run `index.html` on any local server).
2. Enable **Loopback** and select **Mini-OFDM (4x)** + **Hamming FEC**.
3. Check **Simulate Bit Noise** and click **Broadcast Sound** — watch the 3D terrain lock on, auto-repair the injected bit flips, and render a verified card in the **Smart Action Inbox**.
4. Enable **2-Way ACK** and broadcast again to watch the receiver return an acoustic ACK tone and illuminate the `ACK` hardware LED.

### 2. Real Two-Device Air-Gap Transfer (Phone ↔ Laptop)
1. Open the live URL on both devices with **Loopback OFF** and identical **Band**, **Mod**, and **Baud** settings.
2. On the receiver device, click **Calibrate Room (2s)** to auto-tune the FFT threshold, then click **Start Mic Listening**.
3. Place the transmitter speaker `15–30 cm` from the receiver microphone at `70–80%` volume and hit **Broadcast Sound**.

### 3. Local Setup
```bash
git clone [https://github.com/Suman-Raj-19/sonic-modem.git](https://github.com/Suman-Raj-19/sonic-modem.git)
cd sonic-modem
# Serve via VS Code Live Server or any static HTTP server (HTTPS/localhost required for Mic & Web Crypto)
npx serve .
```

---

## Tech Stack
- **Frontend:** Vanilla HTML5, CSS3 (3D Tactile Hardware UI), Vanilla ES6+ JavaScript (Zero dependencies, single-file deployment)
- **Audio & DSP:** Web Audio API (`AudioContext`, `OscillatorNode`, `AnalyserNode`, 1024-pt FFT, custom PCM `.WAV` synthesizer)
- **Security & Networking:** Web Crypto API (`AES-256-GCM`, `PBKDF2`), WebRTC (`RTCPeerConnection`, `RTCDataChannel`), Web Speech API

---

## License
Distributed under the **MIT License**. Built by [Suman Raj](https://github.com/Suman-Raj-19).