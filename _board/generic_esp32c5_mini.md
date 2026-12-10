---
layout: download
board_id: "generic_esp32c5_mini"
title: "Generic ESP32C5 Mini Download"
name: "Generic ESP32C5 Mini"
manufacturer: "Generic"
board_url:
 - "https://www.cnx-software.com/2026/04/28/esp32-c5-mini-usb-c-board-offers-dual-band-wifi-6-and-up-to-14x-gpio-pins-for-iot-projects/"
board_image: "generic_esp32c5_mini.jpg"
date_added: 2026-12-08
family: esp32c5
features:
  - Wi-Fi
  - Bluetooth/BTLE
  - Breadboard-Friendly
  - USB-C
---

The Generic ESP32C5 Mini is a small board providing an inexpensive entry into 5GHz Wifi.  It has an onboard ceramic antenna usually selected by default and a solderable jumper to switch to the on board external antenna connector.  It does not have a RGB neopixel but does have a controllable blue LED (GPIO23).

The board has 4 MB of flash and provides dual-band Wi-Fi 6, Bluetooth Low Energy, and an IEEE 802.15.4 radio for Thread and Zigbee development.  It includes USB-C connections for power, programming, and serial communication, plus BOOT and RESET buttons.  Like all C5 boards there is no CIRCUITPY drive or UF2 bootloader.

## Technical details

- Powered by a high-performance 32-bit RISC-V processor and a low-power 32-bit RISC-V processor, with a main frequency up to 2
40MHz
- Supports dual-band 2.4GHz / 5GHz Wi-Fi 6 (802.11 b/g/n) and Bluetooth 5 (LE)
- Built-in 4MB Flash memory
- 384K SRAM
- USB Type-C interface for power, programming, and debugging

## Purchase

* [Aliexpress](https://www.aliexpress.us/item/3256811970834555.html)
* [Amazon](https://www.amazon.com/dp/B0HC2SRRRV)
* [DiyMalls](https://www.diymalls.com/item/DIY0157)
* When searching for this board look for "ESP32-C5_MINI_V1.0" on the back and usually a marking on the antenna of "NiceMCU"

## Getting Started

Since the ESP32C5 chip does not have support for native USB, you won't see a CIRCUITPY drive appear when you plug it into your computer. [Here is a complete guide](https://learn.adafruit.com/circuitpython-with-esp32-quick-start/overview) for getting Circuitpython installed onto an ESP32C5 device, and for enabling [Web Workflow](https://docs.circuitpython.org/en/latest/docs/workflows.html#web) so you can load your Python code onto it.

~
** Special Note **

All board documentation shows TX on pin 14 but it is actually on pin 11 like the other Espressif implementations.  Pin 14 is one of the USB pins.  The CircuitPython board definition correcly uses pin 11 for board.TX
