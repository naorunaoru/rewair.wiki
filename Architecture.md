# Architecture

## Repository layout

- `wiced/apps/rewair/local_bridge` — main WICED 3.3.1 application
- `wiced/platforms/AWAIR` — EMW3165 platform pin map and OTA boot copier
- `webui` — Preact and htm portal built by Vite and packed as RWFS
- `tests/host` — host-buildable tests for firmware-independent modules
- `scripts` — build, flash, package, and smoke-test automation
- `tools/f103_debug` — F103-side SWD and GDB diagnostics
- `wiced/apps/rewair/bi201_probe` and `tools/bi201` — BI201 UART/BLE probes and clients
- `tools/legacy/emw3165_sensor_console` — bare-metal fallback console
- `tools/recovery` — stock F411 recovery scripts
- `docs` — code-versioned status, OTA, Bluetooth, and compatibility notes

## Main firmware modules

The local bridge is divided into small modules:

- `local_bridge.c` — entry point, sensor UART/reset handling, and boot sequence
- `rewair_state` — live sensor, score, Wi-Fi, time, and settings cache
- `rewair_settings` — DCT-persisted name, units, timezone, and display settings
- `rewair_tz` — POSIX timezone parsing and F103 time-frame formatting
- `rewair_frames` / `rewair_frame_rx` — F103 UART framing
- `rewair_wifi_dct` — saved-network list and priority in WICED DCT
- `rewair_wifi_scan` / `rewair_wifi_join` — scanning and connection flow
- `rewair_net_mode` — mutually exclusive station/setup-AP state machine
- `rewair_mqtt` / `rewair_mqtt_packet` — MQTT transport, retained telemetry,
  last will, and Home Assistant discovery
- `rewair_score` — sensor-index-to-score calculation
- `rewair_walltime` — epoch and wall-clock helpers
- `rewair_fmt` — IP, MAC, SSID, and text formatting
- `rewair_json` — JSON output and request parsing with vendored jsmn
- `rewair_api` — transport-neutral operations shared by HTTP and BLE
- `rewair_ble` / `rewair_ble_proto` — BI201 driver and CRC-protected BLE API
- `rewair_drops` — dropped-frame counters
- `rewair_uifs` — storage-independent reader for packed RWFS images
- `rewair_ota` — chunked upload, validation, and trial-boot confirmation
- `web_api.c` — HTTP route table, JSON handlers, and server-sent events
- `web_ui.c` — embedded UI serving and fallback page

The old `rewair_console` source remains as reference but is no longer built;
USART1 is dedicated to the BI201.

## Data flow

The F411 receives sensor and device frames from the original F103 controller.
It maintains a live state cache and exposes transport-neutral operations
through `rewair_api`. HTTP and BLE adapters use the same serializers and status
semantics. The web UI consumes those operations, while MQTT publishes retained
telemetry and Home Assistant discovery records.

For implementation-specific details, see the repository's
[status](https://github.com/naorunaoru/rewair/blob/main/docs/status.md),
[OTA](https://github.com/naorunaoru/rewair/blob/main/docs/ota.md), and
[BI201](https://github.com/naorunaoru/rewair/blob/main/docs/bi201.md) notes.
