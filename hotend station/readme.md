# Hotend Cleaning Station

![Hotend cleaning station](docs/images/station_front.png)

A standalone bench station for heating and cleaning **Bambu Lab quick-swap hotends** off the printer. It runs on a **BIGTREETECH SKR 3 EZ (STM32H723)** with **Marlin 2.1.3**, configured for a hotend only, and you control it with a **BTT Mini12864** screen and its knob. No PC or Raspberry Pi is needed.

## Goal

Bambu Lab's **A1, H2S, H2D, P2S and X2D** use hotends that come out of the printer in seconds. That makes it easy to swap a clogged or dirty hotend for a clean one and keep printing. The clogged one still needs heating to be cleaned, though, and doing that on the printer ties the printer up.

This station is a **platform for cleaning one or many hotends, as long as they come off the printer easily**. It uses a **Bambu Lab P2S replacement heater** (24 V heater with a built-in 100k thermistor) in a printed mount, the same way the printer heats the hotend. You slide a hotend in, choose a temperature, and then:

- **clear partial clogs** and burnt or carbonised filament
- **do cold pulls** (heat, push filament through, cool, pull)
- **burn and wipe off** ooze and blobs on the nozzle
- **purge a hotend** before switching materials

A heatsink fan runs whenever the hotend is hot, which stops heat creeping up into the cold end. Marlin's thermal protection and the auto-off timer make it safe to use on the bench.

The station is also meant to be **easy to extend**. The enclosure and mount are a base to build on, and new attachments can be designed later.

<p align="center">
  <img src="docs/images/hotend_mount.png" width="48%" alt="Hotend mount with heatsink fan">
  <img src="docs/images/station_back.png" width="48%" alt="Rear: power inlet and switch">
</p>

## Why build one? (and an off-the-shelf alternative)

I had a **leftover 24 V PSU from a Tronxy X5SA** and a spare **BTT SKR 3 EZ** board, so building my own was the obvious way to use them. It also gave me full control over the firmware, the temperatures and the safety features.

If you'd rather buy one, there are ready-made tools for this, such as the [**BIQU Panda Hotend Wizard**](https://biqu.equipment/products/biqu-panda-hotend-wizard). It's a standalone, temperature-controlled station for clearing clogs on Bambu Lab A/P/X-series hotends, and it supports cold pulls and needle clearing.

## Features

- One-click presets: **Heat to 250 °C / 280 °C / 310 °C** and **Heater OFF**
- **Auto-tune heater** from the menu. It runs a PID tune at 310 °C and saves the result. No terminal or G-code needed.
- Any temperature can be set by hand under **Temperature → Nozzle**
- A board-controlled **heatsink fan** that turns on above 50 °C and keeps running until the hotend cools
- **Auto-off**: the heater shuts off 10 minutes after it reaches temperature
- Marlin's thermal-runaway, heating-failed and min/max temperature protection
- A cleaned-up UI with no motion menu, no XYZ line and no feedrate on the status screen

```
 Info Screen
 Hotend Station   >   Heat to 250C / 280C / 310C, Heater OFF, Auto-tune heater
 Temperature      >   set any nozzle temperature by hand
 Configuration    >   store / restore settings
 Lights           >   screen backlight colour
```

## Hardware

### Reused parts

| Part | Notes |
|---|---|
| 24 V PSU (from a Tronxy X5SA) | Powers the board, the heater and the fan |
| BIGTREETECH SKR 3 EZ (STM32**H723**) | Check the chip. The H743 version needs a different build environment. |

### Purchased parts

| Part | Notes |
|---|---|
| Bambu Lab **P2S replacement heater** | 24 V heater with a 100k NTC thermistor. Measured about 109 kΩ at room temperature. |
| BTT Mini12864 V2.0 | Connects with both EXP1 and EXP2 ribbons. **No adapter** on the SKR 3 EZ. |
| Power switch | Mains switch on the rear panel |
| Resettable fuse (PTC) | Protects the 24 V circuit |
| M3 and M4 heat-set inserts | For the printed enclosure and mount |
| Crimp terminals and connectors, assorted | Wiring |
| 24 V fan | Heatsink fan, on FAN1 |
| microSD card, 32 GB or smaller, FAT32 | For flashing firmware |

You don't need stepper drivers, motors, endstops, a bed or a probe. The firmware is configured to run without them.

> ⚠️ The PSU is mains-powered. Use an earthed inlet, keep mains wiring enclosed, and turn it off at the wall before working inside.

## Repository layout

The firmware is kept separately in `marlin/`, so it stays independent of the hardware. If you only want to print or modify the enclosure and mount, you can ignore that folder. If you only want to change the firmware (presets, a different board or a different heater), you only need `marlin/` and `docs/configuration.md`.

```
hotend-cleaning-station/
├── README.md
├── docs/
│   ├── wiring.md            Board connections
│   ├── building.md          Compiling Marlin with VS Code + PlatformIO
│   ├── flashing.md          SD-card flashing, DFU/STM32CubeProgrammer, bootloader recovery
│   ├── configuration.md     Every change made to stock Marlin, and why
│   ├── troubleshooting.md   Problems hit during the build and their fixes
│   └── images/              Renders from the CAD model
└── marlin/
    └── Marlin/              Drop-in files; the folder layout matches the Marlin source tree
        ├── Configuration.h
        ├── Configuration_adv.h
        └── src/lcd/
            ├── dogm/status_screen_DOGM.cpp   (hides XYZ and feedrate)
            └── menu/menu_main.cpp            (removes Motion, puts Hotend Station first)
```

## Quick start

1. Wire the board as shown in [docs/wiring.md](docs/wiring.md).
2. Download **Marlin 2.1.3** and copy everything in `marlin/Marlin/` over the matching files in Marlin's `Marlin/` folder.
3. Build the **`STM32H723VG_btt`** environment by following [docs/building.md](docs/building.md).
4. Copy `firmware.bin` to the SD card, power on, and check that the file is renamed to `FIRMWARE.CUR`. See [docs/flashing.md](docs/flashing.md).
5. On first boot, run **Hotend Station → Auto-tune heater** once and stay nearby.

## Gallery

| Front | Side |
|---|---|
| ![Front](docs/images/station_front.png) | ![Side](docs/images/station_side.png) |
| **Rear** | **Hotend mount** |
| ![Rear](docs/images/station_back.png) | ![Hotend mount](docs/images/hotend_mount.png) |

## Limits

- **Max usable temperature is about 310 °C** in open air. The heater levels off around 320 °C, so the 350 °C preset was removed. A silicone sock, or keeping fan airflow off the heater block, can help it reach higher. See [troubleshooting](docs/troubleshooting.md).
- The thermistor uses Marlin's **custom Beta model** (100 kΩ, β 3950). Readings above 300 °C can be a few degrees off. That's fine for cleaning, but not lab-accurate.

## License

The files under `marlin/` are modified Marlin firmware sources and are licensed under the **GNU GPL v3**, the same as [Marlin](https://github.com/MarlinFirmware/Marlin).
