# ClearTone Studio — Voice & Background Noise Divider

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey?style=flat)
![Processing](https://img.shields.io/badge/Processing-Offline%20%7C%20CPU--Only-2EA44F?style=flat)
![RAM Footprint](https://img.shields.io/badge/RAM-~100--180%20MB-blue?style=flat)

**ClearTone Studio** is an offline-first audio separation and noise analysis tool that splits recordings into isolated **Human Voice** and **Background Noise** stems. Designed to run smoothly on low-end laptops and dual-core desktops without a GPU, it offers waveform visualization, isolated stem playback, automated noise classification, a Desktop GUI, a local Browser Web UI, and a full Command-Line Interface (CLI).

---

## Features

- **Voice & Background Stem Division:** Splits `.mp3`, `.wav`, `.flac`, `.m4a`, `.ogg`, and `.mp4` audio into separate **Human Voice** and **Background Noise** tracks using chunked, low-memory processing (~100–180 MB RAM).
- **Isolated Playback & Waveform View:** Preview the separated Human Voice stem and Background Noise stem independently with interactive waveform visualization before exporting.
- **Background Noise Recognition:** Analyzes the background stem with time-segment breakdowns to detect:
  - **Wind / Gusts**
  - **Animals** (Birds, Dogs/Barks, Insects/Crickets)
  - **Rain / Water**
  - **Traffic / Engine / Hum**
  - **Clicks / Impacts**
  - **Crowd / Chatter**
  - **Static / Hiss**
  - **Music / Tonal Bed**
- **Selective Deletion & Flexible Export:**
  - **Remove Background Noise** — keep clean Human Voice
  - **Remove Human Voice** — keep isolated Background Noise
  - **Custom / Selective Removal** — strip Human Voice and/or specific detected noise types (e.g., Wind or Animal sounds)
  - Export processed audio or individual stems as **WAV**, **MP3**, **FLAC**, or **OGG**
- **Dual Graphical Interfaces & CLI:** Run natively as a **Tkinter Desktop Studio** or launch the lightweight **Local Web Studio** directly in your browser.

---

## Requirements

- **OS:** Windows 10 or later (also supported on Linux and macOS via CLI or Web UI)
- **Python:** Python 3.10 or later with **Tkinter** available
- **Network:** Internet access required only for the initial dependency installation

> **Note:** The `imageio-ffmpeg` package bundles the FFmpeg binary needed for MP3, AAC, M4A, WMA, OPUS, and MP4 handling—no separate system-wide FFmpeg installation is required.

---

## Installation

Open PowerShell in the project directory and run:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install numpy scipy soundfile noisereduce imageio-ffmpeg
