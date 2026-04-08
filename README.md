# ESP32 to iPhone LED Spectrum Project
This directory is the umbrella for the full project. It contains both sides of the system:
- the ESP32 firmware project
- the iPhone app project

The goal of the overall project is to control a WS2812b LED strip from an iPhone app over bluetooth, while also supporting audio-reactive effects like a spectrum analyzer.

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

## How the two halves work together
The iPhone app connects to the ESP32 over BLE.

The overall flow is:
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
[0x02, mag0, mag1, mag2, ...]
```

The app computes the FFT and sends magnitudes. The ESP32 receives those magnitudes and renders them across the strip.

## Current supported usage
Right now the system can do:
- set the strip to a chosen RGB color
- use phone microphone audio as a spectrum source
- use imported local audio files as an exact-sync spectrum source

## Why the repo is split this way
These are really two different codebases:
- embedded C / ESP-IDF firmware
- iPhone Swift / SwiftUI app

Keeping them in separate folders makes it easier to work on each side independently, but keeping them under one parent folder makes the total project easier to reason about.

## Where to start depending on what you want to change
If you want to change bluetooth protocol / LED rendering:
- start in `LEDControllerESP32`

If you want to change the app UI / audio processing / BLE central behavior:
- start in `LEDSpectrumAnalyzer`

If you want to understand the total system first:
- read this README, then the README in each subproject
