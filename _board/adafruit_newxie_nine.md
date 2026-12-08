---
layout: download
board_id: "adafruit_newxie_nine"
title: "Newxie Nine Download"
name: "Newxie Nine"
manufacturer: "Adafruit"
board_url:
 - "https://www.adafruit.com/product/6580"
board_image: "adafruit_newxie_nine.jpg"
date_added: 2026-12-08
family: esp32s3
bootloader_id: adafruit_newxie_nine
download_instructions: https://learn.adafruit.com/adafruit-newxie-nine-controller-board/install-circuitpython
downloads_display: true
features:
  - STEMMA QT/QWIIC
  - Wi-Fi
  - Bluetooth/BTLE
  - USB-C
  - External Display

---

The Newxie Nine is a 9" x 1.25" controller board that drives NINE [Adafruit 1.14" 240x135 Color Newxie TFT Displays](https://www.adafruit.com/product/6113). We originally designed it to either function as a TFT menorah (yes, technically a hannukiah because it has 9 not 7 lights), or a desk clock with animated digits. But there's probably other ridiculous possibilities\! (Pack of virtual pets? Home assistant remote control? Sensor instrument panel? Tracker for 9 stocks? Memory game?)

The main board has an ESP32-S3 driver module with 4MB flash and 2MB PSRAM, so that will give you WiFi for wireless time-sync or other data transfer. The S3 also has BLE support, if desired. Each display has separate chip-select and backlight control pins. All nine share a D/C line, while clock and data are shared within two groups: five displays on one SPI bus and four on the other. Both buses can transfer data simultaneously using DMA for faster display updates. This kit comes with nine 1.14" TFT Newxies that plug into the 2x7 sockets up top.

For user interactivity, there's a capacitive touch pad in front of each display, read by an [MPR121](https://www.adafruit.com/product/1982), so you can use that to select different modes or turn on/off each display. There's also a separate Stemma QT I2C port on the end for adding more sensors, or an external RTC if you don't want to use WiFi for time sync. There's also a reset button, and an on/off switch. The 'boot' button can get into the bootloader or be used to switch modes separately from the capacitive touch pads.

For storing images or animations, there's a MicroSD card slot, which is wired up with 4-bit SDIO for high speed reads. The ESP32-S3's 2 MB of PSRAM is a good place to buffer it before blitting to the 9 TFTs. Our menorah & split-flap clock demos above use the built in flash for images, so no microSD is required.

Power comes from the USB-C on the back, that's also how you can upload new firmware designs. Since everything is open source hardware and documented, you don't have to stick with our demos: design your own\!

This Newxie Nine Controller Board comes with:

* Newxie Nine Controller Board, fully assembled.  
* Newxie Nine Base Plate, to help the assembly sit flat and protect components.  
* 4 x M3 Machine Screws to attach the base plate  
* 4 x Rubber Bumpers, put these on the bottom  
* One 2x7 female socket 'riser' header 8.5mm, which you can use to 'elevate' one of the displays for our menorah (yes yes, hannukiah) demo\!  
* Nine [Adafruit 1.14" 240x135 Color Newxie TFT Displays](https://www.adafruit.com/product/6113) are included here\! No soldering required, just plug 'em in and you're ready to rock

## Purchase

* [Adafruit](https://www.adafruit.com/product/6580)
