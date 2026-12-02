# SonicModem — Air-Gap Acoustic Data Transfer

[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-00f5d4?style=flat-square)](#)
[![Web Audio API](https://img.shields.io/badge/Web%20Audio%20API-FSK%20%2B%20FFT-38bdf8?style=flat-square)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-94a3b8?style=flat-square)](#)

> **Transfer text and small files between two devices using raw sound waves — no Wi-Fi, no Bluetooth, no cables, and no backend.**

**[Live Demo](https://suman-raj-19.github.io/sonic-modem/)** *(Open on two devices or enable Internal Loopback Mode for instant single-device testing)*

---

## Overview

**SonicModem** is a browser-native acoustic modem built entirely with Vanilla HTML, CSS, JavaScript, and the **Web Audio API**. It modulates binary payloads into **Frequency-Shift Keying (FSK)** sine waves via the transmitter's speaker and demodulates them in real time on the receiver's microphone using **Fast Fourier Transform (FFT)** peak detection and **CRC-8** integrity verification.

### Key Capabilities
- **Dual Frequency Bands:**
  - **Audible Mode (`1.2 kHz – 3.0 kHz`):** High reliability across standard laptop/phone speakers and noisy rooms.
  - **Ultrasonic Stealth Mode (`17.2 kHz – 19.6 kHz`):** Near-inaudible transmission operating near the upper limit of human hearing.
- **Selectable Baud Rates:** Safe (`10 bps`), Balanced (`13.3 bps`), and Fast (`20 bps`).
- **Text & File Payloads:** Encodes UTF-8 strings (`0x01`) and binary/text files (`0x02`) with downloadable receiver inbox cards.
- **CRC-8 Integrity Verification:** Detects single-bit and burst transmission errors over the air.
- **Auto-Zooming FFT Spectrum Visualizer:** Real-time frequency spectrum canvas with dynamic threshold control and carrier markers (`0–4 kHz` for Audible, `16–21 kHz` for Ultrasonic).
- **Internal Loopback Test Mode:** Routes the oscillator directly into the FFT analyser node inside the audio graph for zero-noise, permission-free verification.

---

## System Architecture

```mermaid
flowchart LR
    subgraph TX["Transmitter (AudioContext Hardware Clock)"]
        A[Text / File Input] --> B[Packet Encoder + CRC-8]
        B --> C[FSK Modulator<br/>OscillatorNode]
    end

    subgraph CH["Acoustic Channel"]
        C -->|Sound Waves / Loopback| D[Air Gap / Internal Bus]
    end

    subgraph RX["Receiver (Real-Time DSP)"]
        D --> E[Mic Stream<br/>Raw Audio / No AGC]
        E --> F[AnalyserNode<br/>2048-pt FFT]
        F --> G[Edge-Triggered Clock Sync<br/>& Mid-Bit Sampler]
        G --> H[CRC-8 Verifier &<br/>Payload Decoder]
        F --> I[Canvas Spectrum<br/>Visualizer]
    end
```

---

## Signal Protocol & Frame Structure

Every transmission is wrapped in a structured binary frame to handle synchronization, payload typing, length boundaries, and error detection:

```text
+------------+--------------+---------------+---------------------+---------------+------------+
| SYNC Tone  | Packet Type  | Payload Length|      Payload        |     CRC-8     |  END Tone  |
|  (3 bits)  |   (8 bits)   |   (8/16 bits) |   (N * 8 bits)      |   (8 bits)    |  (3 bits)  |
+------------+--------------+---------------+---------------------+---------------+------------+
   1.2 kHz     0x01 = Text     Byte count      UTF-8 / File Data     Poly: 0x07      3.0 kHz
  (17.2 kHz)   0x02 = File                                                          (19.6 kHz)
```

### Frequency Allocation Table

| Symbol | Audible Profile | Ultrasonic Profile | Function |
| :--- | :---: | :---: | :--- |
| **SYNC** | `1200 Hz` | `17200 Hz` | Wakes receiver & establishes preamble lock |
| **Bit `0`** | `1800 Hz` | `18000 Hz` | Logic LOW carrier |
| **Bit `1`** | `2400 Hz` | `18800 Hz` | Logic HIGH carrier |
| **END (EOT)** | `3000 Hz` | `19600 Hz` | Signals end of frame |

---

## DSP & Engineering Details

### 1. FFT Bin Resolution & Peak Tracking
With an audio sample rate of $f_s = 48000\text{ Hz}$ and an FFT size of $N = 2048$, each frequency bin spans:

$$\Delta f = \frac{f_s}{N} = \frac{48000}{2048} \approx 23.44\text{ Hz/bin}$$

For any target carrier frequency $f_{\text{target}}$, the receiver inspects a 3-bin window centered at:

$$k = \text{round}\left(\frac{f_{\text{target}}}{\Delta f}\right)$$

Checking $[k-1, k, k+1]$ absorbs minor Doppler shifts, microphone frequency drift, and spectral leakage. Because the Nyquist limit at $48\text{ kHz}$ is $24\text{ kHz}$, the Ultrasonic profile (`17.2–19.6 kHz`) sits safely inside the capture bandwidth of modern hardware.

### 2. Hardware-Clock Scheduling (Zero JS Event-Loop Jitter)
JavaScript timers (`setTimeout` / `setInterval`) suffer from 10–30 ms jitter, which causes symbol drift during transmission. SonicModem schedules all frequency transitions directly on the Web Audio API's high-precision audio thread clock (`audioCtx.currentTime`) with ramped gain envelopes to suppress speaker clicking harmonics.

### 3. Edge-Triggered Mid-Bit Sampling
Once the receiver locks onto the `SYNC` preamble and detects the falling edge into the first data carrier (`Bit 0` or `Bit 1`), it records timestamp $t_0$ and samples each subsequent bit $i$ at the center of its symbol window to avoid inter-symbol interference (ISI):

$$t_i = t_0 + (i + 0.5) \cdot T_{\text{bit}}$$

### 4. Disabling Browser Voice Filters
Browsers apply speech-optimization filters to microphone streams by default, which actively attenuate sustained sine waves above `1.5 kHz`. SonicModem explicitly requests raw PCM capture:

```javascript
navigator.mediaDevices.getUserMedia({
  audio: {
    echoCancellation: false,
    noiseSuppression: false,
    autoGainControl: false
  }
});
```

### 5. CRC-8 Integrity Check
All frames are validated using an 8-bit Cyclic Redundancy Check with generator polynomial $x^8 + x^2 + x + 1$ (`0x07`). Corrupted frames are flagged immediately in the receiver inbox as `CRC-8 FAILED`.

---

## Local Setup & Testing

Because browsers restrict `getUserMedia` to secure contexts (`https://` or `localhost`), serve the project over a local HTTP server:

```bash
git clone [https://github.com/suman-raj-19/sonic-modem.git](https://github.com/suman-raj-19/sonic-modem.git)
cd sonic-modem
python3 -m http.server 8080
```

Open `http://localhost:8080` in your browser.

### Testing Modes
1. **Instant Loopback Test:** Toggle **Internal Loopback Mode** ON and broadcast a preset message or sample `payload.json` — no microphone needed.
2. **Air-Gap Two-Device Test:** Open the GitHub Pages link on a laptop (Receiver: **Start Listening**) and a phone (Transmitter: **Broadcast Sound**). Keep speaker volume around 60–75% and devices within 30–60 cm.

---

## Limitations & Future Improvements

- **Forward Error Correction (FEC):** Add Hamming(7,4) or Reed-Solomon coding to auto-repair bit flips instead of only detecting them via CRC-8.
- **Multi-Tone FSK (MFSK / OFDM):** Transmit 4 or 8 bits per symbol across parallel sub-carriers to push throughput beyond `100 bps`.
- **Automatic Gain Calibration:** Dynamically adjust the FFT detection threshold based on ambient room noise floor.

---

## License

MIT License — built as a core Computer Science & Digital Signal Processing engineering project.