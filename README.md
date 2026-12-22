<div align="center">

<img src="assets/icon.png" alt="LeonidaID Icon" width="180" />

# LeonidaID

**Indonesian & Regional Language Subtitles, Menus, HUD, and +62 Visual Overhaul for Grand Theft Auto VI (PS5)**

[![Version](https://img.shields.io/badge/Version-v0.3.0-ff4b91?style=for-the-badge)](https://github.com/heryandp/leonida-id-public/releases/tag/v0.3.0)
[![Platform](https://img.shields.io/badge/Platform-PS5-0070d1?style=for-the-badge&logo=playstation)](https://github.com/heryandp/leonida-id-public)
[![Title ID](https://img.shields.io/badge/Title%20ID-PPSA38500-7c3aed?style=for-the-badge)](https://github.com/heryandp/leonida-id-public)
[![Author](https://img.shields.io/badge/Author-hax0rnesia-1f2937?style=for-the-badge)](https://github.com/heryandp/leonida-id-public)
[![License](https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge)](LICENSE)
[![Support on Saweria](https://img.shields.io/badge/Support%20on-Saweria-fa8231?style=for-the-badge&logo=buymeacoffee&logoColor=white)](https://saweria.co/heryandp)

</div>

---

## About

**LeonidaID** translates **GTA VI** story dialogue, NPC conversations, cutscenes, menus, HUD, and controller prompts in real time on PS5 — and replaces loading screens, boot intro stinger, vehicle brand emblems, pause/chapter/menu branding, smartphone UI/wallpapers, and DualSense Settings diagrams in memory **without modifying any game files on disk**.

Street names, character names, brands, weapon categories, and button icons stay intact so everything remains clear and authentic to the game.

> **Important — Localization & Visual Textures Only:** **LeonidaID** does **not** include game performance fixes, FPS boosts, bug patches, or trainer/cheat features.

---

## Highlights

| Feature | Details |
| :--- | :--- |
| **Game & Version** | Grand Theft Auto VI (`EP1004-PPSA38500_00`, v`01.002.001`) |
| **Text Coverage** | **575,000+ lines** covering Story, Missions, NPCs, Cutscenes, Menus, HUD, and Minigames |
| **+62 Visual Packs** | **37 Loading Screens** (`146` textures), **30fps Intro Stinger** (`RSG_STINGER.bk2`), **45 Vehicle Logos**, **VI LeonidaID** + **Nusantara Menu BGs** + **19 Chapter Titles**, **42 Phone App Icons + 21 Stock iOS Wallpapers**, and **Limited Edition DualSense** (`splash-assets-v1`) |
| **Auto Sync & Hotfix** | BearSSL HTTPS **SHA-256 asset checker** (`assets_sha256.txt`), **OTA Hotfix Packs** (`hotfix-v1`), **LeonidaMenu v0.6 OTA** (`/data/leonida/lang/language.json`), and local TSV overrides (`/data/GTA6-ID/overrides/`) |
| **Install Options** | Runtime **ELF payload** (all 5 languages + intro/loading screens) **or** **Update fPKG** (`01.002.003`, Indonesian, no ELF needed) |
| **Safe & Clean** | ELF mode streams textures over `64 KB` shared memory (`0 MB` RAM cache) without touching disk; Update fPKG patches `7` files in-place (`+0 B / -0 B`, `eboot.bin` untouched) |
| **Instant Switcher** | Press **`L1 + R1 + D-Pad Down`** anytime to toggle **Selected Language ↔ OFF (English)** |
| **Compatibility** | Works alongside **LPZ-Framegen**, **LeonidaLoader**, **VI-Patch**, **BackPork**, **CheatRunner**, and **LeonidaID Radio** |
| **Author** | `hax0rnesia` |

---

## What's New in `v0.3.0`

- **37 Indonesian (+62) Loading Screens (`146` textures):** Authentic GTA VI cel-shaded parody artwork featuring viral Indonesian creators & celebrities with modest attire and Nusantara accents, downloaded once from [`splash-assets-v1`](https://github.com/heryandp/leonida-id-public/releases/tag/splash-assets-v1) and streamed over `64 KB` shared memory.
- **Custom 30fps Intro Stinger (`RSG_STINGER.bk2`):** Replaces the boot Rockstar stinger video (`1920x1080` `30 fps` with original audio) via a `BinkOpen` (`BINKFROMMEMORY`) hook with BearSSL SHA-256 OTA sync (`/data/GTA6-ID/assets/stinger/RSG_STINGER.bk2`).
- **45 Real Vehicle Brand Logos (`vehicle_brands.ls62`):** Replaces `blip_vehicle_brand_*` HUD and catalog emblems with real-world automotive and motorcycle marques.
- **Expanded UI Branding (`ui_branding.ls62`, `51` textures):** Replaces the Pause Menu `VI` emblem with **VI LeonidaID**, themes `7` menu backgrounds with Nusantara motifs (Monas, Komodo, Prambanan, Gunungan, Cenderawasih, Batik Fan), translates `19` chapter titles (`PROLOG` – `BAB V`), and refreshes `24` map `blip_app_*` icons.
- **Smartphone Icons & Stock iOS Wallpapers (`ttdb_ui_phone.tt62`, `63` textures):** Uses a 2nd AMPR `.ttpf` target (`ttdb_ui.ttpf`) to replace `42` in-phone app icons (`128x128` + `64x64`) and `21` official Apple stock iOS 14–17 wallpapers (`512x1024`).
- **GTA VI DualSense Skin (`platform_ui.tt62`):** Themes the Settings controller diagram via the AMPR vtable hook (launch the ELF before GTA VI starts so `.ttpf` packs are intercepted on load).
- **BearSSL SHA-256 Asset Auto-Sync (`assets_sha256.txt`):** Verifies all `41` cached packs + `RSG_STINGER.bk2` (`42` entries) at startup against `splash-assets-v1` and re-downloads only modified or corrupted files (falls back cleanly to disk cache offline).
- **OTA Translation Hotfixes & LeonidaMenu v0.6 Sync (`hotfix-v1`):** Automatically hot-reloads delta `hotfix_<lang>.pack` files and keeps `/data/leonida/lang/language.json` (`2,418` translated menu strings) updated for `LeonidaID_ID.elf`.
- **Local TSV Translation Overrides (`/data/GTA6-ID/overrides/override_<lang>.tsv`):** Drop-in 2-column (`<hash>\t<new_text>`) or 3-column (`<hash>\t<orig_text>\t<new_text>`) override files reloaded on every game launch (`local override > OTA hotfix > embedded pack`).
- **Terminology Polish Across All 5 Languages:** Preserves natural terms (`Shotgun`, `Assault Rifle`, `Tactical Rifle`, `Sniper Rifle`, named `... Sniper` rifles, and `Buck Me`) while refining `Magasin`, `Topi`, `Masker Buff`, and `Sandal Selop`.
- **Simple Config File (`/data/GTA6-ID/config.txt`):** Auto-created on first launch with 3 toggles (`intro_stinger=1`, `loading_screen=1`, `ota=1`) to disable the intro stinger, loading screens, or OTA checks while keeping subtitles, vehicle logos, UI branding, DualSense, phone UI, and LeonidaMenu active.

---

## Known Issues & Compatibility

- **Standalone ELFs Only (`v0.2.0+`):** Pick the single-language `.elf` matching your preferred subtitle language (`~26–27 MiB` each).
- **Load Order with `LPZ-Framegen` & AMPR Hook:** Launch **`LeonidaID_<CODE>.elf` before starting GTA VI and before `LPZ-Framegen`** so `L1 + R1 + D-Pad Down` remains active and `platform.ttpf` / `ttdb_ui.ttpf` are hooked on load.
- **Categorized Asset Paths (`/data/GTA6-ID/assets/`):** Asset packs are organized into `loading_screens/`, `vehicle_brands/`, `ui_branding/`, and `stinger/` (legacy `/data/GTA6-ID/loading_screens/` files are migrated automatically without re-downloading).
- **Game Close, PS5 User Switch & ELF Reload (`v0.2.2+`):** Re-sending any `LeonidaID_<CODE>.elf` uses UDP `"LIDQ"` on port `49661` to cleanly unhook and replace the running daemon — no PS5 reboot required.
- **LeonidaMenu v0.6 Indonesian UI (`LeonidaID_ID.elf`):** Automatically writes and OTA-syncs `/data/leonida/lang/language.json` (`2,418` translated menu strings) on startup.
- **Companions & Conflict Protection:** Uses a dedicated `64 KB` executable block at `base + 0x0e840000` compatible with **VI-Patch** (`0xE800000..0xE840000`), **ps-patch-system**, **LPZ-Framegen**, **LeonidaLoader**, **BackPork**, **CheatRunner**, and **LeonidaID Radio**. Runtime conflict detection restores hooks and frees `/gta6id` shared memory cleanly if overwritten.

---

## Included Languages (`v0.3.0` Standalone Editions)

| Language | Style / Dialect | Status | Download (`v0.3.0`) |
| :--- | :--- | :--- | :--- |
| **Indonesian** | Casual Everyday (`gue` / `lo`) | Included (`100%`) | [LeonidaID_ID.elf](https://github.com/heryandp/leonida-id-public/releases/download/v0.3.0/LeonidaID_ID.elf) (`26.28 MiB`) |
| **Javanese** | Ngapak Banyumasan (`inyong` / `ko`) | Included (`100%`) | [LeonidaID_JV.elf](https://github.com/heryandp/leonida-id-public/releases/download/v0.3.0/LeonidaID_JV.elf) (`26.84 MiB`) |
| **Sundanese** | Loma / Kasar (`aing` / `maneh`) | Included (`100%`) | [LeonidaID_SU.elf](https://github.com/heryandp/leonida-id-public/releases/download/v0.3.0/LeonidaID_SU.elf) (`27.45 MiB`) |
| **Minang** | Baso Minang (`awak` / `waang`) | Included (`100%`) | [LeonidaID_MIN.elf](https://github.com/heryandp/leonida-id-public/releases/download/v0.3.0/LeonidaID_MIN.elf) (`26.36 MiB`) |
| **Betawi** | Betawi / Spoken Jakarta (`gue` / `lu`) | Included (`100%`) | [LeonidaID_BTW.elf](https://github.com/heryandp/leonida-id-public/releases/download/v0.3.0/LeonidaID_BTW.elf) (`26.09 MiB`) |

> **Transparency Note:** Translations are generated using LLMs with custom dialect guidelines, manual community refinements, and automated RAGE tag validation. Feedback and bug reports are always welcome.

---

## Screenshots

<table>
  <tr>
    <td><a href="assets/screenshots/screenshot_12.jpg"><img src="assets/screenshots/screenshot_12.jpg" alt="LeonidaID Phone UI Icons" /></a></td>
    <td><a href="assets/screenshots/screenshot_13.jpg"><img src="assets/screenshots/screenshot_13.jpg" alt="LeonidaID Stock iOS Wallpapers Picker" /></a></td>
    <td><a href="assets/screenshots/screenshot_14.jpg"><img src="assets/screenshots/screenshot_14.jpg" alt="LeonidaID Phone UI with iOS Wallpaper" /></a></td>
  </tr>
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
4. Launch **GTA VI** with an internet connection on first launch so all `41` visual packs and `RSG_STINGER.bk2` download automatically.

### Option 2 — Manual ELF Loader
1. Download your chosen `LeonidaID_<CODE>.elf` (`ID`, `JV`, `SU`, `MIN`, or `BTW`) from [Release v0.3.0](https://github.com/heryandp/leonida-id-public/releases/tag/v0.3.0).
2. Send it to your PS5 using any ELF loader (port `9021`) before starting GTA VI.
3. Wait for the PS5 notification: `⚡ LeonidaID Aktif: <Language> (Made by hax0rnesia • L1+R1+Bawah: Ganti)`.

### Option 3 — Update fPKG (`01.002.003`, Indonesian Only)

No runtime ELF payload required — zero overhead and zero audio stutter. Built for **GTA VI `EP1004-PPSA38500_00`** (`01.002.003`, built with **Onix Hub v18**).

- **Download:** [https://gofile.io/d/8IrmNCoU](https://gofile.io/d/8IrmNCoU)
- **Password:** `leonidaid`
- **Filename:** `EP1004-PPSA38500_00-GRANDTHEFTAUTO00_01_002_003_ID_RUS.pkg`
- **Size:** `769.88 MiB` (`807,276,169` bytes)
- **SHA-256:** `3c3b69ad1f9ff2f98a9a9b7eadcd749589970c61c3db5e50c732d6e4f2a51324`

**Included (7 files, `+0 B / -0 B`, `571,296` translated rows):**
- `data_concat.rpf` — `1,114/1,114` tables, `319,850` Bahasa Indonesia rows (menus, HUD, global text) in the **Русский (Russian)** slot
- `pack/shared_minigame000/shared_minigame000_concat.rpf` — `6/6` tables, `1,718/1,769` Bahasa Indonesia rows (minigame dialogue)
- `pack/story000/story000_concat.rpf` — `1,227/1,227` tables, `249,728/253,810` Bahasa Indonesia rows (story, cutscene & mission dialogue)
- `textures_concat.rpf` — `96/96` textures (UI branding, Nusantara menu BGs, chapter titles, 45 vehicle brand logos)
- `data/ttdb/ui/platform.ttpf` — `1/1` Limited Edition DualSense diagram
- `data/ttdb/vehicles/ttdb_vehicles.ttpf` — `7/7` vehicle emblem textures
- `data/ttdb/ui/ttdb_ui.ttpf` — `63/63` phone app icons & stock iOS wallpapers

> **Not included:** Intro stinger & loading screens remain original, and **`eboot.bin` is untouched** (prevents `CE-108255-1`). Voice audio remains English.

**Install steps (required order: `01.002.001` → `01.002.002` → `01.002.003`):**
1. Make sure clean base **`01.002.001`** (`EP1004-PPSA38500_00-GRANDTHEFTAUTO00.pkg`) is installed.
2. Install **`01.002.002`** first, then install **`01.002.003`** (`EP1004-PPSA38500_00-GRANDTHEFTAUTO00_01_002_003_ID_RUS.pkg`) via **Debug Settings → Game → Package Installer** (or **Onix Hub**).
3. **Do not send/run `LeonidaID.elf`** when using this Update fPKG.
4. Set your PS5 / game language to **Русский (Russian)** — menus, HUD, and dialogue subtitles appear in **Bahasa Indonesia**.

> **Note:** PS5 `LIH` updates merge directly into `/user/app/PPSA38500/app.pkg` and cannot be uninstalled separately without reinstalling the base game.
>
> **Backport Base PKG Compatibility Warning:** This Update fPKG is digest-locked to the exact non-backport `01.002.001` base (`EP1004-PPSA38500_00-GRANDTHEFTAUTO00.pkg`, chained through `01.002.002`). It **will fail to install** on **backport base PKGs** or dumps with a different digest. If you use a backport base PKG, use **Option 1 / Option 2 (`LeonidaID_ID.elf` v0.3.0)** instead, or rebuild the Update fPKG in **Onix Hub** against your own base `.pkg`.

---

## Configuration (`/data/GTA6-ID/config.txt`)

LeonidaID automatically creates `/data/GTA6-ID/config.txt` on first launch (`1` = ON, `0` = OFF):

```ini
# LeonidaID Config (1 = ON, 0 = OFF)
intro_stinger=1
loading_screen=1
ota=1
```

| Key | Default | Description |
| :--- | :---: | :--- |
| `intro_stinger` | `1` | Set to `0` to disable custom `RSG_STINGER.bk2` replacement and keep Rockstar's original boot stinger |
| `loading_screen` | `1` | Set to `0` to keep original GTA VI loading screens and skip downloading `loading_screen_*.ls62` packs |
| `ota` | `1` | Set to `0` for offline mode (skips background GitHub checks; cached local hotfixes & overrides still load) |

> **Note:** Language/subtitles, vehicle logos, UI branding, DualSense skin, phone UI/wallpapers, and LeonidaMenu language remain active. Restart GTA VI or re-send the ELF after editing `config.txt`.

---

## In-Game Controls

| Button Combo | Action |
| :--- | :--- |
| **`L1 + R1 + D-Pad Down`** | Toggle active language (**Selected Language ↔ OFF / English**) |

> **Tip:** Subtitles update immediately on the next line; menus refresh when you switch tabs or reopen them.

---

## Companion Mod — LeonidaID Radio

Want to listen to **live Indonesian FM radio** while driving around Leonida? Check out **[LeonidaID Radio (`heryandp/leonida-id-radio-public`)](https://github.com/heryandp/leonida-id-radio-public)**:

- **52 Live Indonesian Stations** (`HTTP` & `HTTPS` MP3 — Hardrock FM, I-Radio, Trax FM, Prambors, Elshinta, RRI Pro 1, Global Radio, V Radio, RDI, Dahlia FM, Suara Giri, and more)
- **Native Radio Wheel + Controller & Web UI**: Switch stations in-game with **`L3 + D-Pad Left / Right`** or via mobile/PC browser at `http://<PS5-IP>:9095`
- **Runs Alongside LeonidaID**: Separate ELF & lock port, compatible with **`LeonidaID_<CODE>.elf`** and `nanoDNS`
- **Download**: **[v0.1.0-alpha (Pre-release)](https://github.com/heryandp/leonida-id-radio-public/releases/tag/v0.1.0-alpha)**

---

## Content Creator & Attribution Notice

If you use any **LeonidaID** assets, translations, loading screen artwork, intro stinger, vehicle brand logos, UI branding, DualSense skin, phone icons/wallpapers, or showcase gameplay footage using this mod in **livestreams, YouTube videos, TikTok/Reels, articles, or social media posts**, **please credit the source visibly** in your description, overlay, or caption:

> **Mod Source:** **LeonidaID** by **hax0rnesia** — https://github.com/heryandp/leonida-id-public

---

## Support the Project

Enjoying GTA VI in Indonesian or regional dialects? Support the project on **Saweria** to help cover API translation costs and keep future updates free for everyone:

<div align="center">

[![Support via Saweria](https://img.shields.io/badge/Donate%20via%20Saweria-saweria.co%2Fheryandp-fa8231?style=for-the-badge&logo=ko-fi&logoColor=white)](https://saweria.co/heryandp)

**[https://saweria.co/heryandp](https://saweria.co/heryandp)**

*Thank you for supporting local language mods for the community!*

</div>

---

## Disclaimer & License

- Unofficial fan-made localization and visual mod. No copyrighted game files are included or distributed here.
- Licensed under the [MIT License](LICENSE) — Copyright (c) 2026 **hax0rnesia**.
