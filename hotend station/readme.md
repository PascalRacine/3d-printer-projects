# Hotend Cleaning Station

A standalone bench station that heats a 24 V 3D-printer hotend to a set temperature so the nozzle can be cleaned off the printer. It runs on a **BIGTREETECH SKR 3 EZ (STM32H723)** with **Marlin 2.1.3**, configured for a hotend only, and you control it with a **BTT Mini12864** screen and its knob. No PC or Raspberry Pi is needed.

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

| Part | Notes |
|---|---|
| BIGTREETECH SKR 3 EZ (STM32**H723**) | Check the chip. The H743 version needs a different build environment. |
| BTT Mini12864 V2.0 | Connects with both EXP1 and EXP2 ribbons. **No adapter** on the SKR 3 EZ. |
| 24 V PSU | Powers the board, the heater and the fan |
| 24 V hotend with 100k NTC thermistor | Measured about 109 kΩ at room temperature |
| 24 V fan | Heatsink fan, on FAN1 |
| microSD card, 32 GB or smaller, FAT32 | For flashing firmware |

You don't need stepper drivers, motors, endstops, a bed or a probe. The firmware is configured to run without them.

## Repository layout

```
hotend-cleaning-station/
├── README.md
├── docs/
│   ├── wiring.md            Board connections
│   ├── building.md          Compiling Marlin with VS Code + PlatformIO
│   ├── flashing.md          SD-card flashing, DFU/STM32CubeProgrammer, bootloader recovery
│   ├── configuration.md     Every change made to stock Marlin, and why
│   └── troubleshooting.md   Problems hit during the build and their fixes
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

## Limits

- **Max usable temperature is about 310 °C** in open air. The heater levels off around 320 °C, so the 350 °C preset was removed. A silicone sock, or keeping fan airflow off the heater block, can help it reach higher. See [troubleshooting](docs/troubleshooting.md).
- The thermistor uses Marlin's **custom Beta model** (100 kΩ, β 3950). Readings above 300 °C can be a few degrees off. That's fine for cleaning, but not lab-accurate.

## License

The files under `marlin/` are modified Marlin firmware sources and are licensed under the **GNU GPL v3**, the same as [Marlin](https://github.com/MarlinFirmware/Marlin).
