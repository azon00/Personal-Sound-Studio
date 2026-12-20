<div align="center">
  <img src="screenshots/logo.png" alt="Personal Sound Studio Logo" width="110" />
  <h1>Personal Sound Studio</h1>
  <p><strong>Personal Left/Right Hearing Calibration · 11,081 AutoEq Headphone Profiles · LiveMaster Per-Song/Album Sound &amp; 64-Bit Lossless WASAPI Studio for Windows 10/11</strong></p>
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

**Personal Sound Studio** maps your real hearing profile and gently aligns any Windows 10/11 setup with it — from your favorite headphones (paired with measured calibration from the built-in offline database of **11,081 AutoEq models**) to desktop studio monitors, speakers, and movies or TV played from your PC:
- **100% Free Base Edition** — no ads, no account, no subscription, runs completely offline.
- **Optional One-Time Pro Unlock ($9.99 lifetime)** — includes a safe **5-minute interactive Pro UI preview** right inside the free app so you can explore every control before deciding.

![Studio Console & 64-Bit Player](screenshots/screen1.png)

### What's New in v3.2 — `✦ LiveMaster`, Borderless PiP & Waveform Player
* **`✦ LiveMaster` (Step-by-Step Sound Sculpting, Per-Song/Album Memory & `.livemaster` Sharing):**
  * **Step-by-step comparison (`0 · Base → Step 1 → Step 2…`):** capture multiple tuning takes while a song plays, jump between them in 1 click without losing later steps, read exact frequency changes as color-coded chips (`2.2K Hz (Vocals) +2.0 dB`), and see the previous step as a dashed ghost curve on the EQ chart *(step sculpting is free in Base!)*.
  * **Automatic per-song (`🎵`) & per-album (`💿`) memory (`Pro`):** assign a custom sound to an individual track (even inside a single `.cue` image) or an entire album; when an ordinary track plays next, your general preset returns automatically.
  * **Shareable 3 KB `.livemaster` files (`Pro`):** drop a `.livemaster` file into an album folder (just like `.cue` or `.lrc`) or send it to a friend — because Layer 1 (*Hearing Passport*) and Layer 2 (*Headphone AutoEq*) are separate from Layer 3 (*LiveMaster*), your artistic mastering of a concert plays cleanly on top of **their** own ears and **their** headphones without ever modifying audio files!
* **One-Click `↺ Reset` Button:** revert any Quick Timbre or 12×2 console slider tweaks back to the active preset in a single click.
* **True Borderless Picture-in-Picture (PiP) Window:** floating edge-to-edge live spectrum, 3D MilkDrop 2 shaders, and floating Album Cover mode with auto-hiding translucent controls.
* **Modular `⚙ Player` Customizer:** high-contrast 60/120 FPS waveform seekbar, by-ear `A–B` segment loop, click-free micro-fade, full-window Album Cover Showcase, and instant playlist search.
* **Cleaner 3-Tab Header & Streamlined Tray Remote:** clutter-free navigation (`Home · Player & Sound · ⚙ System`) and a redesigned tray console with 1-click loudness-matched `Before / After`.

---

## Why a Complete Studio Instead of Just a Preset Generator?

At first glance, one might ask: *"Why not just build a tiny hearing-test utility that exports a static EQ preset file for a DAC or Equalizer APO, and leave playback to other software?"*

In practice, a simple "preset generator" immediately hits four real-world walls on Windows — and solving them step by step is how Personal Sound Studio took shape:

1. **95% of DACs and PC outputs have no onboard Left/Right PEQ memory.**
   Hardware 10-band parametric EQ with independent Left and Right channels exists on only a handful of specialized DSP DACs. The vast majority of listeners use standard USB DACs without onboard DSP, studio audio interfaces, laptop/motherboard headphone jacks, or Bluetooth headphones. They have nowhere to "upload a preset into hardware" — the dual-channel calibration has to run reliably on the PC in real time.
2. **The Windows `WASAPI Exclusive` catch-22 (why the built-in 64-bit Player & Live Bridge exist).**
   System-wide Equalizer APO works great for everyday Windows audio (and Base sets it up in one click). However, the moment an audiophile switches a music player to **`WASAPI Exclusive`** to bypass the Windows mixer and feed native sample rates straight to an external USB DAC, **Windows automatically bypasses Equalizer APO and all system audio effects**. Without an internal 64-bit engine, you were forced to choose: *either* bit-clean `WASAPI Exclusive` **without** your hearing and headphone calibration, *or* your calibration **locked inside** the Windows Shared mixer. Our built-in **64-bit Hi-Res Player** and **Live Audio Bridge** eliminate that trade-off — running your full Left/Right calibration *inside* a direct `WASAPI Exclusive` path.
