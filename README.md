# Flasher_repo

Firmware, startup files and configs for the **Fireplace Flasher** USB tool
(the program itself lives in the separate repo `swdeco/fireplace-flasher`).

The tool downloads `manifest.json` and the files it lists from this repo
(`https://raw.githubusercontent.com/swdeco/Flasher_repo/main/`), so this repo must stay
**public**. It contains only compiled `.bin` files and config templates - no source code,
no MQTT/WiFi credentials - and, once a program build is published, the Flasher program
itself (`tool/`, see "The program itself" below).

The phone app's OTA updates use the separate `swdeco/firmwares` repo - nothing here affects it.

## What is in the tool

| Model (exact `fireplaceModel`) | Display | Mainboard | config.json templates |
|---|---|---|---|
| Logicwood | 80 MHz bootloader | S3 | `Logicwood 510` (default = base), `Logicwood 540`, `Logicwood 720`, `Logicwood 920`, `Logicwood 1120`, `Logicwood 1520` |
| Denver F2 | 80 MHz bootloader | S3 | `Denver F2 520`, `720`, `920`, `1020`, `1120`, `1320`, `1520`, `1920`, `Base (firmware default)` (default) |
| Rais Visio | 40 MHz bootloader | S3 | `Visio` (default), `Base (firmware default)` |
| Rais CVNQ | 40 MHz bootloader | S3 | `CVNQ` (default), `Swiss (CH) - reduced output`, `Base (firmware default)` |

**Base (firmware default)** = the display repo's `data/config.json` (`LogicWood_display`,
`Display_F2`, `Visio_Display`, `Rais-display`), byte-identical to the default the firmware
builds in (`DEFAULT_CONFIG_JSON`) - what a board falls back to if its config is lost. The
display copy is used because the display holds the master config (with `fireplaceModel`)
and pushes it to the mainboard on every save. When a repo's `data/config.json` changes,
publish it again under the same name (golden rule 1: delete the old file first).

**Logicwood per length** (the number = fireplace length in mm): built from the service team's
files (updated 2026-11-03 from "de nye jason til alle pejse") with heating window 60-120 °C,
call service (`evapMaxTemp`) 125 °C, the standard LED setup (heartbeat 4 charcoal, fade speed
50 ms), placeholder serial `1234`, zeroed counters and the name `Logic Wood <length>`; 510 and
540 use the landscape layout, the others portrait; 1520 has the AC igniter. `Logicwood 510` is the
Logicwood base, so Logicwood has no separate `Base (firmware default)` entry any more (its
file stays for cached copies). The display AND burner firmware's built-in default (used if a
board's config is lost) = the 510 with portrait layout and smart home off - from the NEXT
published Logicwood firmware (the published 4.3.2 / 0.6.2 bins still have the old default).

**Denver F2 per length** (2026-11-03): the service team's `F6 <length>.json` files (5 levels +
ECO, `levelConfiguration` `ECO` - also the 520, which was an F2 file; its internal name stays
`DBF2 520`) with heating window 65-125 °C, call service (`evapMaxTemp`) 125 °C, placeholder
serial `1234`, zeroed counters; keys missing from the files are filled from the Denver F2 base.
1920 uses the landscape layout like the others. No `F1_T`..`F6_T` in the files, so the burner's
built-in level targets (70/75/80/85/88 °C) apply.

**Fuel sensor, Logicwood and Denver F2 (2026-12-03):** every config of these two models chooses
the NEW fuel sensor: `"fuelSensorModel": "DF101"`, `lowerVoltage` 0.60, `higherVoltage` 3.85
(before: old sensor, 0.40 / 4.9). The setting needs the firmware in this list on BOTH boards
(Logicwood display 4.3.6 / mainboard 0.6.6, Denver F2 display 4.1.6 / mainboard 0.4.5, or newer);
older firmware does not know it and would use the two voltages for the old sensor. A fireplace
with the OLD fuel sensor that gets one of these configs shows a wrong fuel level, and "Fuel
Sensor Fault" while the sensor signal is below 0.25 V or above 4.50 V. The Flasher (build
2026-12-03 or newer) therefore has a **Fuel sensor** list for these two models: it writes no
config before "New fuel sensor (DF101)" or "Old fuel sensor" is chosen, and for the old sensor
it writes `"fuelSensorModel": "legacy"` with 0.40 / 4.9 V into the chosen config. With an older
Flasher: choose "Old fuel sensor" on the settings page after flashing (it fills 0.4 / 4.9 V).
The configs in this list stay on the new sensor. From Logicwood 4.3.8 / 0.6.8 and
Denver F2 4.1.8 / 0.4.7 the firmware's built-in default chooses the new sensor too, so Denver
F2's `Base (firmware default)` was replaced under the same name.

**Rais Visio:** `Visio` = the service team's `Visio.json` (2026-10-22) with one change
(2026-10-23): heater-2 / arm heating max `evapHeating2MaxTemp` 95 -> 110 °C, matching the arm's
fixed 110 °C Call Service limit in burner 0.4.9. Otherwise the same settings as the old
`visio 4-9-2026`, minus keys the Visio firmware never reads. 2026-11-03: counters zeroed.

**Rais CVNQ:** `CVNQ` = the service team's `CVNQ.json` (2026-10-21), `"fireplaceModel": "Rais
CVNQ"` added so the app/OTA knows the model; 2026-11-03: placeholder serial `1234` and zeroed
counters. `Swiss (CH) - reduced output` = their `CVNQ SWISS.json` byte for byte.

The tool shows the config list EMPTY after choosing a model - the technician must pick the
config (length) before anything is written. The `default` flag only marks the base config.

