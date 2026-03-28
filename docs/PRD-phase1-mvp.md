# PRD: Phase 1 MVP — BLE OBD Connection & RPM Display

## Problem Statement

I ride a Triumph Speed 400 and want to see live engine RPM on my phone while riding. The stock instrument cluster is readable but I want a custom display I control. I have an ELM327 BLE OBD-II dongle plugged into the bike's OBD port. I need a React Native iOS app that connects to that dongle over Bluetooth Low Energy, sends the RPM PID query, and displays the live RPM reading as text on screen.

## Solution

An Expo (TypeScript, iOS) app using a custom dev client (required for BLE — does not run in standard Expo Go), with two screens:

1. A **Scan screen** that discovers nearby BLE devices and lets me tap to connect to the dongle.
2. A **Dashboard screen** that continuously polls the RPM PID and displays the current RPM value as a large text readout, with a disconnect button.

The communication stack is layered so the ELM327 protocol logic is decoupled from the BLE transport — making it straightforward to swap in a WiFi transport later without rewriting the protocol layer.

## User Stories

1. As a user, I want the app to scan for nearby BLE devices on launch, so that I can find my OBD dongle without manually entering any IDs.
2. As a user, I want to see a list of discovered BLE devices with their names, so that I can identify my dongle in the list.
3. As a user, I want scanning to run continuously until I connect, so that the dongle appears even if I open the app before plugging it in.
4. As a user, I want to tap a device in the list to initiate a connection, so that connecting requires no configuration.
5. As a user, I want to see a connecting indicator while the BLE handshake is in progress, so that I know the app hasn't frozen.
6. As a user, I want the app to automatically run the ELM327 init sequence after connecting, so that I don't need to know anything about AT commands.
7. As a user, I want to be told if the init sequence fails, so that I know the dongle is connected but not responding correctly.
8. As a user, I want the Dashboard screen to appear automatically once init succeeds, so that I don't need an extra tap to start seeing data.
9. As a user, I want to see the current engine RPM displayed as a large number on the Dashboard screen, so that it is readable at a glance.
10. As a user, I want the RPM value to update continuously while I am on the Dashboard screen, so that I see live data and not a stale snapshot.
11. As a user, I want to see a "---" or similar placeholder when an RPM reading has not arrived yet, so that I can distinguish "no data" from "zero RPM".
12. As a user, I want to see the connection status (connected / polling / error) on the Dashboard screen, so that I know the data is live.
13. As a user, I want a disconnect button on the Dashboard screen, so that I can cleanly disconnect and return to the Scan screen.
14. As a user, I want the app to detect when the BLE connection drops unexpectedly, so that I am not left staring at stale data.
15. As a user, I want to be returned to the Scan screen automatically on unexpected disconnect, so that I can reconnect without restarting the app.
16. As a user, I want the app to request Bluetooth permissions on first launch, so that BLE scanning works without manual setup in iOS Settings.

## Implementation Decisions

### Module Breakdown

**Transport Interface**
A TypeScript interface (`ITransport`) defining `connect`, `disconnect`, `write`, and `onData` (observable/callback). The BLE Service implements this interface. Future WiFi transport will also implement this interface. The ELM327 Service depends only on `ITransport`, never on BLE directly.

**BLE Service**
Implements `ITransport`. Owns all `react-native-ble-plx` interactions: scanning for devices, connecting, discovering services/characteristics, writing to the writable characteristic, and subscribing to the notify characteristic. Emits raw byte data upward via the `onData` callback. Handles iOS permission requests for Bluetooth.

Known ELM327 BLE UUID patterns to try at connection time (in order):
- Service `FFE0`, Characteristic `FFE1` (write + notify)
- Service `FFF0`, Write `FFF2`, Notify `FFF1`

**ELM327 Service**
Accepts an `ITransport` instance at construction. Manages the init sequence on connect:
1. `ATZ\r` — reset
2. `ATE0\r` — echo off
3. `ATL0\r` — linefeeds off
4. `ATSP0\r` — auto protocol

