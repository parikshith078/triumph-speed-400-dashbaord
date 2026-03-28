# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A custom real-time OBD-II gauge display for the Triumph Speed 400 motorcycle. Built in two phases:

- **Phase 1:** React Native mobile app connecting to a Bluetooth OBD-II dongle (Vgate iCar Pro BLE 4.0+)
- **Phase 2:** Standalone hardware unit (ESP32 or Raspberry Pi Zero 2W) with a round TFT screen, dashboard-mounted

**Status:** Pre-build / idea stage. No code exists yet.

---

## Phase 1 — Mobile App

### Tech Stack

| Layer | Choice |
|-------|--------|
| Framework | React Native |
| BLE | `react-native-ble-plx` |
| Animations | React Native Reanimated + Skia |
| State | Zustand |

### Screens

1. **Connection** — scan and pair with OBD dongle
2. **Main gauge** — animated RPM arc + speed readout
3. **Settings** — unit preferences, PID selection

### Data Pipeline

```
Bike ECU → OBD-II port → Bluetooth dongle → App → Display
```

### OBD PIDs

| PID | Data |
|-----|------|
| 0x0C | Engine RPM |
| 0x0D | Vehicle speed |
| 0x05 | Coolant temperature |
| 0x11 | Throttle position |
| 0x04 | Engine load |

**Note:** Motorcycle ECUs may expose fewer standard PIDs than cars. Verify which PIDs the Speed 400 actually responds to using OBD Fusion or Car Scanner before building against them.

### Gauge Design

- RPM: sweeping arc, color shifts green → amber → red
- Speed: large numeric with pulsing ring on acceleration
- Optional: gear indicator estimated from speed/RPM ratio

### Development Milestones

1. BLE connection to dongle + raw data logging
2. OBD PID response parsing
3. Static gauge UI components
4. Live data wired into animated gauges
5. Connection state handling (disconnect, reconnect, timeout)
6. Polish: dark theme, brightness, keep-awake

---

## Hardware Notes

- **Dongle:** Vgate iCar Pro BLE 4.0 or iCar Pro 2S (BLE 5.2). Avoid cheap ELM327 clones (Bluetooth 2.1 — unreliable for programmatic connection).
- **OBD connector:** Speed 400 should have a standard 16-pin OBD-II port (BS6/Euro 5). If it's the Triumph proprietary 6-pin, a ₹300–500 adapter is needed.
- **Phase 2 hardware:** ESP32 or Raspberry Pi Zero 2W + small round TFT screen.
