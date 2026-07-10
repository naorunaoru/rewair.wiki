# Rewair Wiki

Rewair is custom firmware for reviving original Awair Element units by
replacing the firmware on the EMW3165 Wi-Fi module. The firmware keeps the
original sensor and display electronics in use and adds a local web portal,
Wi-Fi setup, MQTT/Home Assistant integration, and firmware updates.

## Guides

- [Getting Started](Getting-Started) — hardware, installation, and first boot
- [Building and Flashing](Building-and-Flashing) — toolchain, source builds, and SWD flashing
- [Architecture](Architecture) — repository layout and firmware modules
- [Web UI and API](Web-UI-and-API) — embedded UI, development preview, and HTTP routes
- [Networking and MQTT](Networking-and-MQTT) — setup AP, saved networks, and Home Assistant
- [SPI Flash and Recovery](SPI-Flash-and-Recovery) — flash map, provisioning, and stock recovery
- [Development and Testing](Development-and-Testing) — host tests, smoke tests, and release packaging

## Implementation notes

Some technical documents stay versioned beside the code because they change
with the firmware implementation:

- [OTA design and rollback](https://github.com/naorunaoru/rewair/blob/main/docs/ota.md)
- [BI201 and Bluetooth transport](https://github.com/naorunaoru/rewair/blob/main/docs/bi201.md)
- [Current status and diagnostics](https://github.com/naorunaoru/rewair/blob/main/docs/status.md)
- [Compatibility notes](https://github.com/naorunaoru/rewair/blob/main/docs/compatibility/README.md)

Return to the [repository](https://github.com/naorunaoru/rewair).
