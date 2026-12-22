<div align="center">
  <img src="screenshots/logo.png" alt="Personal Sound Studio Logo" width="110" />
  <h1>Personal Sound Studio</h1>
  <p><strong>Personal Left/Right Hearing Calibration · 11,081 AutoEq Headphone Profiles · 12-Band Precision PEQ (Mid/Side &amp; RTA) · LiveMaster &amp; Offline Car/Phone Audio Export · 64-Bit Lossless WASAPI Studio for Windows 10/11</strong></p>
  <p>
    <strong>🇬🇧 English</strong> &nbsp;|&nbsp; <a href="README_RU.md"><strong>🇷🇺 Читать на русском</strong></a>
  </p>
  <p>
    <a href="https://apps.microsoft.com/detail/9NJ0RC67VT6C">
      <img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Download from Microsoft Store" height="52" />
    </a>
  </p>
</div>

---

## How Do You Unite Great Audio Gear, the Nuances of Your Hearing, and Full, Lifelike Sound?

Perfectly uniform, symmetrical hearing almost never exists — each of us has individual left/right nuances and gradual shifts over the years (especially after age 35–40 or years around live instruments and studio monitoring) that no audio hardware knows about. That is why even excellent headphones or speakers often fail to reveal the full richness of sound on their own: stereo vocals drift off-center, air and fine detail slip away, and ordinary single-curve equalizers only cause fatigue.

**Personal Sound Studio** maps your real hearing profile and gently aligns any Windows 10/11 setup with it — from your favorite headphones (paired with measured calibration from the built-in offline database of **11,081 AutoEq models**) to desktop studio monitors, speakers, and movies or TV played from your PC — and can even bake your calibrated sound into ready-to-play FLAC / WAV / MP3 files for your car stereo or smartphone:
- **100% Free Base Edition** — no ads, no account, no subscription, runs completely offline.
- **Optional One-Time Pro Unlock ($9.99 lifetime)** — includes a safe **5-minute interactive Pro UI preview** right inside the free app so you can explore every control before deciding.

![64-Bit WASAPI Exclusive Studio Player & 12x2 Console](screenshots/screen1_en.png)

---

## What's New in v3.3 — Detachable Precision PEQ, Offline Audio Export, Studio Playlist & Dual PiP

* **Large Detachable 12-Band `⤢ Precision PEQ` Window (`Pro`):**
  * **1 Hz & 0.1 dB studio resolution** across 6 filter shapes (*Peak / Bell*, *Low Shelf*, *High Shelf*, *High-Pass*, *Low-Pass*, and surgical *Notch*), with **40-step Undo/Redo** and right-click instant node reset.
  * **Independent L/R and `Mid / Side` processing:** sculpt center vocals (*Mid*) separately from wide room ambience and guitars (*Side*).
  * **`🎧 Frequency Audition` & Live RTA with Peak Hold:** hold `Alt` while dragging any node to solo that narrow frequency band and pinpoint harsh resonances by ear, backed by a real-time RTA spectrum analyzer with peak frequency readouts.
* **Offline 64-Bit Audio Copy Renderer for Car & Smartphone (`Pro`):**
  * Inside `✦ LiveMaster`, click **`💾 Save audio copy...`** to export the current song, selected tracks, or an entire album (including automatic `.CUE` image splitting) to **FLAC (16/24-bit)**, **WAV (24/32-bit Float)**, or **MP3 (320 kbps)** with tags and cover art preserved.
  * Choose exactly which calibration layers to bake into the new files (*Equalizer / LiveMaster*, *Personal Left/Right Hearing Passport*, and/or *Headphone AutoEq*).
  * **Smart double-processing protection (`.pss-rendered.json`):** your original music files remain 100% untouched, and when you play a rendered folder back inside Personal Sound Studio, already-baked layers automatically bypass to `0 dB` so sound is never processed twice.
