Made a little box for HTU21D environment sensor by adafruit
<img width="731" height="563" alt="image" src="https://github.com/user-attachments/assets/a49b367a-31f0-42fe-a796-4e06769dc1c2" />
I2c was too flaky, attached a rpi 2040 on it.

used pin 4 and 5 for the i2c0b bus.

adafruit HDU21D sensor:
https://www.digikey.ca/en/products/detail/adafruit-industries-llc/1899/5353663
rpi 2040:
https://www.amazon.ca/RP2040-Zero-High-Performance-Pico-Like-Microcontroller-Castellated/dp/B0CXQ6NLZY
2X m2.5 heatset inserts
2X m4 screws for 2020 mount
2X M4 hammer or T nut for 2020 mount
2X 8mm m2.5 screw

print flat with abs, insert the heatset.
<img width="1067" height="586" alt="image" src="https://github.com/user-attachments/assets/39bfa07c-396d-468c-81ac-ae05ffff80a6" />

flash the rpi with klipper as an added MCU and voila... bonus if you have kalico and set it has non-critical mcu

because it's using pin 4 and 5, here's the configuration:

[mcu RpiHTU21D]
serial: /dev/serial/by-id/usb-Klipper_rp2040_5054316541197C9C-if00
is_non_critical: true 

[temperature_sensor chamber_hum+temp]
sensor_type: HTU21D
i2c_mcu: RpiHTU21D
i2c_bus: i2c0b
i2c_address: 64

<img width="464" height="870" alt="image" src="https://github.com/user-attachments/assets/0ea7baf9-5396-490a-b6c5-c49091b8fd08" />

<img width="514" height="723" alt="image" src="https://github.com/user-attachments/assets/55de8757-b8e6-4837-9352-40c6629c6fff" />


