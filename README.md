# ESP32 to iPhone LED Spectrum Project
This directory is a monorepo. It contains both endpoints of the system:
- the ESP32 (C, ESP-IDF) firmware project
- the iPhone (Swift) app project

The goal of the overall project is to control a WS2812b LED strip from an iPhone app over bluetooth, while also supporting audio-reactive effects like a spectrum analyzer. I also wanted to learn how to write low level drivers using ESP-IDF, and thought constructing a WS2812b driver with RMT and a BLE driver would be a good learning experience.

> My recommendation: never write a BLE driver from scratch without a ridiculously good understanding of how bluetooth works. Trying to learn bluetooth and write the driver at the same time was extremely difficult.

## Project layout
`LEDControllerESP32`
- ESP-IDF firmware for the ESP32-S3
- BLE GATT server
- WS2812b driver
- LED rendering logic

`LEDSpectrumAnalyzer`
- Swift / SwiftUI iPhone app
- BLE central
- microphone and local-audio processing
- UI for modes like color picker and spectrum control

## Communication flow

1. ESP32 advertises a custom LED service
2. iPhone app scans for and connects to it
3. iPhone reads a config characteristic from the ESP32
4. iPhone uses that config to determine how many audio bands to send
5. iPhone sends command packets to the ESP32
6. ESP32 turns those packets into LED output

That means the ESP32 is the source of truth for strip config, and the phone adapts to it.

## Current command model
The main command bytes right now are:
- `0x01` color picker
- `0x02` phone/app audio magnitudes
- `0x04` external microphone placeholder

Phone/app audio packets look like:
```c
[<command_byte>, <data>, <data>, ...]
```

The app computes the FFT and sends magnitudes (saves compute power on the ESP32). The ESP32 receives those magnitudes and renders them across the strip.

## Current supported usage
Right now the system can do:
- set the strip to a chosen RGB color
- use phone microphone audio as a spectrum source
- use imported local audio files as an exact-sync spectrum source


## Folder locations
If you want to change bluetooth protocol / LED rendering:
- start in `LEDControllerESP32`

If you want to change the app UI / audio processing / BLE central behavior:
- start in `LEDSpectrumAnalyzer`

