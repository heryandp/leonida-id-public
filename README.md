<div align="center">

<img src="assets/icon.png" alt="LeonidaID Icon" width="180" />

# LeonidaID

**Indonesian & Regional Language Subtitles, Menus, and HUD for Grand Theft Auto VI (PS5)**

[![Version](https://img.shields.io/badge/Version-v0.2.2-ff4b91?style=for-the-badge)](https://github.com/heryandp/leonida-id-public/releases/tag/v0.2.2)
[![Platform](https://img.shields.io/badge/Platform-PS5-0070d1?style=for-the-badge&logo=playstation)](https://github.com/heryandp/leonida-id-public)
[![Title ID](https://img.shields.io/badge/Title%20ID-PPSA38500-7c3aed?style=for-the-badge)](https://github.com/heryandp/leonida-id-public)
[![Author](https://img.shields.io/badge/Author-hax0rnesia-1f2937?style=for-the-badge)](https://github.com/heryandp/leonida-id-public)
[![License](https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge)](LICENSE)
[![Support on Saweria](https://img.shields.io/badge/Support%20on-Saweria-fa8231?style=for-the-badge&logo=buymeacoffee&logoColor=white)](https://saweria.co/heryandp)

</div>

---

## About

**LeonidaID** translates **GTA VI** story dialogue, NPC conversations, cutscenes, menus, HUD, and controller prompts directly while you play on PS5 — **without modifying any game files on disk**.

Street names, character names, brands, and button icons stay intact so everything remains clear and authentic to the game.

> **Important — Subtitles & Text Only:** **LeonidaID** is strictly a language translation mod (subtitles, dialogue, menus, and HUD). It does **not** include any performance fixes, FPS boosts, game bug fixes, or trainer/cheat features.

---

## Highlights

| Feature | Details |
| :--- | :--- |
| **Game & Version** | Grand Theft Auto VI (`EP1004-PPSA38500_00`, v`01.002.001`) |
| **Coverage** | **575,000+ lines** covering Story, Missions, NPCs, Cutscenes, Menus, HUD, and Minigames |
| **Safe & Clean** | Runs in memory — your original game files stay untouched |
| **Instant Switcher** | Press **`L1 + R1 + D-Pad Down`** anytime to toggle **Selected Language ↔ OFF (English)** |
| **On-Screen Status** | Shows a native PS5 notification when active and whenever toggled |
| **Compatibility** | Works alongside **LPZ-Framegen**, **LeonidaLoader**, **VI-Patch**, **BackPork**, **CheatRunner**, and **LeonidaID Radio** |
| **Author** | `hax0rnesia` |

---

## Known Issues & Compatibility

- **Standalone ELFs Only (`v0.2.0+`):** Starting in `v0.2.0`, the `105 MiB` All-in-One package is discontinued due to PS5 memory pressure (`CE-108255-1`). Pick the single-language `.elf` you want (`~26–27 MiB` each).
- **Load Order with `LPZ-Framegen`:** Launch **`LeonidaID_<CODE>.elf` before `LPZ-Framegen`** so `L1 + R1 + D-Pad Down` remains active even if `LPZ` is disabled mid-game.
- **Game Close, PS5 User Switch & ELF Reload Fix (`v0.2.2`):** Eliminated stale cross-session vtable caching so `GetString` hooks re-attach cleanly on every relaunch; added `fchmod(0666)` on `/gta6id` shm for cross-user UID switches, `PID + CR3` liveness & physical-map cache reset, and UDP `"LIDQ"` graceful instance replacement on port `49661` (re-sending any `LeonidaID_<CODE>.elf` cleanly unhooks and replaces the previous daemon — no PS5 reboot or re-HEN needed).
- **Leonida Menu v0.5b Indonesian UI (`LeonidaID_ID.elf`, `v0.2.2`):** Automatically writes the validated Indonesian `/data/leonida/language.json` (`1,731` translated menu strings + `202` native, `75 KB` raw / `56 KB` loaded text) on startup so `LeonidaLoader v0.5b` opens in Bahasa Indonesia automatically (in-game refresh: **Settings → Language file** OFF → ON).
- **Translation Polish (`v0.2.1`):** Contextual cleanup across `id`, `jv`, `su`, `min`, and `btw` replacing awkward literal `"tai"` / `"taek"` / `"tahi"` expressions with natural equivalents (`sial` / `sialan` / `omong kosong` / `urusan`).
- **Companions Supported (`v0.2.1` Fix):** Allocates a dedicated `64 KB` executable memory block at `base + 0x0e840000` (via a one-shot 124 B pad-slot loader that restores `pad_slot` and zeroes temporary `.text`/`.bss` slots immediately), leaving **zero permanent bytes** in `eboot.bin` `.text` (`0x08f692e0..0x08f6c000`) or `.bss` (`0x0e7c6...`). Fully compatible alongside **VI-Patch v1.9.2** (`0xE800000..0xE840000`), **ps-patch-system**, **LPZ-Framegen**, **LeonidaLoader v0.5b**, **BackPork**, **CheatRunner**, and **LeonidaID Radio**.
- **Safe-Memory Conflict Protection (`v0.2.1`):** Before patching and during runtime (~2s watchdog), verifies dedicated block state (`0x0e848000`), block integrity, and all `144` `FindTextEntry` callsites. If another mod conflicts or overwrites the cave, **LeonidaID** restores active hooks cleanly, frees `/gta6id` shared memory (`munmap`/`shm_unlink`) with zero leak, shows a PS5 debug popup (`Cek /data/GTA6-ID/patch.log`), and exits only the `.elf` without crashing the game.
- **Translation Scope:** This payload only patches in-game text and subtitles. It does **not** fix game bugs, crashes, or frame-rate/performance issues.

---

## Included Languages (`v0.2.2` Standalone Editions)

| Language | Style / Dialect | Status | Download (`v0.2.2`) |
| :--- | :--- | :--- | :--- |
| **Indonesian** | Casual Everyday (`gue` / `lo`) | Included (`100%`) | [LeonidaID_ID.elf](https://github.com/heryandp/leonida-id-public/releases/download/v0.2.2/LeonidaID_ID.elf) (`26.11 MiB`) |
| **Javanese** | Ngapak Banyumasan (`inyong` / `ko`) | Included (`100%`) | [LeonidaID_JV.elf](https://github.com/heryandp/leonida-id-public/releases/download/v0.2.2/LeonidaID_JV.elf) (`26.70 MiB`) |
| **Sundanese** | Loma / Kasar (`aing` / `maneh`) | Included (`100%`) | [LeonidaID_SU.elf](https://github.com/heryandp/leonida-id-public/releases/download/v0.2.2/LeonidaID_SU.elf) (`27.31 MiB`) |
| **Minang** | Baso Minang (`awak` / `waang`) | Included (`100%`) | [LeonidaID_MIN.elf](https://github.com/heryandp/leonida-id-public/releases/download/v0.2.2/LeonidaID_MIN.elf) (`26.22 MiB`) |
| **Betawi** | Betawi / Spoken Jakarta (`gue` / `lu`) | Included (`100%`) | [LeonidaID_BTW.elf](https://github.com/heryandp/leonida-id-public/releases/download/v0.2.2/LeonidaID_BTW.elf) (`25.95 MiB`) |

> **Transparency Note:** All translations in this project are generated using LLMs (**gpt-6-luna** and **haiku5.5**) with custom dialect guidelines and automated tag validation. If you spot awkward phrasing or translation errors in-game, feedback and reports are welcome.

---

## Screenshots

<table>
  <tr>
    <td><a href="assets/screenshots/screenshot_01.jpg"><img src="assets/screenshots/screenshot_01.jpg" alt="LeonidaID Screenshot 1" /></a></td>
    <td><a href="assets/screenshots/screenshot_02.jpg"><img src="assets/screenshots/screenshot_02.jpg" alt="LeonidaID Screenshot 2" /></a></td>
    <td><a href="assets/screenshots/screenshot_03.jpg"><img src="assets/screenshots/screenshot_03.jpg" alt="LeonidaID Screenshot 3" /></a></td>
  </tr>
  <tr>
    <td><a href="assets/screenshots/screenshot_04.jpg"><img src="assets/screenshots/screenshot_04.jpg" alt="LeonidaID Screenshot 4" /></a></td>
    <td><a href="assets/screenshots/screenshot_05.jpg"><img src="assets/screenshots/screenshot_05.jpg" alt="LeonidaID Screenshot 5" /></a></td>
    <td><a href="assets/screenshots/screenshot_06.jpg"><img src="assets/screenshots/screenshot_06.jpg" alt="LeonidaID Screenshot 6" /></a></td>
  </tr>
  <tr>
    <td><a href="assets/screenshots/screenshot_07.jpg"><img src="assets/screenshots/screenshot_07.jpg" alt="LeonidaID Screenshot 7" /></a></td>
    <td><a href="assets/screenshots/screenshot_08.jpg"><img src="assets/screenshots/screenshot_08.jpg" alt="LeonidaID Screenshot 8" /></a></td>
    <td><a href="assets/screenshots/screenshot_09.jpg"><img src="assets/screenshots/screenshot_09.jpg" alt="LeonidaID Screenshot 9" /></a></td>
  </tr>
  <tr>
    <td><a href="assets/screenshots/screenshot_10.jpg"><img src="assets/screenshots/screenshot_10.jpg" alt="LeonidaID Screenshot 10" /></a></td>
    <td><a href="assets/screenshots/screenshot_11.jpg"><img src="assets/screenshots/screenshot_11.jpg" alt="LeonidaID Screenshot 11" /></a></td>
    <td></td>
  </tr>
</table>

---

## How to Install

### Option 1 — PS5 Payload Manager (Recommended)
1. Open **PS5 Payload Manager** on your console.
2. Add this URL under **Custom Sources**:
   ```text
   https://raw.githubusercontent.com/heryandp/leonida-id-public/main/payloads.json
   ```
3. Download and run your preferred language edition (**`LeonidaID (Indonesian / Javanese / Sundanese / Minang / Betawi)`**) from the dashboard.
4. Launch **GTA VI** — a PS5 popup confirms when the patch is active.

### Option 2 — Manual ELF Loader
1. Download your chosen `LeonidaID_<CODE>.elf` (`ID`, `JV`, `SU`, `MIN`, or `BTW`) from [Release v0.2.2](https://github.com/heryandp/leonida-id-public/releases/tag/v0.2.2).
2. Send it to your PS5 using any ELF loader (port `9021`) before or during the game.
3. Wait for the PS5 notification: `⚡ LeonidaID Aktif: <Language> (Made by hax0rnesia • L1+R1+Bawah: Ganti)`.

---

## In-Game Controls

| Button Combo | Action |
| :--- | :--- |
| **`L1 + R1 + D-Pad Down`** | Toggle active language (**Selected Language ↔ OFF / English**) |

> **Tip:** Subtitles update immediately on the next line; menus refresh when you switch tabs or reopen them.

---

## Companion Mod — LeonidaID Radio

Want to listen to **live Indonesian FM radio** while driving around Leonida? Check out our companion PS5 payload **[LeonidaID Radio (`heryandp/leonida-id-radio-public`)](https://github.com/heryandp/leonida-id-radio-public)**:

- **52 Live Indonesian Stations** (`HTTP` & `HTTPS` MP3 — Hardrock FM, I-Radio, Trax FM, Prambors, Elshinta, RRI Pro 1, Global Radio, V Radio, RDI, Dahlia FM, Suara Giri, and more)
- **Native Radio Wheel + Controller & Web UI**: Switch stations in-game with **`L3 + D-Pad Left / Right`** or via mobile/PC browser at `http://<PS5-IP>:9095`
- **Runs Alongside LeonidaID**: Separate ELF & lock port, compatible with **`LeonidaID_<CODE>.elf` (`v0.2.0+`)** and `nanoDNS`
- **Download**: **[v0.1.0-alpha (Pre-release)](https://github.com/heryandp/leonida-id-radio-public/releases/tag/v0.1.0-alpha)**

---

## Support the Project

Enjoying GTA VI in Indonesian or looking forward to the Javanese and Sundanese editions? Support the project on **Saweria** to help cover translation costs and keep future updates free for everyone:

<div align="center">

[![Support via Saweria](https://img.shields.io/badge/Donate%20via%20Saweria-saweria.co%2Fheryandp-fa8231?style=for-the-badge&logo=ko-fi&logoColor=white)](https://saweria.co/heryandp)

**[https://saweria.co/heryandp](https://saweria.co/heryandp)**

*Thank you for supporting local language mods for the community!*

</div>

---

## Disclaimer & License

- Unofficial fan-made localization. No copyrighted game files are included or distributed here.
- Licensed under the [MIT License](LICENSE) — Copyright (c) 2026 **hax0rnesia**.