* **Overhauled Studio Playlist (Inline Drawer & Detachable Translucent Window):**
  * Named custom playlist tabs (`Main`, `♥ Favorites`, and user playlists), collapsible Hi-Res album groups with `FLAC` / `24/96` badges, customizable crisp columns, legacy Cyrillic ID3 tag auto-repair, and a pinned **Now Playing** locator with high-contrast highlighting and an animated 4-bar equalizer.
* **Two Independent Simultaneous Picture-in-Picture (PiP) Windows:**
  * Float **both** the borderless 60 FPS **MilkDrop 2 3D Visualizer PiP** and a dedicated borderless **Album Cover PiP** window on your desktop at the same time — alongside the detachable Playlist window and compact system-tray mini-controller.

![Detachable 12-Band Precision PEQ with Live RTA & Frequency Audition](screenshots/screen3_en.png)
![LiveMaster Step-by-Step Sound Sculpting](screenshots/screen4_en.png)
![Offline FLAC / WAV / MP3 Audio Copy Export for Car & Phone](screenshots/screen5_en.png)

---

## Why a Complete Studio Instead of Just a Preset Generator?

At first glance, one might ask: *"Why not just build a tiny hearing-test utility that exports a static EQ preset file for a DAC or Equalizer APO, and leave playback to other software?"*

In practice, a simple "preset generator" immediately hits four real-world walls on Windows — and solving them step by step is how Personal Sound Studio took shape:

1. **95% of DACs and PC outputs have no onboard Left/Right PEQ memory.**
   Hardware 10-band parametric EQ with independent Left and Right channels exists on only a handful of specialized DSP DACs. The vast majority of listeners use standard USB DACs without onboard DSP, studio audio interfaces, laptop/motherboard headphone jacks, or Bluetooth headphones. They have nowhere to "upload a preset into hardware" — the dual-channel calibration has to run reliably on the PC in real time.
2. **The Windows `WASAPI Exclusive` catch-22 (why the built-in 64-bit Player & Live Bridge exist).**
   System-wide Equalizer APO works great for everyday Windows audio (and Base sets it up in one click). However, the moment an audiophile switches a music player to **`WASAPI Exclusive`** to bypass the Windows mixer and feed native sample rates straight to an external USB DAC, **Windows automatically bypasses Equalizer APO and all system audio effects**. Without an internal 64-bit engine, you were forced to choose: *either* bit-clean `WASAPI Exclusive` **without** your hearing and headphone calibration, *or* your calibration **locked inside** the Windows Shared mixer. Our built-in **64-bit Hi-Res Player** (with instant DAC release on pause) and **Live Audio Bridge** eliminate that trade-off — running your full Left/Right calibration *inside* a direct `WASAPI Exclusive` path.
3. **Human hearing cannot be tuned "blindly from numbers" without live music and loudness-matched A/B.**
   A quiet tone test is only a starting baseline. Once you play real familiar recordings, 100% textbook compensation often feels too sharp for the brain (which has adapted over years) and needs to be smoothly dialed back to a natural **60–75% Hearing Strength** while listening. Vocals need real-time L/R stage centering, harsh recordings need per-album `✦ LiveMaster` sculpting, and quiet late-night listening needs Fletcher–Munson low-volume compensation. Above all, without **instant loudness-matched Before/After comparison**, the ear is always tricked into thinking *"louder = better"*.
4. **Two clean tiers — zero bloat for casual users, full control for enthusiasts.**
   * If you only want effortless "set and forget" correction across Windows, the **free Base edition** keeps the interface clean, hands the curve to Equalizer APO, and rests in the system tray at **0% idle CPU**.
   * If you own a local lossless library (`.flac`, `.wv`, `.ape`, `.cue`), want a large `1 Hz` Mid/Side Precision PEQ, want to bake calibrated albums onto a flash drive for your car, or **do** own a DSP-equipped DAC and want all three layers folded into a ready-to-import hardware PEQ file — **Pro** gives you everything inside one self-contained ~51 MB desktop app.

---

## Key Capabilities