The model order in the tool = the order in manifest.json (`release.py order ...`).
When the tool writes a config it always keeps the board's Bluetooth code (`serialNumber`),
so the code in a template only matters for brand-new boards.

## Layout

```
manifest.json      index the tool reads (models, versions, sizes, crc32, md5)
boot/              shared startup files (same for every model)
  esp32-bootloader-dio-40m-8MB.bin     displays built with f_flash 40 MHz (Rais CVNQ, Rais Visio)
  esp32-bootloader-dio-80m-8MB.bin     displays built with f_flash 80 MHz (Logicwood, Denver F2, Hybrid mist)
  esp32s3-bootloader-dio-80m-8MB.bin   all mainboards
  partitions-default_8MB.bin           Arduino default_8MB - used by ALL boards
  boot_app0.bin
models/<slug>/display/<slug>-display-<version>.bin       display firmware (app image, 0x10000)
models/<slug>/mainboard/<slug>-mainboard-<version>.bin   mainboard firmware
models/<slug>/config/<slug>-config-<name>.json            config.json templates
tool/FireplaceFlasher-<build>.exe                         the Flasher program itself (self-update)
tools/release.py   adds files to manifest.json (with checks)
.gitattributes     '* -text' - keeps every file byte-for-byte (see below)
```

## Golden rules

1. **Never overwrite or edit a published firmware or boot file.** Always add a new version. The
   tool caches by file name and checks every download against the manifest checksums.
   Config templates are the exception: an updated template may keep its name (delete the old
   file, then `release.py config` with the same name - it keeps the default flag). A cached copy
   with an old checksum is downloaded again. Wait ~5 minutes after a push before telling
   technicians (the plain download address can be cached that long).
2. **Never edit manifest.json by hand** - use `tools/release.py`, then `release.py check`.
3. **Keep `.gitattributes` (`* -text`).** Git on Windows (`core.autocrlf=true`) would
   otherwise change line endings in the config files on commit, and the tool would reject
   them as "failed its checksum". `release.py check` verifies the file is there.
4. **Firmware = the PlatformIO app image** `<repo>\.pio\build\esp32dev\firmware.bin`,
   not a merged/factory image.
5. **Build release firmware on Windows** (or pin `board_build.partitions = default_8MB.csv`
   with exact case). The display repos contain a `default_8mb.csv` that Windows builds
   ignore (case-insensitive name match picks the framework's default_8MB.csv). On
   Linux/macOS that file would be used and the layout would not match `boot/partitions-default_8MB.bin`.

## Publishing a new firmware

Bump `firmwareVersion` in the board's `src/main.cpp`, build in VS Code, then from this folder:

```
python tools/release.py firmware "Rais Visio" display 4.1.7 C:\Users\...\Visio_Display\.pio\build\esp32dev\firmware.bin
python tools/release.py firmware "Rais Visio" mainboard 0.4.4 C:\Users\...\Visio_main\.pio\build\esp32dev\firmware.bin
python tools/release.py check
```

Then review the changes and commit + push with GitHub Desktop. The tool sees the new
version within about 5 minutes (GitHub's raw-file cache).

`release.py` refuses:
- an image for the wrong chip (display = ESP32, mainboard = ESP32-S3),
- an image bigger than the app partition (0x330000),
- firmware whose flash speed does not match the model's bootloader (40 vs 80 MHz),
- replacing an existing file with different content,
- a config whose `fireplaceModel` differs from the model (unless `--force`),
- unsafe slugs/versions, duplicate slugs, bootloader changes that would break published firmware.

## The program itself (the Flasher updates itself)

`manifest.json` can name a newer build of the Flasher program in a `tool` entry (build name,
file, size, crc32, md5, sha256, optional note). Every Flasher from build 2026-12-03b on reads
it at start and with **Check for updates** - from build 2026-12-03d on also by itself every
6 hours while it is left open; when the build name is later than its own it asks
*Update now?*, downloads `tool/FireplaceFlasher-<build>.exe`, checks it and puts it in the
place of the running program. Older Flasher builds and the phone flasher app ignore the entry.

Publish a new program build from the program's repo with `tools\publish_tool.bat` (it checks
that the exe is built from the current source and then runs the command below), or by hand:

```
python tools/release.py tool 2026-12-10 C:\...\fireplace-flasher\release\FireplaceFlasher.exe --note "what is new"
python tools/release.py check
```

Then commit + push. `release.py` refuses a file that is not a Windows program, a build name
that is not a date with an optional letter (`2026-12-10`, `2026-12-10b` = the program's
`APP_BUILD`), an OLDER build than the published one (a Flasher never goes back), and a
different file under an already published name. `release.py remove-tool` takes the entry out
again (no more update offers; the file stays).

## Other commands

```
python tools/release.py config "Rais Visio" "Standard 2026-10" C:\...\Visio_Display\data\config.json --default
python tools/release.py note   "Rais CVNQ" "text shown in red under the model in the tool"
python tools/release.py note   "Rais CVNQ" ""                     (removes the note)
python tools/release.py model  "Denver F6" --slug denver-f6 --display-bootloader esp32-dio-80m
python tools/release.py boot   esp32-dio-80m C:\...\.pio\build\esp32dev\bootloader.bin --name esp32-bootloader-dio-80m-8MB.bin
python tools/release.py check
```

Use the **display** repo's `data\config.json` as the model config: the display holds the
master copy (with `fireplaceModel`) and pushes it to the mainboard when settings are saved.
Config templates contain the generic calibration password (also compiled into every
firmware); MQTT credentials (`mqttSet.json`) are never stored here.
