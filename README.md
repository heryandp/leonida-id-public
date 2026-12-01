<div align="center">

<img src="assets/icon.png" alt="LeonidaID Icon" width="180" />

# LeonidaID

**Runtime Indonesian & Regional Language Subtitle, HUD, and UI Patch for Grand Theft Auto VI (PS5)**

[![Version](https://img.shields.io/badge/Version-v0.1.0-ff4b91?style=for-the-badge)](https://github.com/heryandp/leonida-id-public/releases)
[![Platform](https://img.shields.io/badge/Platform-PS5-0070d1?style=for-the-badge&logo=playstation)](https://github.com/heryandp/leonida-id-public)
[![Title ID](https://img.shields.io/badge/Title%20ID-PPSA38500-7c3aed?style=for-the-badge)](https://github.com/heryandp/leonida-id-public)
[![Author](https://img.shields.io/badge/Author-hax0rnesia-1f2937?style=for-the-badge)](https://github.com/heryandp/leonida-id-public)
[![License](https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge)](LICENSE)
[![Support on Saweria](https://img.shields.io/badge/Support%20on-Saweria-fa8231?style=for-the-badge&logo=buymeacoffee&logoColor=white)](https://saweria.co/heryandp)

</div>

---

## Overview

**LeonidaID** is a standalone PlayStation 5 runtime ELF payload (`ps5-payload-sdk`) that translates **GTA VI** menus, HUD prompts, controller hints, and in-game subtitles on the fly directly in memory — **without modifying any game files or fPKG on disk**.

Because Indonesian, Javanese, and Sundanese all use standard Latin script natively supported by GTA VI's built-in `gfxfontlib_efigs.gfx`, no custom font replacement or RPF re-packing is required.

---

## Key Attributes

| Attribute | Details |
| :--- | :--- |
| **Target Game** | Grand Theft Auto VI (`EP1004-PPSA38500_00`) |
| **Supported Version** | `01.002.001` |
| **Text Coverage** | **575,120 entries** across all 3 English archives: `american_final.rpf` (Core/UI/HUD: `323,543`), `american_story000.rpf` (Story/Missions/NPC: `249,858`), `american_minigame000.rpf` (`1,719`) |
| **Patch Method** | Runtime memory hook via POSIX shared memory (`/gta6id`) — zero disk modification |
| **In-Game Toggle** | Press **`L1 + R1 + D-Pad Down`** anytime to switch translation **ON / OFF** in real time |
| **PS5 Native Toast** | Displays native PS5 notification on startup and on every ON/OFF toggle |
| **Trainer Compatibility** | Chains cleanly with `libScePad` hooks (compatible with `LeonidaLoader` — no `GFx OnAcquire` conflict) |
| **Embedded Metadata** | Includes `.ps5meta.json` & `.ps5meta.icon` ELF sections + Payload Manager catalog |
| **Runtime Logging** | Logs status to `/data/GTA6-ID/patch.log` and missing strings to `/data/GTA6-ID/untranslated.tsv` |
| **Author** | `hax0rnesia` |

---

## Release Files

| Language | Dialect / Style | Payload File | Version | Status | Download |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Indonesian** | Casual Urban (`gue` / `lo`), full RAGE tag preservation | `LeonidaID.elf` | `v0.1.0` | Released | [LeonidaID.elf](https://github.com/heryandp/leonida-id-public/releases/download/v0.1.0/LeonidaID.elf) |
| **Javanese** | Ngapak Banyumasan (`inyong` / `ko`) | `LeonidaJV.elf` | `v0.1.0` | In Progress | [Releases](https://github.com/heryandp/leonida-id-public/releases) |
| **Sundanese** | Loma / Kasar (`aing` / `maneh`) | `LeonidaSU.elf` | `v0.1.0` | Planned | [Releases](https://github.com/heryandp/leonida-id-public/releases) |

---

## Installation & Usage

### Option 1 — PS5 Payload Manager (Recommended)
1. Open **PS5 Payload Manager** on your console.
2. Add the custom repository source URL below:
   ```text
   https://raw.githubusercontent.com/heryandp/leonida-id-public/main/payloads.json
   ```
3. Install and launch **LeonidaID** from the Payload Manager dashboard (custom icon & metadata are loaded automatically).
4. Start **GTA VI** — once loaded, a PS5 notification confirms `LeonidaID` is active.

### Option 2 — Manual ELF Loader (`elfldr`)
1. Download the desired `.elf` payload from [Releases](https://github.com/heryandp/leonida-id-public/releases).
2. Send the `.elf` to your PS5 via `ps5-payload-elfldr` (port `9021`) before or after launching GTA VI.
3. Wait for the PS5 toast notification: `LeonidaID aktif (L1+R1+Bawah: ON/OFF)`.

---

## In-Game Controls

| Combo | Action |
| :--- | :--- |
| **`L1 + R1 + D-Pad Down`** | Toggle translation **ON** (Local Language) / **OFF** (Original English) |

> **Note:** Active menu labels update when reopening or switching menu tabs; subtitles update immediately on the next line.

---

## Support the Project

If you enjoy playing GTA VI in Indonesian, Javanese, or Sundanese and want to support ongoing translation API costs, localization polishing, and upcoming regional language releases, consider supporting the project via **Saweria**:

<div align="center">

[![Support via Saweria](https://img.shields.io/badge/Donate%20via%20Saweria-saweria.co%2Fheryandp-fa8231?style=for-the-badge&logo=ko-fi&logoColor=white)](https://saweria.co/heryandp)

**[https://saweria.co/heryandp](https://saweria.co/heryandp)**

*Every contribution directly helps complete all 575,000+ game entries and maintain free PS5 releases for the community.*

</div>

---

## Disclaimer & License

- This is an unofficial fan localization project. No copyrighted game binaries, audio, or RPF assets are distributed in this repository.
- Licensed under the [MIT License](LICENSE) — Copyright (c) 2026 **hax0rnesia**.