### Free Base Edition (Free Forever)
* **Independent Left/Right Hearing Passport** — calm home tone check (or manual audiogram entry) that measures each ear separately, plus **L/R Stereo Stage Centering** so vocals lock back into the exact center.
* **Harshness Notch Finder & Digits-in-Noise (DIN) Speech Check** — locate and tame fatiguing frequencies without dulling the whole mix, and test speech intelligibility.
* **11,081 Built-In AutoEq Headphone Profiles** — offline database automatically merged with your personal Left/Right hearing curve.
* **One-Click System-Wide Audio via Equalizer APO** — applies your combined calibration to all Windows audio (browsers, YouTube, streaming apps, games, calls) with automatic preamp headroom protection against clipping.
* **60 FPS Real-Time Visualizers** — high-resolution dual-FFT spectrum rays, classic warm **1970s Analog VU Meters**, and beat-reactive patterns.
* **Loudness-Matched Instant A/B Comparison** — toggle Hearing Passport, Headphone EQ, or full bypass without misleading volume jumps (from the main window or the system-tray mini-controller).
* **10 Languages** — English, Russian, Ukrainian, German, French, Spanish, Italian, Portuguese, Chinese, and Japanese.

![Free Base Hearing Passport & 11,081 AutoEq Headphone Database](screenshots/screen2_en.png)

---