3. **Human hearing cannot be tuned "blindly from numbers" without live music and loudness-matched A/B.**
   A quiet tone test is only a starting baseline. Once you play real familiar recordings, 100% textbook compensation often feels too sharp for the brain (which has adapted over years) and needs to be smoothly dialed back to a natural **60–75% Hearing Strength** while listening. Vocals need real-time L/R stage centering, harsh recordings need a quick notch, and quiet late-night listening needs Fletcher–Munson low-volume compensation. Above all, without **instant loudness-matched Before/After comparison**, the ear is always tricked into thinking *"louder = better"*. Static file export cannot give you that live tuning loop.
4. **Two clean tiers — zero bloat for casual users, full control for enthusiasts.**
   * If you only want effortless "set and forget" correction across Windows, the **free Base edition** keeps the interface clean, hands the curve to Equalizer APO, and rests in the system tray at **0% idle CPU**.
   * If you own a local lossless library (`.flac`, `.wv`, `.ape`, `.cue`), want `WASAPI Exclusive` for streaming apps via Live Bridge, want a 24-fader `12L + 12R` studio console, or **do** own a DSP-equipped DAC and want all three layers (*AutoEq + Personal L/R Hearing + Console Tilt*) folded into a ready-to-import hardware PEQ file — **Pro** gives you everything inside one self-contained ~58 MB desktop app (smaller than a single browser tab).

---

## Key Capabilities

### Free Base Edition (Free Forever)
* **Independent Left/Right Hearing Passport** — calm home tone check (or manual audiogram entry) that measures each ear separately, plus **L/R Stereo Stage Centering** so vocals lock back into the exact center.
* **Harshness Notch Finder & Digits-in-Noise (DIN) Speech Check** — locate and tame fatiguing frequencies without dulling the whole mix, and test speech intelligibility.
* **11,081 Built-In AutoEq Headphone Profiles** — offline database automatically merged with your personal Left/Right hearing curve.
* **One-Click System-Wide Audio via Equalizer APO** — applies your combined calibration to all Windows audio (browsers, YouTube, streaming apps, games, calls) with automatic preamp headroom protection against clipping.
* **60 FPS Real-Time Visualizers** — high-resolution dual-FFT spectrum rays, classic warm **1970s Analog VU Meters**, and beat-reactive patterns.
* **Loudness-Matched Instant A/B Comparison** — toggle Hearing Passport, Headphone EQ, or full bypass without misleading volume jumps (including middle-click on the system tray icon).
* **10 Languages** — English, Russian, Ukrainian, German, French, Spanish, Italian, Portuguese, Chinese, and Japanese.

![Free Base Hearing Passport](screenshots/screen2.png)
![Quick Instrument Tuning & A/B Comparison](screenshots/screen3.png)

---

