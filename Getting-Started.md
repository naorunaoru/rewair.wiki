# Getting Started

## What you need

- An Awair V1
- A 3.3 V CMSIS-DAP probe, such as a Raspberry Pi Pico running YAPicoprobe
- Access to the four round test pads beside the metal sensor can on the sensor board
- [probe-rs](https://probe.rs/docs/getting-started/installation/) and OpenOCD
  0.12 or newer

The probe is required for the initial installation and low-level recovery.
For a closer look at the device itself, see [Hardware Architecture](Hardware-Architecture).

## Connect the probe

**To flash, connect TP61 to GP2 (SWCLK), TP60 to GP3 (SWDIO), and board GND
to Pico GND.** Unplug both devices before soldering.
Face the BI201 module toward you with the power jack at the bottom. At the
upper left, find the four round gold pads between the six-pin header and the
round metal can. These pads reach the STM32F411 inside the EMW3165 on the
reverse side. The large square chip visible in the middle is the sensor F103.

On the Pico, face the component side up with USB at the top. Count down the
left header from pin 1 (GP0). The table lists the Pico pins for each wire.

![Awair V1 board outline and enlarged test-pad row with wires to GND, SWCLK, SWIO and UART RX](./images/awair-v1-swd.png)

| Awair pad, top to bottom | Signal on the Awair | Raspberry Pi Pico running YAPicoprobe |
| --- | --- | --- |
| **TP61** | SWCLK (F411 PA14) | GP2, pin 4 · clock from probe |
| **TP60** | SWDIO (labeled SWIO in the drawing, F411 PA13) | GP3, pin 5 · bidirectional data |
| **TP104** | F411 UART RX, shared with BI201 TX | Leave open. Keep GP4 (probe TX, pin 6) disconnected. |
| **TP103** | F411 UART TX | Optional wire to GP5 (probe RX, pin 7) |

For **GND**, find the top pin of the adjacent six-pin header, closest to the
board corner. With power disconnected, check continuity between that pin and
the power jack’s negative contact. Use the polarity symbol on the Awair
adapter to identify the contact. If the resistance is near zero, connect the
corner pin to Pico GND (e.g. pin 3).

Power the Awair with its own adapter and the Pico by USB. Leave the Pico
power pins disconnected. For another CMSIS-DAP probe, match SWCLK, SWDIO and
GND by name. If it requires VTref, connect its sense input to verified target 3.3 V.

**TP103 is an optional tap for Bluetooth traffic in Rewair.** To listen, open
the probe’s CDC-UART port at 115200 8N1 with flow control off. Rewair disables
its text console. The BI201 drives the F411 receive line, which is why the
probe’s TX pin stays open. [BI201 wiring](Hardware-Architecture#f411--bi201) ·
[YAPicoprobe pin assignments](https://github.com/rgrr/yapicoprobe/blob/master/doc/hardware.adoc)

## Get the tools

Clone this repository and enter it:

```sh
git clone https://github.com/naorunaoru/rewair.git
cd rewair
```

### Check the SWD connection

Run `probe-rs list` to check that the host sees the probe. Then read the
target’s device ID with OpenOCD before making the stock backup.

```sh
openocd -f interface/cmsis-dap.cfg -c "transport select swd" \
  -f target/stm32f4x.cfg -c "adapter speed 950" \
  -c init -c "mdw 0xe0042000 1" -c shutdown
```

Look at the **value after the address** on the `0xe0042000` line. Its last
three hex digits must be **431** for the STM32F411. If the probe appears but
the read fails, check target power, common ground and the two SWD wires. If
the value identifies a different chip, recheck the pad row before flashing.
[STM32F411 reference manual, MCU device ID](https://www.st.com/resource/en/reference_manual/rm0383-stm32f411xce-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)

## Step 0: back up the original firmware

Do this **before flashing anything**. Rewair does not distribute the stock
firmware. Without a dump from your own device, you cannot restore it to stock.
The stock system needs both F411 internal flash and the external SPI flash.

Download `rewair-sflash-loader.bin` from the
[latest release](https://github.com/naorunaoru/rewair/releases/latest), but do
not flash anything yet. Use the loader for the backup:

```sh
STUB_IMAGE=/path/to/rewair-sflash-loader.bin \
  tools/recovery/backup_stock_emw3165.zsh ../dumps/my-awair-v1-stock
```

The command creates one backup directory containing both flash images and
prints their SHA-256 checksums. Keep that directory somewhere safe.

## Install a precompiled release

1. From the [latest release](https://github.com/naorunaoru/rewair/releases/latest),
   download these files into one directory:

   - `rewair-bootloader.bin`
   - `rewair-application.bin`
   - `rewair-sflash.bin`
   - `rewair-sflash-loader.bin`
   - `SHA256SUMS.txt`

2. With the CMSIS-DAP probe still connected, install the release using the
   Step 0 backup directory:

   ```sh
   BACKUP_DIR=../dumps/my-awair-v1-stock \
     scripts/install_release.zsh /path/to/downloaded-release-files
   ```

The installer verifies the downloaded checksums, writes the external SPI-flash
image, then flashes the bootloader and application. It preserves DCT and saved
device configuration.

Do not flash `rewair-default-dct.bin` during a normal installation. It erases
saved configuration and contains a build-generated MAC address.

For a source build and the exact flash commands, continue to
[Building and Flashing](Building-and-Flashing).

## First boot

If no Wi-Fi credentials are saved, Rewair starts an open setup network named
`rewair-setup-<xxxx>`, where `<xxxx>` is derived from the final two bytes of
the Wi-Fi MAC address. Join it and open `http://192.168.0.1/`. The captive
portal should normally open automatically.

Select a network and save its credentials. Rewair stores the network and
switches from access-point mode to station mode. Once joined, open the device's
LAN address to use the same portal.

See [Networking and MQTT](Networking-and-MQTT) for fallback behavior and Home
Assistant setup.

## Recovering a device

If an experimental flash no longer boots, use your Step 0 dump with the scripts
in [`tools/recovery`](https://github.com/naorunaoru/rewair/tree/main/tools/recovery).
If you skipped Step 0, Rewair cannot supply the missing stock firmware.
Low-level SPI-flash details are covered in [SPI Flash and Recovery](SPI-Flash-and-Recovery).
