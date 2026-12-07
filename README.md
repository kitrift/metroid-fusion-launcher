# Metroid Fusion — Dedicated PSP Launcher

A single-game launcher for **Metroid Fusion** (GBA) on the Sony PSP. It wraps a
tuned TempGBA core with automatic ROM detection, a Metroid-styled splash screen,
SRAM battery saves and native PSP system saves. No emulator menu is needed:
put the ROM in `rom/`, launch the EBOOT, and the game boots.

> This repository contains **no game ROM and no BIOS**. You must supply your own
> legally obtained dumps.

## Features

- **Automatic ROM detection.** Scans the launcher folder and `rom/`, accepts
  USA `AMTE` and Europe `AMTP`, then falls back to a `METROID FUSION` title and
  an 8 MB / 16 MB size check for translations and ROM hacks.
- **32 KB SRAM saves.** Metroid Fusion uses 256K SRAM. `AMTE`/`AMTP` are forced
  to SRAM; other builds are detected from the ROM's save-type string.
- **Native PSP system saves.** Five slots named `METROIDFUS0000` …
  `METROIDFUS0004` with the title **Metroid Fusion**, a timestamp and a live
  screenshot thumbnail.
- **Battery saves and save states.** Standard `.sav` files live in `SAVES/`;
  quick states live in `STATES/`.
- **Dedicated input layout.** `○` = A, `✕` = B, `L`/`R`/`START`/`SELECT`/D-Pad
  unchanged. `△` and `□` are forced off in every build, even if an old
  `tempgba.cfg` contains a different mapping — this prevents the stuck-input
  problem caused by stale configs.
- **Full-screen 480×272 output.** Nearest-neighbour scaling, with an optional
  uniform 1.7× mode via `SELECT + RIGHT`.
- **Fast forward.** `SELECT + R` toggles an uncapped run mode.
- **HOME and sleep support.** Exit to the XMB without losing saves; the
  emulator pauses and resumes with the PSP power state.

## Requirements

- A PSP with custom firmware.
- Your own legally obtained **Metroid Fusion** ROM:
  - USA `AMTE` or Europe `AMTP` (8 MB);
  - a translation or hack with the `METROID FUSION` title or an 8 MB / 16 MB
    image.
- Your own legally obtained **16 KB GBA BIOS** (`gba_bios.bin`, exactly
  16 384 bytes).

## Installation

Copy the contents of the release folder to:

```text
ms0:/PSP/GAME/MetroidFusion/
├── EBOOT.PBP
├── gba_bios.bin
├── dir.ini
├── ICON0.PNG
├── PIC1.PNG
└── rom/
    └── <your game>.gba
```

The launcher also accepts a ROM next to `EBOOT.PBP`. Any `*.gba` filename works.
`SAVES/`, `STATES/`, `SNAPS/` and `CONFIG/` are created on first launch, and
`dir.ini` is recreated if it is missing.

## Controls

| PSP | GBA / action |
|---|---|
| D-Pad | GBA D-Pad |
| `○` | GBA `A` |
| `✕` | GBA `B` |
| `L` / `R` | GBA `L` / `R` |
| `START` | GBA `START` |
| `SELECT` | GBA `SELECT` |
| `□` | Unbound in this build |
| `△` | Unbound in this build |
| `SELECT` + `L` | Native PSP **save** dialog |
| `SELECT` + `D-Pad Down` | Native PSP **load** dialog |
| `SELECT` + `R` | Toggle fast forward |
| `SELECT` + `D-Pad Right` | Toggle full-screen / uniform scaling |
| `HOME` | Exit to the XMB |
| `POWER` switch | Suspend / resume |
| `✕` or `START` on the splash | Skip the intro |

The analog nub is disabled by default; use the D-Pad. Triangle and Square are
intentionally unbound. The launcher overrides any saved mapping for those two
buttons after loading `tempgba.cfg`, so an old config file cannot restore them.

## Saves

### Battery save

