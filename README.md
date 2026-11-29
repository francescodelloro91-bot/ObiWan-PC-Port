<p align="center">
  <img src="screenshots/frame_07.jpg" width="100%" alt="Obi-Wan fighting in the Jedi Temple, running in the native PC port">
</p>

<h1 align="center">⚔️ Star Wars: Obi-Wan — Native PC Port</h1>

<p align="center">
  <b>The 2001 Xbox exclusive, running natively on Windows. No emulator.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-WORK%20IN%20PROGRESS-orange?style=for-the-badge" alt="Work in progress">
  <img src="https://img.shields.io/badge/renderer-Direct3D%2011-blue?style=for-the-badge" alt="Direct3D 11">
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6?style=for-the-badge" alt="Windows">
  <img src="https://img.shields.io/badge/future%20target-PS%20Vita-003791?style=for-the-badge" alt="PS Vita">
</p>

> [!WARNING]
> **Work in progress — not released yet.**
> The port is playable in many places but still under development: bugs, rare crashes and missing effects are expected.
> There is no download yet. This page tracks the progress of the project.

---

## 🎬 Video

<p align="center">
  <a href="https://www.youtube.com/watch?v=Oz9wkzGaKdc">
    <img src="screenshots/video_youtube_play.jpg" width="80%" alt="Watch the port on YouTube">
  </a>
</p>
<p align="center"><a href="https://www.youtube.com/watch?v=Oz9wkzGaKdc"><b>▶ Watch some moments of the port on YouTube</b></a></p>

## 🌌 What is this?

*Star Wars: Obi-Wan* (LucasArts, 2001) was released only on the original Xbox and never came to PC.
This project brings it to Windows **without emulating the console**: the game's original x86 code is loaded and executed directly, while the Xbox-specific parts (kernel, GPU, audio, controller) are replaced by PC implementations written from scratch.

Goal: **the best possible version of the game, faithful to the original**, with all the advantages of a modern PC.

## ✨ What already works

| | |
|---|---|
| 🎮 **Gameplay** | Boot to menu, new game, saves, lightsaber and Force combat |
| 🗺️ **Tested levels** | Chapters 1–5 (Coruscant, Jedi Temple, swamp and more) |
| 🖥️ **Graphics** | Direct3D 11 renderer, **proper 16:9 widescreen**, internal resolution up to 4K and beyond |
| 🚀 **Performance** | Stable **60 fps**, MSAA up to 8x |
| 🖼️ **HD textures** | High-resolution texture pack, streamed in the background without stutter |
| 🔵 **Lightsaber** | New **glow** around the blade, sharper blade |
| 🔊 **Audio** | Music, voices and sound effects |
| 🕹️ **Controller** | Xbox controller via XInput |
| 🌍 **Language** | The language is the one of your own game copy: it will work with any version (English, Italian, etc.). The screenshots show the Italian version |
| ⚙️ **Graphics menu** | In-game settings (F10 / Back+Y) |
| ✨ **ReShade & DLSS 5** | The port is ready for **ReShade** and the **DLSS 5** filter (through ReShade), for those who want to push the graphics even further |

## 📸 Gallery

<p align="center">
  <img src="screenshots/frame_01.jpg" width="49%">
  <img src="screenshots/frame_02.jpg" width="49%">
</p>
<p align="center">
  <img src="screenshots/frame_03.jpg" width="49%">
  <img src="screenshots/frame_04.jpg" width="49%">
</p>
<p align="center">
  <img src="screenshots/frame_05.jpg" width="49%">
  <img src="screenshots/frame_06.jpg" width="49%">
</p>
<p align="center">
  <img src="screenshots/frame_07.jpg" width="49%">
  <img src="screenshots/frame_08.jpg" width="49%">
</p>
<p align="center">
  <img src="screenshots/frame_09.jpg" width="49%">
  <img src="screenshots/frame_10.jpg" width="49%">
</p>
<p align="center">
  <img src="screenshots/frame_11.jpg" width="49%">
  <img src="screenshots/frame_12.jpg" width="49%">
</p>
<p align="center">
  <img src="screenshots/frame_13.jpg" width="49%">
</p>

<p align="center"><i>Frames taken from the video, captured from the port running on PC in 4K.</i></p>

## 🔧 How it works (in short)

```
 Original XBE (x86 code)  ──►  loaded into memory on Windows
          │
          ├── Xbox kernel      ──►  HLE: functions rewritten for Windows
          ├── NV2A GPU         ──►  commands translated to Direct3D 11
          │                         (vertex shaders, register combiners → pixel shaders)
          ├── Audio            ──►  streams and effects to Windows audio
          └── Controller       ──►  XInput
```

- **No CPU emulation**: the game code runs at the native speed of the processor.
- **GPU at command level**: Xbox GPU commands are read and recreated with modern D3D11 shaders.
- **Optional enhancements** on top of the original rendering: widescreen, high resolution, MSAA, HD textures, lightsaber glow.

## 🛣️ Roadmap

- [x] Boot, menus, saves
- [x] Chapters 1–5 playable
- [x] 60 fps, 16:9 widescreen, high resolution, MSAA
- [x] HD textures
- [x] Lightsaber glow
- [x] ReShade and DLSS 5 ready
- [ ] Full test of every level up to the end credits
- [ ] Missing graphics effects (cube maps, depth-compare shadows)
- [ ] Fix a rare audio crash
- [ ] Polish the lightsaber (tip, fast movement)
- [ ] Polish DLSS 5 (small artifacts)
- [ ] **PS Vita port** (static recompilation)

## ❓ FAQ

**Can I download it?**
Not yet. The project is still in development.

**Will I need the original game?**
Yes. The port does not and will never include any game files: you will need your own original copy of *Star Wars: Obi-Wan* for Xbox.

**Which language will it be in?**
The language of your own game copy. The port uses the files from your ISO, so it will work with any version and language. I develop and test it with the Italian version because I'm Italian.

**Why not just use an emulator?**
A native port is lighter, more stable and allows enhancements (widescreen, HD textures, new effects) that are impossible or awkward with an emulator.

## ⚖️ Legal

Unofficial, non-profit fan project. Not affiliated with Lucasfilm, LucasArts, Disney or Microsoft.
*Star Wars* and *Obi-Wan* are trademarks of their respective owners. This repository does not distribute ISOs, executables or game assets.

---

<details>
<summary>🇮🇹 <b>In breve, in italiano</b></summary>

<br>

Port nativo per PC di *Star Wars: Obi-Wan* (Xbox, 2001), **senza emulatore** e **ancora in sviluppo**: niente download per ora.
Già funzionano: capitoli 1–5, 60 fps, widescreen 16:9, alta risoluzione, MSAA, texture HD, nuovo alone della spada laser, audio, controller Xbox, predisposizione per ReShade e DLSS 5.
Servirà una copia originale del gioco; la lingua sarà quella della propria ISO.

</details>

<p align="center"><b>May the Force be with you.</b> ⭐ Star the repo to follow the progress!</p>
