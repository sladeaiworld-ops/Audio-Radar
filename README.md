# Audio Radar (v3.0)
**Local Directional Footstep & Audio Visualizer**

[![Download Latest Release](https://img.shields.io/badge/Download-AudioRadar.exe-brightgreen?style=for-the-badge&logo=windows)](https://github.com/sladeaiworld-ops/Audio-Radar/releases/latest) &nbsp; [![Donate](https://img.shields.io/badge/Donate-Support%20the%20Project-orange?style=for-the-badge)](https://paypal.me/sladeaiworld)

---

### Overview
I built this for a friend of mine who is deaf in one ear. It's very simple and takes a bit of getting used to, but the idea is that it runs in the background and you forget it's there until you suddenly need it—giving you a rough indicator of where the sound is coming from. It does not touch any game files or memory, so it will not trigger any anti-cheat software.

It will work with any stereo audio game or utility to give an indication of where noise is coming from.

Audio Radar monitors your Windows playback audio in real time and gives you both a visual steel-plate radar indicator and voice callouts when directional audio cues (such as footsteps) occur on your left or right.

Everything runs 100% locally on your PC with zero cloud dependencies.

---

### Quick Start
1. Place `AudioRadar.exe` in its own dedicated folder (e.g., `C:\AudioRadar\`) so it can save your settings cleanly next to the app.
2. Double-click `AudioRadar.exe` to launch.
   * **Note:** Because this is an independent, unsigned utility, Windows SmartScreen may show a *"Windows protected your PC"* prompt on the first run. Click **More info → Run anyway** to start it.
   * **Tip:** If hotkeys do not register while a full-screen game is focused, right-click `AudioRadar.exe` and select **Run as administrator**.

---

### Controls & Hotkeys

| Key / Shortcut | Action |
| :--- | :--- |
| `` ` `` (Grave / Tilde key) | Start / Stop listening (Pause / Resume) |
| `Numpad +` (Add) | Increase voice callout volume (+10%) |
| `Numpad -` (Subtract) | Decrease voice callout volume (-10%) |
| `Right Shift` + `Numpad +` | Increase alert cooldown delay (+0.5s) |
| `Right Shift` + `Numpad -` | Decrease alert cooldown delay (-0.5s) |

---

### Radar Display Guide
* **Clock Arrows (8, 9, 10 / 2, 3, 4):** Lights up green to show the direction of detected audio.
* **Left Gauge (`DELAY`):** Current cooldown between alerts (`0.5s` at bottom up to `5.0s` at top).
* **Right Gauge (`VOL`):** Current voice callout volume (`0%` at bottom up to `100%` at top).
* **Bottom Indicator Light:** **GREEN** = Actively listening | **RED** = Paused / Muted

---

### Saved Settings
Your volume and alert delay settings are automatically saved to a small `radar_settings.json` file in the same folder as `AudioRadar.exe` and restored the next time you open the app. To reset to defaults, simply delete `radar_settings.json` while the app is closed.

---

### Troubleshooting
* **No alerts triggering:** Make sure Windows has an active default audio output device (headphones/speakers) before launching Audio Radar.
* **Windows Defender / Antivirus alert:** If Windows Security flags the executable, add the folder containing `AudioRadar.exe` to your **Windows Security → Virus & threat protection → Exclusions** list.