The game's 32 KB SRAM is written to `SAVES/<rom-name>.sav` — a standard raw
save that other GBA emulators can read. The launcher flushes it when you exit
with `HOME`.

### Native PSP system saves

Five slots are available under:

```text
ms0:/PSP/SAVEDATA/METROIDFUS0000/
…
ms0:/PSP/SAVEDATA/METROIDFUS0004/
```

Each slot stores a compressed state in `DATA.BIN` and a `PIC1.PNG` screenshot,
and appears in the PSP savedata utility under **Metroid Fusion**. The folder
name is built as `gameName + saveName`: `METROIDFUS` plus the four-digit slot
number `0000`–`0004`.

### Quick state

`STATES/_metroid_native.svs` is used internally by the native save dialog.

## ROM validation

The launcher scores candidates in this order:

1. exact cartridge code **`AMTE`** (USA) or **`AMTP`** (Europe);
2. title containing **`METROID`** and **`FUSION`**;
3. file size **8 MB** or **16 MB**.

A file with no match is rejected. The built-in diagnostic module (root `make`)
prints the detected code, title, checksum status and size.

## Building from source

Set `PSPDEV` and make sure `psp-config`, `psp-gcc`, `psp-prxgen` and `pack-pbp`
are in `PATH`.

```sh
# Playable launcher (TempGBA core)
make -C vendor/TempGBA -j4
cp vendor/TempGBA/EBOOT.PBP EBOOT.PBP

# Optional: ROM-check diagnostic (separate EBOOT)
make -j4
```

The playable binary is `vendor/TempGBA/EBOOT.PBP`. The root `make` builds the
small diagnostic module and overwrites `EBOOT.PBP`, so copy the vendor EBOOT
again after building the diagnostic.

## Icons

Replace the placeholders with your own art:

- `ICON0.PNG` — **144 × 80**, PNG;
- `PIC1.PNG` — **480 × 272**, PNG.

The same files are used by the vendor build (`vendor/TempGBA/res/`). The native
save icon is embedded in `vendor/TempGBA/src/savedata_icon.h`; if you change
`ICON0.PNG`, regenerate that header or the save dialog will keep the old icon.

## Repository layout

```text
metroid-fusion-launcher/
├── EBOOT.PBP              playable launcher
├── dir.ini                runtime folders
├── ICON0.PNG / PIC1.PNG   XMB art
├── PUT_GBA_BIOS_HERE.txt  BIOS placement notes
├── src/main.c             ROM-check diagnostic
├── vendor/TempGBA/        emulator core and playable build
├── vendor/gPSP-mod/       reference gpSP sources
└── rom/                   put your ROM here
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| “No Metroid Fusion ROM found” | Put a `.gba` file in `rom/` or next to `EBOOT.PBP`. |
| “Could not load BIOS image file.” | Add `gba_bios.bin` (16 384 bytes) next to `EBOOT.PBP`. |
| Black screen after the splash | Check the BIOS size and that the ROM is a valid 8 MB dump. |
| Save dialog shows an old slot | Delete `ms0:/PSP/SAVEDATA/METROIDFUS0000`…`0004` and retry. |
| Game saves do not persist | Make sure `SAVES/` is writable and exit with `HOME`. |
| Input behaves strangely | Remove `tempgba.cfg` / `CONFIG/`; Triangle and Square are locked off anyway. |

## Credits and legal

- **TempGBA / gpSP** — emulator core, Copyright (C) 2013 GBAtemp users
  Nebuleon, Normmatt and BassAceGold; based on gpSP by Exophase and gpSP Kai by
  takka. Licensed under the GNU GPL v2 or later; see
  `vendor/TempGBA/copyright`.
- **Metroid Fusion** — © Nintendo. All game assets, characters and trademarks
  belong to Nintendo.
- This launcher is an unofficial wrapper and is not affiliated with Nintendo.
  It ships without a ROM or BIOS; use only dumps you are legally entitled to.