### Pro Edition (Optional One-Time Lifetime Unlock)
* **Built-In 64-Bit Hi-Res Lossless Player (`WASAPI Exclusive` & `Shared`)** — plays `.flac`, `.wav`, `.wv` (WavPack), `.ape` (Monkey's Audio), `.mp3`, `.m4a`, `.aac`, `.ogg`, `.aiff`, gapless `.cue` images, `.m3u8` playlists, and synced `.lrc` lyrics, with **60/120 FPS waveform seekbar**, **by-ear `A–B` segment loop**, **click-free micro-fade**, **instant DAC release on pause**, and **Bit-Perfect 0 dB** mode.
* **Detachable Translucent Studio Playlist** — named playlist tabs, 1-click `♥ Favorites`, collapsible Hi-Res album headers, customizable columns, sorting/deduplication, and automatic Cyrillic tag encoding repair.
* **Large Detachable 12-Band Precision PEQ** — `1 Hz` / `0.1 dB` resolution, 6 filter shapes including High/Low-Pass and Notch, independent `L/R` and `Mid/Side` routing, `Alt` Frequency Audition, live RTA with Peak Hold, and 40-step Undo/Redo.
* **`✦ LiveMaster` Library Memory, `.livemaster` Sharing & Offline Audio Export** — bind custom sound curves to individual songs (`🎵`) or full albums (`💿`) with folder-grouped explorer and disk scanner, share 3 KB `.livemaster` files, or render calibrated **FLAC / WAV / MP3** copies for your car and smartphone.
* **Live Audio Bridge & Hardware DAC PEQ Export** — route browser/streaming audio straight to your USB DAC in `WASAPI Exclusive`, or export combined 10-band Left/Right parametric EQ tables for hardware DSP DACs.
* **Modular Dual-PiP Workspace & 5 Tactile Hardware Skins** — *Obsidian Studio*, *Braun Daylight*, *Titanium & Ice*, *Vintage 70s Silver*, and *Tube Glass*, 370+ 3D MilkDrop 2 shaders, simultaneous Visualizer PiP + Album Cover PiP windows, and full-window Cover Showcase.

![Modular Desktop Layout: Detachable Playlist, Album Cover PiP & MilkDrop 2 3D PiP](screenshots/screen6_en.png)
![Studio Playlist with Favorites & Classic 1970s Analog VU Meters](screenshots/screen7_en.png)
![Cover Showcase, Floating MilkDrop 2 3D Shaders & System-Tray Mini-Controller](screenshots/screen8_en.png)

---

## Base vs. Pro at a Glance

| Feature | Base (Free Forever) | Pro (One-Time Unlock) |
| :--- | :---: | :---: |
| Left/Right Hearing Passport, Stage Centering, Harshness & DIN Check | ✅ | ✅ |
| Offline AutoEq Database (11,081 Headphone Models) | ✅ (1 active model) | ✅ (Multi-device rack) |
| System-Wide Windows Audio via Equalizer APO & Tray `Before / After` | ✅ | ✅ |
| Quick Instrument Timbre Sliders, One-Click `↺ Reset` & Factory Presets | ✅ | ✅ |
| `✦ LiveMaster` Step-by-Step Sculpting & Frequency-Change Chips | ✅ | ✅ |
| `✦ LiveMaster` Auto Per-Song / Per-Album Memory & `.livemaster` Sharing | — | ✅ |
| Offline 64-Bit Audio Copy Export (`FLAC 24-bit` / `WAV` / `MP3 320` + `.CUE`) | — | ✅ |
| Detachable 12-Band Precision PEQ (`1 Hz`, `Mid/Side`, `Audition`, `RTA`) | — | ✅ |
| 64-Bit Hi-Res Player (`.flac`, `.wv`, `.ape`, `.cue`, Waveform, Tabbed Playlist) | — | ✅ |
| Live Audio Bridge (`WASAPI Exclusive` for streaming apps) | — | ✅ |
| 12×2 Independent Left/Right Studio Fader Console & Curve Editor | — | ✅ |
| Dual Simultaneous PiP Windows (3D MilkDrop 2 + Album Cover) & 5 Skins | — | ✅ |
| Hardware PEQ Export for External DSP DACs | — | ✅ |
| 5-Minute Interactive Pro Interface Preview | ✅ | — |

---

## Quick Guide: Listening Across PC, Car Stereo, Smartphone & TV

* **Windows 10 / 11 PC or Laptop:**
  *What you need:* just the free app + any headphones (wired or Bluetooth) or desktop speakers / studio monitors.
* **Car Stereo, Portable DAP, or Smartphone (offline music files — new in v3.3!):**
  *What you need:* open your album or `.CUE` image in `✦ LiveMaster` (`Pro`) → click **`💾 Save audio copy...`** → export **FLAC 24-bit** or **MP3 320 kbps** onto a USB flash drive or phone with your Hearing Passport and EQ baked directly into the tracks.
* **Android Smartphone (system-wide streaming apps):**
  *What you need:* calibrate on PC → export the `.txt` preset file from the Export tab (`Pro`) → import it into *Wavelet* or *Poweramp Equalizer* on Android.
* **iPhone (hardware Left / Right ear processing):**
  *What you need:* load the exported `L/R` PEQ table (`Pro`) into any pocket Bluetooth DAC or compact `USB-C` DSP adapter with onboard PEQ memory.
* **TV connected to a PC or Windows Mini-PC via HDMI:**
  *What you need:* HDMI cable + the free app (full independent `L/R` ear calibration, speech clarity, and night mode work natively).

---

## Privacy & Architecture

* **Offline by default** — zero telemetry, zero ads, zero cloud accounts. Your hearing profiles stay locally in `%LOCALAPPDATA%\PersonalSoundStudio3\profiles.json` (with automatic rolling backups).
* *(Optional)* Online cover art & synced `.lrc` lyrics lookup for the Pro player is **off by default** and only runs if you explicitly turn it on in Settings.
* *Disclaimer:* Personal Sound Studio is a personal audio comfort and equalization tool for PC listening, not a medical diagnostic device.

---

## Feedback, Bug Reports & Feature Ideas

This repository serves as the **public feedback hub and issue tracker** for Personal Sound Studio. Honest critique from headphone listeners, USB DAC owners, and musicians is hugely appreciated!

* **Report a bug or suggest an improvement:** open an issue in the [**Issues**](../../issues) tab and mention your Windows version and audio output device / DAC.
* **Quick feedback form:** https://forms.gle/SDDh1ymc6GRZZdNZ7
* **Download on Microsoft Store:** https://apps.microsoft.com/detail/9NJ0RC67VT6C
