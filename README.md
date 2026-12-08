# SMPTE Monitor (macOS) — v0.2.0-beta

A lightweight, native macOS SMPTE timecode display supporting **Audio LTC** and **MIDI Timecode (MTC)** with customizable LED colors, dual-pass bloom, ghost backlighting, a resizable always-on-top window, and a local Wi-Fi **Remote Display (Beta)** for tablets and phones.

<p align="center">
  <img src="assets/smpte-demo.gif" alt="SMPTE Monitor Demo" width="600">
</p>

## Install

### Option 1: Direct Download (DMG)
Download the latest **`SMPTE_Monitor_Installer.dmg`** from the [Releases](https://github.com/mmtmusic/SMPTE-monitor/releases) page, open it, and drag **SMPTE Monitor.app** into your **Applications** folder.

### Option 2: Homebrew
```bash
brew tap mmtmusic/tap
brew trust mmtmusic/tap
brew install --cask smpte-monitor
```

### Option 2: Direct Download
[Download SMPTE_Monitor_Installer.dmg (Latest Release)](https://github.com/mmtmusic/SMPTE-monitor/releases/latest)

> **Gatekeeper Note:** Because this build is not Apple-notarized, macOS will block the first launch. Open **System Settings → Privacy & Security → Open Anyway**, or strip the quarantine flag in Terminal:
> ```bash
> xattr -cr "/Applications/SMPTE Monitor.app"
> ```

## Features
* **Protocols:** Audio LTC (any CoreAudio input & channel) and MTC (over IAC Driver or hardware MIDI)
* **Frame Rates:** Auto-detect or manual lock (`23.976`, `24`, `25`, `29.97 DF/NDF`, `30 fps`)
* **Display:** DSEG7 Classic 7-segment LED readout, custom color wheel, toggleable bloom & ghost segments, clean borderless view, and **Keep Window on Top**

## Quick Usage
* **Source Selection:** Right-click the window (or use the menu bar) to switch between **Audio LTC** and **MIDI Timecode (MTC)**.
* **Audio LTC:** Select your CoreAudio input device and physical channel (1-based) receiving linear timecode; adjust input gain/trim if the signal meter clips or fails to lock.
* **MTC (Logic Pro / Pro Tools / QLab):** Enable the macOS **IAC Driver** in *Audio MIDI Setup*, route MTC output from your DAW to that port, and leave **Transmit MMC** disabled to avoid transport loops.
* **Frame Rate:** Leave on **Auto** to detect incoming timecode rate, or lock manually (`23.976`, `24`, `25`, `29.97 DF/NDF`, `30 fps`).
* **Display & Window:** Right-click (or use the **View** menu) to pick custom LED colors, toggle **Bloom**, **Ghost Segments**, **Clean View** (borderless), or **Keep Window on Top**.

## Disclaimer & Feature Requests
Works on my machine. Vibecoded by `mmtmusic` — provided "AS IS", without warranty of any kind, and completely unsupported (`WONTFIX`). Tested on Apple Silicon (macOS 15.7.7). YMMV.

Got a feature idea? Open a [GitHub Issue](https://github.com/mmtmusic/SMPTE-monitor/issues) Absolutely no promises I'll bother implementing it, but feel free to throw it in the pile anyway.

---

If this saves you staring at a tiny DAW transport bar on a gig: [Buy me a coffee via PayPal](https://www.paypal.com/donate/?hosted_button_id=YOUR_BUTTON_ID)
