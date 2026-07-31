# HTU21D Environment Sensor Box

A small printed enclosure for the [Adafruit HTU21D](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/1899/5353663) temperature/humidity sensor, with an onboard RP2040-Zero so the sensor runs as its own Klipper MCU.

<img width="731" height="563" alt="Sensor box" src="https://github.com/user-attachments/assets/a49b367a-31f0-42fe-a796-4e06769dc1c2" />

## Why the RP2040?

Running I²C directly to the host was too flaky over the wire. Mounting an RP2040-Zero right on the box — with a short I²C hop to the sensor and a USB link back to the host — fixed the reliability. The RP2040 is flashed as an additional Klipper MCU.

> **Bonus:** if you're running [Kalico](https://docs.kalico.gg/), mark the RP2040 as a non-critical MCU so a stray sensor glitch can't shut down a print.

## Bill of Materials

| Qty | Item |
| --- | --- |
| 1 | [Adafruit HTU21D sensor](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/1899/5353663) |
| 1 | [RP2040-Zero](https://www.amazon.ca/RP2040-Zero-High-Performance-Pico-Like-Microcontroller-Castellated/dp/B0CXQ6NLZY) |
| 2 | M2.5 heat-set inserts |
| 2 | M2.5 × 8 mm screws |
| 2 | M4 screws (2020 mount) |
| 2 | M4 hammer / T-nuts (2020 mount) |

## Printing

Print flat in **ABS**, then install the two M2.5 heat-set inserts.

<img width="1067" height="586" alt="Print orientation" src="https://github.com/user-attachments/assets/39bfa07c-396d-468c-81ac-ae05ffff80a6" />

## Wiring

The sensor connects to the RP2040-Zero over I²C using **GP4 (SDA)** and **GP5 (SCL)** — the `i2c0b` bus.

| HTU21D | RP2040-Zero |
| --- | --- |
| SDA | GP4 |
| SCL | GP5 |
| 3V3 | 3V3 |
| GND | GND |

## Klipper Configuration

Flash the RP2040-Zero with Klipper as an added MCU, then add the following to your config:

```ini
[mcu RpiHTU21D]
serial: /dev/serial/by-id/usb-Klipper_rp2040_5054316541197C9C-if00
is_non_critical: true      # Kalico only — lets a NACK drop just this MCU

[temperature_sensor chamber_hum+temp]
sensor_type: HTU21D
i2c_mcu: RpiHTU21D
i2c_bus: i2c0b
i2c_address: 64
```

**Notes:**
- Replace the `serial:` path with your own board's ID (`ls /dev/serial/by-id/`).
- `is_non_critical` requires Kalico. On mainline Klipper, remove that line.

## Gallery

<img width="464" height="870" alt="Assembly" src="https://github.com/user-attachments/assets/0ea7baf9-5396-490a-b6c5-c49091b8fd08" />

<img width="514" height="723" alt="Mounted" src="https://github.com/user-attachments/assets/55de8757-b8e6-4837-9352-40c6629c6fff" />
