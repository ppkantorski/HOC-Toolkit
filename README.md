# ☆ HOC Toolkit (Ultrahand 2.5.3+)

[![platform](https://img.shields.io/badge/platform-Switch-898c8c)](https://gbatemp.net/forums/nintendo-switch.283/?prefix_id=44)
[![language](https://img.shields.io/badge/language-UltraScript-ba1632.svg)](https://github.com/topics/ultrahand-package)
[![GPLv2 License](https://img.shields.io/badge/license-GPLv2-189c11.svg)](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html)
[![Latest Version](https://img.shields.io/github/v/release/ppkantorski/HOC-Toolkit?label=latest&color=blue)](https://github.com/ppkantorski/HOC-Toolkit/releases/latest)
[![GitHub Downloads](https://img.shields.io/github/downloads/ppkantorski/HOC-Toolkit/total?color=6f42c1)](https://somsubhra.github.io/github-release-stats/?username=ppkantorski&repository=HOC-Toolkit&page=1&per_page=300)
[![GitHub issues](https://img.shields.io/github/issues/ppkantorski/HOC-Toolkit?color=222222)](https://github.com/ppkantorski/HOC-Toolkit/issues)
[![GitHub stars](https://img.shields.io/github/stars/ppkantorski/HOC-Toolkit)](https://github.com/ppkantorski/HOC-Toolkit/stargazers)

**HOC Toolkit** is an [Ultrahand](https://github.com/ppkantorski/Ultrahand-Overlay) package for configuring [Horizon OC](https://github.com/Horizon-OC/Horizon-OC) on the Nintendo Switch. It edits the settings stored in `hoc.kip` (RAM, CPU, GPU and SoC) from inside the overlay, so no PC is needed. It works with either clock module: sys-clk-hoc, or the official Horizon OC module (hoc-clk). See [Clock modules](#clock-modules). It also keeps the rest of the stack the KIP depends on (Atmosphere, hekate, Horizon OC, the clock sysmodule and Ultrahand) up to date from a single menu.

> **Warning:** This package exposes low-level hardware settings. Bad values can cause instability, crashes or boot failures. Change one thing at a time, test it, and make a backup slot before you experiment.

---

## Read this first: keep everything on the Software Update versions

HOC Toolkit only works properly when every component is on the version listed in its **Software Update** menu. That menu is the supported configuration, not just a convenience.

The reason is that `hoc.kip` is tied to a specific Atmosphere release. New firmware usually means this chain of updates:

1. A new Switch firmware comes out.
2. Atmosphere and hekate are updated to support it.
3. Horizon OC upstream releases a new KIP built for that Atmosphere version.
4. The versions in `RELEASE.ini` are updated to match, and Software Update offers them.

The versions in `RELEASE.ini` are chosen so they work together. Horizon OC and Atmosphere are pinned by hand in `RESTRICT_RELEASE.ini` so a new upstream release does not reach the updater before the matching pieces exist. Everything else follows its latest release.

In practice:

- Use **Update All** (and **System Update > Update All** for Atmosphere and hekate) instead of updating pieces on their own.
- Do not install a newer Atmosphere, hekate or `hoc.kip` than the updater lists, even if one is available upstream. If it is not in the updater yet, it has not been matched with the rest.
- If something behaves oddly, open Software Update first. A version highlighted there means something is out of date.
- If the KIP revision on your console does not match the revision this package was written for, the main menu is hidden on purpose and only Software Update is shown (see [KIP revision check](#kip-revision-check)).

---

## Compatibility

The exact versions change often, so they are not listed here. [`RELEASE.ini`](RELEASE.ini) in this repository is the source of truth. It is refreshed automatically every 30 minutes by a GitHub Actions workflow, and the Software Update menu reads it to decide what to offer.

The updater manages these components as one set:

| Component | Notes |
|---|---|
| HOC Toolkit | This package. |
| Horizon OC | Supplies `hoc.kip`, `exosphere.bin`, and the hoc-clk module with its Gaea overlay. Pinned in `RESTRICT_RELEASE.ini`. |
| sys-clk-hoc and sys-clk | Clock management sysmodule and overlay. Used when sys-clk-hoc is the selected module. |
| Status Monitor and SaltyNX | Installed together. |
| hekate | 4 GB and 8 GB builds are handled separately. |
| Atmosphere | Pinned in `RESTRICT_RELEASE.ini`. |
| Ultrahand Overlay | Always the latest release. |

Supported hardware: Erista and Mariko consoles. Controls that only apply to one platform are hidden on the other.

---

## Requirements

- A Nintendo Switch (Erista or Mariko) running [Atmosphere](https://github.com/Atmosphere-NX/Atmosphere)
- [Ultrahand Overlay](https://github.com/ppkantorski/Ultrahand-Overlay) (latest)
- [Horizon OC](https://github.com/Horizon-OC/Horizon-OC) with `hoc.kip` at `/atmosphere/kips/hoc.kip` (the Software Update menu can install it for you)
- Wi-Fi, for the Software Update menu
- hekate set up to load the KIP (see [hekate Settings](#hekate-settings))

---

## Installation

1. Download `hoc-toolkit.zip` from the [latest release](https://github.com/ppkantorski/HOC-Toolkit/releases/latest).
2. Extract it to the root of your SD card. The package is placed at:
   ```
   /switch/.packages/HOC Toolkit/
   ```
3. Boot into Atmosphere and open Ultrahand (`ZL+ZR+DDOWN` by default).
4. Open **Packages** and select **HOC Toolkit**.

### First run

If `hoc.kip` is missing, or its revision is not the one this package supports, HOC Toolkit opens directly to the **Software Update** menu instead of the main menu. Connect to Wi-Fi and run both update entries: **Update All** installs the matching Horizon OC, sys-clk-hoc, sys-clk, Status Monitor, SaltyNX and Ultrahand, and **System Update > Update All** installs Atmosphere and hekate.

Then reboot, reopen the package, and use [hekate Settings](#hekate-settings) to make sure your boot entry loads `hoc.kip`. Changes to `hoc.kip` take effect on the next boot.

---

## Features

### RAM
- **Max Clock**: Mariko 1600 to 3400 MHz, Erista 1600 to 2400 MHz
- **Step Mode**: 66 MHz, 100 MHz, JEDEC or 133 MHz
- **VDD2**: memory core voltage, 912.5 to 1350 mV, or leave it unchanged
- **VDDQ** *(Mariko)*: memory I/O voltage, 400 to 700 mV, or leave it unchanged
- **DVB Shift**: from -4 to +8
- **SOC Vmax** *(Mariko)*: Auto, or 1000 to 1200 mV
- **SOC Table** *(Mariko)*: a separate SoC voltage for each of 28 RAM frequencies from 1866 to 3333 MHz (Auto, or 637 to 1150 mV)
- **HP Mode**: toggle

### Timings
- **T1 to T8**: tRCD, tRP, tRAS, tRRD/tFAW, tRFC, tRTW, tWTR and tREFI. The tRRD/tFAW options differ between Erista and Mariko.
- **Presets**: ready-made timing sets per RAM chip. Samsung, Hynix and Micron presets plus a Default preset. Hynix and Micron presets are Mariko only, and Mariko presets come in Common and ST variants.
- **TBreak**: a break frequency (or Disabled) with its own "Low" set of T1 to T8 timings, plus fine tuning for tRTW (-2 to +2) and tWTR (-3 to +3).
- **Latency** *(Mariko)*: read and write latency for each of the 1333, 1600, 1866 and 2133 latency buckets.

The Timings page shows your current timing string at the top, for example `(4-4-5) 4-5-6-7-6`.

### CPU
**Mariko**
- **CPU Table**: Default, 1581 MHz TBreak, 1683 MHz TBreak or Extreme UV
- **Low UV Mode** and **High UV Mode**: separate undervolt levels for the low and high frequency ranges (Off, then 1 to 8 for low and 1 to 12 for high)
- **Max Clock**: 1963 to 2805 MHz
- **Boost Clock**: 1785 to 2805 MHz
- **Low Freq Vmin** (550 to 700 mV) and **High Freq Vmin** (720 to 900 mV)
- **Voltage Limit**: 1120 to 1235 mV

**Erista**
- **UV Mode**: levels 0 to 5
- **Boost Clock**: 1785 to 2397 MHz
- **Vmin**: 700 to 900 mV
- **Voltage Limit**: 1120 to 1200 mV
- **CPU Unlock**: toggle

The CPU header shows your chip's speedo value.

### GPU
- **GPU Table**: Standard, SLT, HiOPT, HiOPT-15mV or High UV
- **Vmin**: Mariko 480 to 795 mV, Erista 675 to 875 mV
- **Vmax** *(Mariko)*: 800 to 950 mV
- **Voltage Offset**: -50 to +50 mV
- **High UV Table**: a voltage for every GPU clock step. Mariko has 24 steps (76 to 1536 MHz) and Erista has 27 (76 to 1075 MHz). Each step can be Disabled, Auto or a fixed voltage.

The GPU header shows your chip's speedo value.

### Tools
- **Reboot To**: reboot into a hekate boot entry, an entry from `/bootloader/ini/`, the hekate menu, or UMS mode. Use it after changing settings.
- **Profile Info**: a read-only summary of what is currently in `hoc.kip`: RAM vendor and model, timings, clocks, voltages, CPU and GPU settings, advanced latency, TBreak, SoC and High UV tables, and speedo/IDDQ for CPU, GPU and SoC.
- **Backup System**: seven save slots. Each slot stores the full KIP configuration, can be labeled (Current, Old, Testing, Docked, Handheld, Retro, Extreme, Low Power, Stable, Unstable, Experimental, Legacy) and has Backup, Restore, Details and Delete options. Slots are stored in `/atmosphere/kips/.bakHOC/`.
- **Software Update**: see [Updating](#updating).
- **AMS Settings**: see below.
- **hekate Settings**: see below.
- **HOC Settings**: see below.

### AMS Settings
- **GPU Scheduling**: toggle. On Mariko, GPU Scheduling off together with 1305 MHz exceeds the PMIC limit.
- **Always Save Cheats**: toggle. Turning it off also deletes the saved cheat toggle files.
- **Controller Sync**: toggles the external Bluetooth database.
- **Hold R for HB Menu**: toggle.
- **Fan Curve**: an optimized fan curve for sustained higher clocks. Set a **Tskin Target** from 52 to 60 °C (54 °C is recommended). It writes a custom `tc` table to `system_settings.ini`, and **Restore** removes it.

### hekate Settings
Horizon OC only takes effect if hekate loads the KIP. This page edits your hekate INI files for you.
- **Bootloader INI**: choose `hekate_ipl.ini` or one of the files in `/bootloader/ini/`.
- **Patch Type**: `hoc.kip` (written as `kip1=atmosphere/kips/hoc.kip`) or `exosphere.bin` (written as `secmon=atmosphere/hoc/exosphere.bin`). The `exosphere.bin` patch is optional.
- **Patch All** and **Remove All**: apply or remove the selected patch on every Atmosphere boot entry in the chosen INI.
- **Patch Entry** and **Remove Entry**: do the same for a single boot entry.

A reboot is needed after changing these.

### HOC Settings
- **hoc-clk Persistence**: used with the official hoc-clk module and on by default. When on, every change you make in the toolkit is also written to `/config/horizon-oc/config.ini`, so hoc-clk adopts your values instead of overwriting them on the next boot. Turning it on also copies every current KIP value into that file in one pass.
- **sys-clk-hoc / hoc-clk**: switches the active clock module. See [Clock modules](#clock-modules).
- **Open Sysmodules**: opens ovlSysmodules, if it is installed.
- A viewer for `/config/horizon-oc/config.ini`.

---

## Clock modules

Horizon OC needs a clock management sysmodule running alongside the KIP. HOC Toolkit supports both options and lets you switch between them in **HOC Settings**:

| Module | Overlay | Source |
|---|---|---|
| **sys-clk-hoc** | sys-clk | The sys-clk-hoc and sys-clk releases listed in the updater |
| **hoc-clk** | Gaea (the Horizon OC overlay) | Included with the official Horizon OC install |

Both use the same sysmodule slot, so only one can be active at a time. To switch:

1. Open **Sysmodules** (HOC Settings has a shortcut) and turn the running module off.
2. Go back to HOC Settings and flip the **sys-clk-hoc / hoc-clk** toggle.
3. Reboot, or start the module again in **Sysmodules**.

hoc-clk and its overlay, Gaea, come with the Horizon OC install, so there is nothing extra to download. The toggle swaps the sys-clk overlay for Gaea (or back), installs the matching sysmodule, and moves your overlay hotkey over to the new overlay. Software Update fetches the files for both modules, but only installs the one you have selected, and it keeps that choice when it updates.

The **hoc-clk Persistence** option only applies to hoc-clk. Leave it on if you use hoc-clk, so the toolkit and the module stay in agreement.

---

## Updating

The **Software Update** menu downloads `RELEASE.ini` from this repository and compares it with what is installed. The version on offer shows next to each entry and is highlighted when it differs from what you have. A notification is also queued when something is out of date.

| Entry | What it does |
|---|---|
| **Update All** | Updates HOC Toolkit, Horizon OC, sys-clk-hoc, sys-clk, Status Monitor, SaltyNX and Ultrahand in one pass. The clock module you have selected is the one that gets installed. |
| **System Update > Update All** | Updates Atmosphere and hekate. The 4 GB and 8 GB hekate builds are chosen automatically for your console. |
| Individual entries | HOC Toolkit, Horizon OC, sys-clk-hoc, sys-clk, Status Monitor, Atmosphere and hekate can also be updated one at a time. Updating HOC Toolkit on its own also updates Ultrahand. |

Notes:

- Updating the toolkit keeps your backup labels, your settings and your flags. The backup slots themselves live in `/atmosphere/kips/.bakHOC/` and are not touched.
- Updating Horizon OC first saves your current KIP settings. After the new `hoc.kip` is installed, the settings are restored if the KIP revision still matches this package. If it does not, the restore is skipped and you will see "Backup skipped."
- Updating Atmosphere or hekate queues a reboot notice.
- Updating Ultrahand may require a reboot of nx-ovlloader, and the updater handles that for you.
- If you update Atmosphere, also update hekate (System Update) and Horizon OC (Update All) so the whole set stays matched, then reboot.

---

## KIP revision check

`hoc.kip` carries a revision number for its settings layout. Each release of this package is written for one specific KIP revision, which is hard coded in `boot_package.ini` and `software_update.ini`. The info page inside Software Update shows the revision this package expects and the revision found in your `hoc.kip`.

Every time Ultrahand opens, `boot_package.ini` reads the revision from the KIP:

- **Match:** the main menu loads. If the KIP changed since the last time the package ran, the footer values are refreshed from it.
- **Mismatch or missing KIP:** a "KIP Rev mismatch!" notification appears and the package swaps its main menu out for the Software Update menu. The original menu is kept as `main_menu.ini` and is put back as soon as a matching KIP is found.

This protects you from writing values to the wrong offsets after a Horizon OC change. The fix is almost always to update through Software Update so the toolkit and the KIP come from the same validated set.

---

## How it works

Settings are read from and written to the `CUST` section of `hoc.kip` using Ultrahand's `hex-by-custom-offset` command. Each setting maps to a fixed offset in that section. The option lists live in JSON files, and `boot_package.ini` reads the current bytes back through lookup files to fill in the footer text on every menu entry.

- A CRC32 of the KIP is stored after each change. On open, the toolkit compares it with the current KIP and only does a full refresh when the KIP changed outside the package or a refresh was requested.
- `erista` and `mariko` guards in the INI files hide controls that do not apply to your console.
- Changes mark a reboot as required, because the KIP is read at boot.
- With hoc-clk Persistence on, each change is mirrored into the Horizon OC config as well.

---

## File structure

```
sdmc:/
├── config/
│   └── ultrahand/
│       └── assets/
│           └── notifications/
│               └── hoc.rgba                 notification icon
└── switch/
    └── .packages/
        └── HOC Toolkit/
            ├── package.ini                  main menu (RAM, CPU, GPU, Tools)
            ├── boot_package.ini             runs when Ultrahand opens, checks KIP rev, syncs footers
            ├── exit_package.ini             runs when the package exits
            ├── timings.ini                  timings and latency pages
            ├── timings_tbreak.ini           TBreak timings
            ├── soc_table.ini                per-frequency SoC voltages (Mariko)
            ├── gpu_table_high_uv.ini        per-frequency GPU voltages
            ├── software_update.ini          update menus and release info
            ├── global_cmds.ini              shared commands: backup, restore, install, hoc-clk sync
            ├── RELEASE.ini                  validated versions, downloaded by the updater
            ├── include/
            │   ├── backup/                  backup slots UI and labels
            │   ├── info/                    profile info pages
            │   ├── ram/                     timing presets (Default, Samsung, Hynix, Micron)
            │   └── settings/                AMS, fan curve, hekate and HOC settings
            ├── erista/                      Erista option lists
            ├── mariko/                      Mariko option lists
            ├── json/                        shared option and lookup lists
            ├── lang/                        translations
            ├── notifications/               reboot and update notifications
            └── flags/                       runtime flags
```

The updater also creates a `data/` folder inside the package to hold the downloaded Horizon OC and sys-clk-hoc files, and Ultrahand generates `config.ini` files as you use the menus.

### Repository files

| File | Purpose |
|---|---|
| `RELEASE.ini` | Versions and filenames the updater downloads. Generated by the workflow. |
| `RESTRICT_RELEASE.ini` | Manual pins. Horizon OC and Atmosphere versions are set here so a new upstream release is never offered before the rest of the stack matches. |
| `.github/workflows/update-release-ini.yml` | Runs every 30 minutes and rewrites `RELEASE.ini` from the latest upstream releases, applying the pins. |

---

## Languages

English, German, Spanish, French, Italian, Dutch, Polish, Portuguese, Russian, Ukrainian, Japanese, Korean, Simplified Chinese and Traditional Chinese. The language follows your Ultrahand setting.

---

## Troubleshooting

**The main menu is missing and I only see Software Update.**
Your KIP revision does not match this package, or `hoc.kip` is not at `/atmosphere/kips/hoc.kip`. Run **Update All** and **System Update > Update All**, then reboot.

**My changes did not apply.**
A reboot is required. Also check hekate Settings and make sure your boot entry actually loads `hoc.kip`.

**The footers do not match what I set.**
Close and reopen Ultrahand so `boot_package.ini` can refresh them. If you edited the KIP with another tool, the CRC check will trigger a full refresh.

**hoc-clk does not keep my values.**
Turn on **hoc-clk Persistence** in HOC Settings.

**Updates fail.**
Check Wi-Fi. The updater downloads `RELEASE.ini` and every package from GitHub.

---

## Credits

HOC Toolkit continues the original [OC Toolkit](https://github.com/ppkantorski/Ultrahand-Overlay/tree/main/examples/OC%20Toolkit). That project was developed further in [OC Switchcraft EOS](https://github.com/halop/OC-Switchcraft-EOS) by [halop](https://github.com/halop), and later received preliminary updates for HOC from [NaGaa95](https://github.com/NaGaa95).

| Contributor | Role |
|---|---|
| [ppkantorski](https://github.com/ppkantorski) | OC Toolkit and HOC Toolkit development, OC Switchcraft EOS development |
| [halop (B3711)](https://github.com/halop) | OC Toolkit and OC Switchcraft EOS development |
| [NaGaa95](https://github.com/NaGaa95) | EOS Pro development |

Horizon OC is developed by its own team. See the [Horizon OC repository](https://github.com/Horizon-OC/Horizon-OC) for its credits.

---

## Contributing

Issues and pull requests are welcome. Please open an [issue](https://github.com/ppkantorski/HOC-Toolkit/issues/new) or submit a [pull request](https://github.com/ppkantorski/HOC-Toolkit/compare).

---

## License

Licensed under [GPLv2](LICENSE).

Copyright © 2023-2026 ppkantorski