After init, exposes a `sendCommand(cmd: string): Promise<string>` method that sends a command and resolves with the full response string. Handles response buffering (ELM327 responses are terminated with `>`).

**OBD PID Parser**
Pure functions, no side effects, no dependencies on BLE or ELM327. Each parser function takes a raw response string and returns a typed value or throws a parse error. For MVP, one function: `parseRPM(response: string): number`. The raw response for RPM (`010C`) looks like `41 0C 1A F8` — the formula is `((A * 256) + B) / 4`.

**Zustand Store**
Single store with two slices:
- Connection state: `idle | scanning | connecting | initialising | connected | error`, the connected device name, and an error message if applicable.
- Sensor state: `rpm: number | null`, `lastUpdatedAt: number | null`.

Actions: `startScan`, `connectToDevice`, `disconnect`, `setRPM`, `setConnectionError`.

**Navigation**
React Navigation with a stack navigator. Two screens: `ScanScreen` and `DashboardScreen`. Navigation is driven by connection state in the Zustand store — the store transitioning to `connected` triggers navigation to Dashboard; transitioning to `idle` or `error` returns to Scan.

**RPM Polling Loop**
Runs on the Dashboard screen. On mount, starts a loop: send `010C\r` via ELM327 Service → receive response → parse via OBD PID Parser → dispatch `setRPM` to store → repeat. Loop stops on unmount or disconnect. No fixed interval timer — each request is fired after the previous response is received (request-response chaining) to avoid flooding the dongle.

### iOS-Specific Requirements

- `NSBluetoothAlwaysUsageDescription` must be set in `Info.plist`
- Background BLE modes are NOT required for MVP (app is foreground-only)
- Minimum iOS target: 14.0
- Project scaffolded with `create-expo-app` using the blank TypeScript template
- `expo-dev-client` installed and a custom dev client built via EAS Build before BLE development begins — this is a one-time step
- NativeWind used for all component styling — Tailwind class names via the `className` prop, configured with a `tailwind.config.js` at project root

### Architecture Decision: Transport Abstraction

The ELM327 Service must not import from `react-native-ble-plx` or reference BLE in any way. It accepts an `ITransport` at construction. This is the single most important architectural constraint — it is what makes the WiFi upgrade path cheap.

## Testing Decisions

**What makes a good test here:** Test external behavior only. For the OBD PID Parser, this means: given a known raw response string, assert the correct typed value is returned. Do not test internal parsing steps. Tests should be runnable with `jest` without a device, simulator, or BLE stack.

**Module to test: OBD PID Parser**
- `parseRPM("41 0C 1A F8")` → `1726`
- `parseRPM("41 0C 00 00")` → `0`
- `parseRPM("41 0C FF FF")` → `16383.75` (max value)
- `parseRPM("NO DATA")` → throws
- `parseRPM("UNABLE TO CONNECT")` → throws
- `parseRPM("")` → throws
- Response with leading/trailing whitespace or `>` prompt → handled correctly

No tests are written for BLE Service or ELM327 Service in this phase — they require hardware or complex mocking of native modules, and the ROI is low for a personal tool at MVP stage. Jest is available out of the box with Expo.

## Out of Scope

- Animated RPM gauge (arc, color shifts) — Phase 1 polish
- Any PID other than RPM (speed, coolant temp, throttle, engine load)
- Settings screen
- Android support
- WiFi transport implementation
- Background BLE operation (screen-off data collection)
- Gear indicator
- App Store distribution or TestFlight
- Reconnect-on-resume logic
- Multiple dongle support or device pairing persistence

## Further Notes

- The specific BLE service/characteristic UUIDs of the dongle are unknown. The app should attempt the two common ELM327 UUID patterns at connect time and surface a clear error if neither works. If both fail, the fallback is to use nRF Connect to manually inspect the dongle's services.
- Cheap ELM327 clones can be slow to respond after `ATZ`. The ELM327 Service should use a generous timeout (3–5 seconds) for the reset command specifically.
- The Speed 400 ECU may not respond to all standard PIDs. RPM (0x0C) is the most universally supported and is the right starting point to validate the full stack end-to-end.