### Pro Edition (Optional One-Time Lifetime Unlock)
* **Built-In 64-Bit Hi-Res Lossless Player (`WASAPI Exclusive` & `Shared`)** — plays `.flac`, `.wav`, `.wv` (WavPack), `.ape` (Monkey's Audio), `.mp3`, `.m4a`, `.aac`, `.ogg`, `.aiff`, gapless `.cue` images, `.m3u8` playlists, and synced `.lrc` lyrics, with modular `⚙ Player` upgrades: **60/120 FPS waveform seekbar**, **by-ear `A–B` segment loop**, **click-free micro-fade**, **full-window Album Cover Showcase**, and **instant playlist search**.
* **`✦ LiveMaster` Library Memory & `.livemaster` Sidecar Sharing** — bind custom sound curves to individual songs (`🎵`) or full albums (`💿`) with portable track fingerprints and automatic return to your general preset, plus export/import or folder auto-pickup of 3 KB `.livemaster` files.
* **Live Audio Bridge** — route any desktop or streaming app through a virtual audio cable into the internal 64-bit DSP engine and straight out to your USB DAC in `WASAPI Exclusive` mode (without Equalizer APO).
* **Dual-Channel 12×2 Studio Console (24 Faders)** — independent Left and Right 12-band parametric channels, interactive response curve with ghost step comparison, Pultec-style low-end contour, Baxandall tilt, headphone crossfeed, and studio soft-clipping.
* **Hardware DAC Parametric EQ Export** — folds all three layers (*Headphone AutoEq + Personal L/R Hearing Passport + Console Tuning*) into clean 10-band Left/Right parametric EQ files ready to import into external DSP DACs and hardware equalizers.
* **Borderless Picture-in-Picture 3D MilkDrop 2 Visualizer & 5 Tactile Hardware Skins** — *Obsidian Studio*, *Braun Daylight*, *Titanium & Ice*, *Vintage 70s Silver*, and *Tube Glass*, plus floating Album Cover PiP and Mini Player bar.

![Detached 60 FPS Live Spectrum & MilkDrop 2 Visualizer](screenshots/screen5.png)
![Inline MilkDrop 2 Shader Bar](screenshots/screen6.png)

---

## Base vs. Pro at a Glance

| Feature | Base (Free Forever) | Pro (One-Time Unlock) |
| :--- | :---: | :---: |
| Left/Right Hearing Passport, Stage Centering, Harshness & DIN Check | ✅ | ✅ |
| Offline AutoEq Database (11,081 Headphone Models) | ✅ (1 active model) | ✅ (Multi-device rack) |
| System-Wide Windows Audio via Equalizer APO | ✅ | ✅ |
| Quick Instrument Timbre Sliders, One-Click `↺ Reset` & Protected Factory Presets | ✅ | ✅ |
| `✦ LiveMaster` Step-by-Step Sculpting & Frequency-Change Chips | ✅ | ✅ |
| `✦ LiveMaster` Auto Per-Song / Per-Album Memory & `.livemaster` Sharing | — | ✅ |
| 60 FPS Borderless PiP Spectrum, 1970s Analog VU Meters & Built-In Patterns | ✅ | ✅ |
| 5-Minute Interactive Pro Interface Preview | ✅ | — |
| 64-Bit Hi-Res Player (`.flac`, `.wv`, `.ape`, `.cue`, Waveform, `A–B` Loop) | — | ✅ |
| Live Audio Bridge (`WASAPI Exclusive` for streaming apps) | — | ✅ |
| 12×2 Independent Left/Right Studio Fader Console & Curve Editor | — | ✅ |
| 3D MilkDrop 2 Preset Pack & All 5 Hardware Skins | — | ✅ |
| Hardware PEQ Export for External DSP DACs | — | ✅ |

---

## Quick Guide: What You Need for Each Setup (PC, Smartphone, TV)

* **Windows 10 / 11 PC or Laptop:**
  *What you need:* just the free app + any headphones (wired or wireless Bluetooth) or any desktop speakers / studio monitors. Nothing extra to buy.
* **Already have a clinical audiogram printout from an audiologist?**
  *What you need:* open manual audiogram entry in the app and type in your numbers in one minute (or take the guided home headphone check from scratch).
* **Android Smartphone (no extra hardware):**
  *What you need:* calibrate on PC → export the `.txt` preset file from the Export tab (`Pro`) → import it on your phone into a system equalizer app that supports preset import (such as free *Wavelet* or *Poweramp Equalizer*).
* **iPhone (or any phone with full independent Left / Right ear processing):**
  *What you need:* calibrate on PC → load the exported preset file (`Pro`) into any compatible pocket Bluetooth DAC or compact `USB-C` DSP adapter with onboard parametric EQ (`PEQ`) memory (available across budget and audiophile tiers) → plug in headphones.
* **TV connected to a PC or compact Windows Mini-PC (via HDMI):**
  *How it works:* movies, YouTube, and IPTV run on the PC / silent Windows Mini-PC next to the TV, while the TV acts as the big screen and speakers.
  *What you need:* an `HDMI` cable to the TV + the free app (full independent `L/R` ear calibration, speech clarity, night mode, and any Bluetooth headphones paired to the Mini-PC work natively).
* **TV with an Android TV / Google TV Box (watching YouTube, IPTV, and movies through the box):**
  *What you need:* set the box's audio output to `PCM (Stereo)` → install a preset-capable equalizer app (*Wavelet* or *Poweramp Equalizer*) on the box → load your exported preset file (`Pro`).
* **Standalone Smart TV / Cable TV (built-in TV channels & apps):**
  *Via a nearby laptop or Windows Mini-PC (no DSP DAC needed):* connect the TV's audio output to a stereo `Line-In` (or inexpensive USB `Line-In` / optical capture input) on the Mini-PC → turn on **Live Audio Bridge** (`Pro`), and the Mini-PC processes the TV audio in real time out to your speakers or headphones.
  *No PC (standalone with headphones):* any pocket Bluetooth DAC/receiver with onboard `PEQ` memory preloaded with your preset (`Pro`) + headphones (pairs wirelessly to the TV's Bluetooth).
  *No PC (standalone with external speakers):* a compact audio adapter or streamer with onboard `L/R` parametric EQ (`PEQ`) placed between the TV's optical audio output and your speakers/amp + the exported `LEFT / RIGHT` preset files (`Pro`).
* **How much hearing asymmetry / loss can it compensate?**
  *Effective range:* age-related or musician hearing shifts, left/right ear asymmetry, and mild-to-moderate acoustic trauma (dips up to **`30–35 dB`**, compensated safely without blasting volume, plus targeted notch cuts for painful/harsh frequencies). Severe hearing loss (`50+ dB`) requires a medical hearing aid with multi-band WDRC compression.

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
