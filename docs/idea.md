# Custom OBD Display — Project Brief
**Bike:** Triumph Speed 400  
**Last updated:** March 2026  
**Status:** Idea / Pre-build

---

## What

A two-phase project to build a custom real-time gauge display for the Triumph Speed 400 — starting as a mobile app, then evolving into a dedicated hardware unit mounted on the bike's dashboard.

### Phase 1 — Mobile app
A smartphone app (Android/iOS) that connects to a Bluetooth OBD-II dongle plugged into the bike's OBD port. It reads live ECU data and displays RPM and speed with animated, visually appealing gauge UI — the kind of experience the stock digital cluster doesn't offer.

### Phase 2 — Hardware display unit
A compact, standalone display unit built around a microcontroller (ESP32 or Raspberry Pi Zero 2W) with a small round TFT screen. It replaces the phone entirely, mounts on the right section of the Speed 400's dashboard, and shows the same live gauge data in a clean, always-on form factor — similar in spirit to the Chigee AIO-5 Lite but custom-built at a fraction of the cost.

---

## Why

The Speed 400's stock dash has two sections:
- An analog speedometer (looks great, no complaints)
- A small rectangular digital display showing RPM, trip, and other data — barely readable in sunlight, not visually engaging

The Chigee display unit solves this with a proper animated gauge UI and OBD connectivity, but costs significantly more than this project will. The goal here is to build something equivalent — or better, because it's fully custom — for a fraction of the price, while learning embedded systems and mobile development along the way.

---

## How

### Data pipeline

```
Bike ECU  →  OBD-II port  →  Bluetooth dongle  →  App / MCU  →  Display
```

The OBD-II dongle reads standard PID data from the ECU and broadcasts it over Bluetooth LE. The app or microcontroller receives this data and renders it as animated gauges.

### Hardware: OBD dongle

**Recommended:** Vgate iCar Pro BLE 4.0 (or iCar Pro 2S for BLE 5.2)  
**Where to buy:** Amazon.in  
**Budget:** ₹2,000 – ₹5,000  
**Why not a cheap ELM327 clone:** Old Bluetooth 2.1 clones are flaky, require manual pairing, and make custom app development painful. BLE 4.0+ is mandatory for reliable programmatic connection.

**Important pre-check:** Confirm the Speed 400 has a standard 16-pin OBD-II connector (it should, given BS6/Euro 5 compliance) — not a Triumph proprietary 6-pin. If 6-pin, a ₹300–500 adapter cable is needed.

### Key OBD PIDs to read

| PID | Data |
|-----|------|
| 0x0C | Engine RPM |
| 0x0D | Vehicle speed |
| 0x05 | Coolant temperature |
| 0x11 | Throttle position |
| 0x04 | Engine load |

Note: Motorcycle ECUs sometimes expose fewer standard PIDs than cars. Test with a free OBD app (like OBD Fusion or Car Scanner) first to confirm which PIDs the Speed 400 actually responds to.

---

## Phase 1 build — Mobile app

### Tech stack

| Layer | Choice | Reason |
|-------|--------|--------|
| Framework | React Native | Cross-platform, good BLE library ecosystem |
| BLE | `react-native-ble-plx` | Mature, well-documented |
| Animations | React Native Reanimated + Skia | Smooth 60fps gauge animations |
| State | Zustand | Lightweight, no boilerplate |

### App screens (v1 scope)

1. **Connection screen** — scan and pair with OBD dongle
2. **Main gauge screen** — animated RPM arc + speed readout
3. **Settings screen** — unit preference, PID selection

### Gauge animation ideas

- RPM: sweeping arc gauge, colour shifts from green → amber → red as RPM climbs
- Speed: large numeric with a subtle ring that pulses on acceleration
- Optional: gear indicator estimated from speed/RPM ratio

### Development milestones

1. Connect to Vgate dongle via BLE and read raw data — log to console
2. Parse OBD PID responses into human-readable values
3. Build static gauge UI components
4. Wire live data into animated gauges
5. Add connection state handling (disconnect, reconnect, timeout)
6. Polish: dark theme, brightness control, lock screen keep-awake

