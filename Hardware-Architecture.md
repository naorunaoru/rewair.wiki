# Hardware Architecture

The Awair Element is built around several small controllers, each with a
separate job:

- **STM32F103VET6** — reads the environmental sensors
- **STM32F103RBT6** — drives the front-panel display
- **MXCHIP EMW3165** — contains the STM32F411 and Broadcom Wi-Fi radio; this is
  where Rewair runs
- **Glead ZYM-BI201** — Bluetooth 4.0 module based on the TI CC2540

The sensor set includes a Telaire T6703, Sharp GP2Y10, FIS QS-01, and SHT30.
The EMW3165 also carries a Macronix MX25L1606E 2 MiB SPI flash used for WLAN
assets and firmware-update staging.

Rewair changes only the EMW3165 firmware. It continues to use the original
sensor and display controllers through their existing serial connections.

For flash addresses and pin mapping, see [SPI Flash and Recovery](SPI-Flash-and-Recovery).
