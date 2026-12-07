# SMPTE Monitor (macOS) — v0.1.0-beta

A lightweight, native macOS SMPTE timecode display supporting **Audio LTC** and **MIDI Timecode (MTC)** with customizable LED colors, dual-pass bloom, ghost backlighting, and a resizable, always-on-top window.

### Download
**[Download SMPTE_Monitor_Installer.dmg (Latest Release)](https://github.com/mmtmusic/SMPTE-Monitor/releases/latest)**

### Features
* **Protocols:** Audio LTC (any CoreAudio input & channel) and MTC (over IAC Driver or hardware MIDI)
* **Frame Rates:** Auto-detect or manual lock (`23.976`, `24`, `25`, `29.97 DF/NDF`, `30 fps`)
* **Display:** DSEG7 Classic 7-segment LED readout, custom color wheel, toggleable bloom & ghost segments, clean borderless view, and **Keep Window on Top**

### Installation (Important — Read First)
1. Download **`SMPTE_Monitor_Installer.dmg`** from the Releases page and drag **SMPTE Monitor** into your **Applications** folder.
2. **First Launch (Gatekeeper):** Because this beta is ad-hoc signed without a paid Apple Developer certificate, macOS will block a standard double-click on first run. **Right-click (or Control-click) `SMPTE Monitor.app` → Open**, then click **Open** in the dialog (or run `xattr -cr "/Applications/SMPTE Monitor.app"` in Terminal).

### Disclaimer
**Works on my machine.** Vibecoded by `mmtmusic` — provided **"AS IS"**, without warranty of any kind, and completely unsupported (`WONTFIX`). Tested on Apple Silicon (macOS 15.7.7). YMMV.

---

If this saves you staring at a tiny DAW transport bar on a gig: **[Buy me a coffee via PayPal](https://paypal.me/mmtmusic)**
