![DB:Vice: Dual-Screen Digimon World Companion](docs/vbanner.jpg)

<p align="center">
  <a href="#whats-new-in-dbvice">What's New</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#features">Features</a> ·
  <a href="#compatible-games">Compatible Games</a> ·
  <a href="#development-and-credits">Credits</a> ·
  <a href="https://github.com/Wardoar/DigiBuddyVice/issues">Report an Issue</a>
</p>

**DB:Vice** is an open-source fork of [bortisoftware's DigiBuddy](https://github.com/bortisoftware/DigiBuddy)—a **PlayStation Digimon World** emulator and live companion built for **dual-screen Android handhelds**, redesigned with a PlayStation 1 wireframe aesthetic and tailored for **Digimon World: Vice 2.2** alongside vanilla editions.

Play on the top screen while viewing your partner, bag, cyber-radar map, prosperity, evolutions, and a 3D Digivolution Compendium on a live bottom-screen touch terminal that tracks your session in real time.

## What's New in DB:Vice

Compared to original DigiBuddy, **DB:Vice** introduces:

| Area | Original DigiBuddy | DB:Vice |
| :--- | :--- | :--- |
| **Visual Theme** | Classic light/dark solid pixel panels | **PS1 Wireframe Terminal** — deep OLED navy (`#040B14`), wireframe grid backdrop, 45° chamfered translucent panels, luminous cyan/magenta/amber accents, and segmented HP/MP bars |
| **Layout & Dock** | 2×3 bottom button grid | **Single-row 6-tab dock** (`Partner`, `Bag`, `Map`, `Prosperity`, `Evolution`, `Cheats`), 3×2 Care grid, 2-column Bag matrix, boxed Prosperity cards, and grouped Cheats with a dedicated Undo bar |
| **Live Map** | Bright sage/white map canvas | **OLED Cyber-Radar** — dark tactical grid, glowing cyan walkable perimeters, neon-green exit gates, WC/item markers, and a cyan player crosshair |
| **3D Model Viewer** | Orthographic unlit viewer | **Fixed 3D Hologram Turntable** — corrected Psy-Q `XYZ` bone rotations (fixing splayed/backward feet), per-face Lambert directional lighting, perspective projection, pose stepping, and a Z-buffered wireframe floor ring |
| **Compendium** | Next evolutions list only | **Digivolution Compendium Sub-Tab** — logs encountered species per save (plus an `ALL` disc-roster toggle), filterable by stage (`FRSH`–`ULT`), deduplicated against enemy clones, with tap-to-view 3D holograms |
| **Clamshell QoL** | Manual save/load in Settings | **Lid-Close Auto-Pause** on screen-off, atomic **Auto-Save** on background/close, and **Top-Bar `QS` / `QL`** Quick Save & Quick Load buttons |
| **Vice 2.2 Support** | Vanilla US/JP focus | **Digimon World: Vice 2.2** (US `SLUS-01032` base) support, live Vice spawn-window tracking, and custom WereGarurumon adaptive icon |

## Screenshots

| Top Screen · Game | Bottom Screen · Companion |
| --- | --- |
| ![Digimon World on the top screen](docs/screenshots/game.png) | ![DB:Vice wireframe companion panel](docs/screenshots/VCompanion.png) |

<details>
<summary>Startup and Session Selection</summary>

![DB:Vice startup screen](docs/screenshots/Mainmenu.png)

</details>

<details>
<summary>Turntable</summary>

| 3D Hologram Turntable · View 1 | 3D Hologram Turntable · View 2 |
| --- | --- |
| ![DB:Vice 3D holographic turntable view 1](docs/screenshots/Turntable1.png) | ![DB:Vice 3D holographic turntable view 2](docs/screenshots/Turntable2.png) |

</details>

## Devices

| Device | Status |
| --- | --- |
| **AYN Thor Pro** | Tested (dual OLED clamshell — including lid-close auto-pause, auto-save, `QS`/`QL`, and 3D Compendium) |
| **Anbernic RG DS** | Supported via upstream DigiBuddy |

Requires **Android 8.0 or later and ARM64**. Other dual-screen Android devices have not been formally tested.

## Installation

Download the latest APK from [Releases](https://github.com/Wardoar/DigiBuddyVice/releases/latest).

1. Install the APK on your handheld. If prompted by Android, allow installation from your browser or file manager.
2. Open **DB:Vice**, pick **English** or **Español** (preselected from your system language), and follow the setup wizard to import your PlayStation BIOS and game disc image.
3. Start a new game, continue your latest auto-saved session, or boot into the original in-game memory card menu.

*Updating from original DigiBuddy:* DB:Vice retains the `es.digimap.thor` package ID so existing imported BIOS files, disc images, and saves carry over in place.

**No BIOS files or game ROMs/ISOs are included. You must supply your own legal files.**

## Languages

The interface, items, recruitment hints, and prompts are available in **English and Spanish**. Switch anytime in **Settings → App Language** without restarting your game. The game's own dialogue language depends on your disc image; this selector translates the DB:Vice companion UI.

## Features

### Companion · Bottom Screen

- **Partner:** Real-time stats, segmented HP/MP bars, lifespan/energy, and a 3×2 color-coded Care grid. Tap your partner's portrait to inspect them in the **3D Hologram Turntable** (drag to orbit, step through animation poses, and reset view).
- **Bag:** 2-column inventory matrix with icons; tap an item to inspect quantity, effect, and availability before confirming use.
- **Map (Cyber-Radar):** Dark OLED tactical radar displaying walkable perimeter wireframes, exit gates, toilets, collectible items, and enemies with front-facing portraits. Tap any enemy to view stats and estimated difficulty (with a selector when multiple sprites overlap). Recruitable Digimon on the current map carry a `!` badge that opens their recruitment hint on tap.
- **Prosperity:** Town prosperity progress and boxed hint cards for nearby unrecruited Digimon. Tap a portrait for location, hints, and known requirements.
- **Evolution & 3D Compendium:** Split into two sub-tabs:
  - **Next Evos:** Compact evolution routes with `[X/4]` quota badges; tap any target to check met and remaining requirements, trigger a valid direct evolution with confirmation, or undo the latest evolution without rolling back progress.
  - **Compendium:** Automatically logs encountered Digimon per save (partners, wild enemies, recruits, and evolution targets), deduplicated against enemy/boss clones. Filter by stage (`FRSH`, `TRN`, `ROOK`, `CHMP`, `ULT`), toggle between `SEEN` and `ALL` disc species, and tap any entry to inspect its 3D model.
- **Cheats:** Grouped catalog of eight optional helpers with confirmation prompts and a dedicated Undo bar that restores the pre-cheat backup (discarding progress made after the cheat was applied).

### Game · Top Screen & Clamshell Controls

- **Top-Bar Controls (Always Accessible):** Quick Save (**`QS`**), Quick Load (**`QL`**, with confirmation), Fast Forward (**`>>`**), Play/Pause (**`>`** / **`||`**), and **Settings** stay pinned across every tab, including the Map.
- **Clamshell Auto-Pause & Auto-Save:** Closing the lid or turning off the screen (`ACTION_SCREEN_OFF`) automatically pauses emulation and writes an atomic background save state. Switching apps or closing DB:Vice also triggers an atomic auto-save so you never lose progress.
- **Physical Controls & Remapping:** Go to **Settings → Controls → Remap Buttons** to bind any PlayStation input to a physical button or direction. Mappings save per controller, can be reset anytime, and pause gameplay while configuring.
- **Graphics & Cores:** Original **4:3** or stretched aspect ratio, internal resolution scaling up to **8×**, texture filtering, and PGXP via **SwanStation OpenGL ES**, with Software rendering and **PCSX ReARMed** fallbacks. Graphical enhancements primarily apply to 3D geometry while keeping 2D backgrounds and FMVs crisp.
- **Appearance:** Toggle between the **PS1 Wireframe Dark Theme** (designed for OLED) and Classic Light Mode in **Settings → Appearance**; the setting persists without affecting gameplay rendering.
- **Fast Forward:** Tap **`>>`** in the top bar (choose ×2, ×3, or ×4 in **Settings → Graphics & Sound**) or hold a mapped physical button. Audio mutes while fast-forwarding, and automated item/evolution sequences automatically run at normal speed.

## Updates

See the full release history in [CHANGELOG.md](CHANGELOG.md).

DB:Vice checks `Wardoar/DigiBuddyVice` GitHub Releases for newer APKs, downloads and verifies updates in-app, and launches Android's installer (save your progress first; the first update requires allowing installs from DB:Vice). Automatic checks can be disabled in **Settings → Updates**, and the app runs fully offline.

Settings are grouped into collapsible sections: **App Language**, **Saves**, **Graphics & Sound**, **Controls**, **Displays**, **Files**, and **Updates**.

## Saves and States

- **Continue Latest Session:** Resumes the most recent emulator save state (including your latest automatic save).
- **Load In-Game Save:** Boots the game normally so you can load directly from your memory card inside the game's title menu.
- **New Game:** Starts fresh without erasing your memory card or existing save states.

Manage manual states, import/export `.state` files, and export your `.mcr` memory card under **Settings → Saves**. States display timestamps and require confirmation before loading. Imported states must match the same disc image and emulation core. Remember to also save normally inside the game if you want to load from the PlayStation title screen.

## Compatible Games

The companion terminal supports:
- **Digimon World: Vice 2.2** (patched onto the USA `SLUS-01032` base) — supported out of the box with live Vice spawn-window tracking and dynamic disc asset loading for Vice additions like WereGarurumon.
- **Digimon World USA (`SLUS-01032`)**
- **Digimon World Japan (`SLPS-01797`)** with the upstream reference Spanish translation patch.

Memory signatures verify compatibility before reading RAM or applying panel actions. Other editions and ROM hacks can still boot in the emulator, though live companion features require a matching memory profile.

In USA-based editions (including Vice 2.2), panel item usage confirms with **✕**; in the Japanese edition, with **○**. Memory cards and save states are isolated per disc image, so switching editions does not overwrite another disc's saves.

<details>
<summary>Upstream Reference Disc SHA-256 (Spanish-Patched JP Edition)</summary>

```text
b5ff9ed251bced70c20eb911eab8ac3e5b77d7a140983d3b5dc31decac4837af
```

</details>

## Development and Credits

Build instructions are documented in [DESIGN.md](DESIGN.md).

Full credit to the original authors and community projects that made DB:Vice possible:
- **[bortisoftware](https://github.com/bortisoftware/DigiBuddy)** — Creator of the original **DigiBuddy** app, emulator integration, and memory profile framework.
- **Vice04** — Creator of the **Digimon World: Vice** ROM hack.
- **Operation Decoded / SydMontague** — `DW1ModelConverter` (MIT) format reference for `.MMD` / `.TIM` 3D model decoding.
- **SwanStation & PCSX ReARMed** — Emulation cores ([Licenses](THIRD_PARTY_NOTICES.md) · [Provenance](CORE_PROVENANCE.md)).

Original and fork code licensed under [GPL-3.0-or-later](LICENSE). Unofficial fan project with no affiliation with Bandai Namco, AYN, or Anbernic.

## Note on AI Tools

This project uses AI-assisted development tools to help with code generation, refactoring, and documentation. All changes are reviewed, verified against automated checks, and tested on real hardware before release.al hardware before release.
