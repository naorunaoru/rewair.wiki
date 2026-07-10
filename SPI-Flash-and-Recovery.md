# SPI Flash and Recovery

## Hardware mapping

The EMW3165 board uses a Macronix MX25L1606E 2 MiB external SPI flash. The
EMW3165 datasheet specifies this SPI1 mapping, which differs from the reference
WICED platform:

| Signal | STM32 pin |
| --- | --- |
| CS, software GPIO | PA15 |
| MOSI | PA7 |
| MISO | PB4 |
| SCK | PB3 |

## Flash map

- `0x000000`–`0x100FFF`: OTA staging, known-good backup, and state journal
- `0x101000`–`0x135FFF`: WICED application lookup table and WLAN firmware
- `0x136000`–`0x1FFFFF`: reserved/free

The web UI is linked into STM32 internal flash and does not occupy external
SPI flash. The exact OTA layout and rollback rules are in the
[OTA design note](https://github.com/naorunaoru/rewair/blob/main/docs/ota.md).

## Direct provisioning

The direct-write path uses OpenOCD with the WICED SRAM SPI-flash loader over
SWD/CMSIS-DAP:

```sh
scripts/flash_sflash_openocd.zsh <image> <offset>
```

The script performs readback verification. The repository also includes
`scripts/flash_wifi_firmware_sflash.zsh` for the WLAN assets and
`scripts/sflash_write_swd.tcl` for the loader protocol.

Use OpenOCD 0.12 or newer. The old OpenOCD bundled with the WICED SDK is a
JTAG-only build and does not support this CMSIS-DAP/SWD workflow.

Development firmware exposes raw readback at:

```text
GET /api/debug/sflash?addr=<hex>&len=<n<=256>
```

This route is compiled only when `REWAIR_API_CORS_DEV` is enabled.

## Recovery

Recovery requires both stock images created from your own device before its
first experimental flash: F411 internal flash and the complete external SPI
flash. The stock firmware will not operate with the internal image alone.
Rewair does not distribute either image.

Use your dump with the scripts in
[`tools/recovery`](https://github.com/naorunaoru/rewair/tree/main/tools/recovery).
The recovery guide restores both memories and also documents lower-level
helpers for targeted recovery.

Normal Rewair flashing preserves DCT. Only use the default DCT asset when you
intend to erase the saved configuration, and never reuse its generated MAC
address across multiple devices.
