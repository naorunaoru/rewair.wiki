# F103 ↔ EMW3165 UART Protocol

The original F103 sensor/display controller communicates with the EMW3165's
STM32F411 over USART2 at 115200 8N1. Rewair keeps this interface so the stock
sensor and display firmware remain in service.

## Frame format

```text
*CMDLLLLLLLL\0field\0value\0...#
```

- `CMD` is a four-byte ASCII token.
- `LLLLLLLL` is the eight-digit uppercase hexadecimal payload length.
- The payload is a sequence of NUL-separated fields.
- `#` terminates the frame.

The receiver validates the header, declared length, and trailer before handing
a frame to the bridge.

## Commands used by Rewair

Current firmware sends:

| Token | Purpose |
| --- | --- |
| `NETW` | Network state, RSSI, address, and MAC |
| `TINF` | Timezone and daylight-saving transition data derived from the saved POSIX rule |
| `TIME` | Current wall-clock time |
| `DISP` | Display mode |
| `SLEP` | Ambient-light brightness and blanking policy |
| `SCOR` | Calculated score and sensor-index display data |

Current firmware handles these incoming frames explicitly:

| Token | Purpose |
| --- | --- |
| `SENS` | Sensor readings used for status, scoring, and MQTT |
| `REDY` | Sensor-board ready indication |
| `RUNN` | Running/liveness indication |
| `BTST` | Boot/self-test state |
| `TEST` | Test lifecycle state |
| `NETD` | Network-down request/state |
| `NETR` | Network-restart request/state |

## `SENS` fields

The stock F103 emits processed `temp`, `humid`, `co2`, `voc`, `dust`, and
`light` values plus `temp_raw`, `humid_raw`, `co2_raw`, `voc_raw`, and
`dust_raw`. The processed fields `temp` through `dust` are required for a
complete stock F411 update; the raw fields are supplemental.

For the Sharp GP2Y1023, `dust` is the F103's peak-held and decayed PM value in
µg/m³. `dust_raw` is the most recently captured PWM width in microseconds, so
the two fields need not describe the same instantaneous pulse. The exact
conversion and filter are documented in
[Stock Firmware Analysis](Stock-Firmware-Analysis).

## Stock boot and feedback sequence

After `REDY`, the stock F411 sends `NETW`, waits 20 ms, and sends `TINF`.
`TIME` is sent by the time-synchronization paths rather than by the `REDY`
handler. After each complete `SENS`, the F411 updates its sensor state and sends
`SCOR` back to the F103.

No PM calibration, zero, offset, or baseline command exists in the recovered
protocol. `FDEF` belongs to explicit factory-default/reset flows; it is not a
calibration command. The stock reset watchdog instead hardware-resets the F103
after more than 30 seconds without any valid F103 frame.

## `SLEP` display policy

`SLEP` takes one field pair, `mode <value>`:

| Value | Behavior |
| --- | --- |
| `on` | Fixed brightness 50; the light sensor cannot blank the display |
| `dim` | Automatic brightness down to level 2; never blanks |
| `sleep` | Automatic brightness and full blanking below raw light 66 |

Examples:

```text
*SLEP00000008\0mode\0on\0#
*SLEP00000009\0mode\0dim\0#
*SLEP0000000B\0mode\0sleep\0#
```

The setting is persisted by the F103. Rewair exposes it as
`settings.sleep_mode` and sends a new frame only after an explicit web/API
selection; it is not a periodic keepalive or part of the boot handshake. See
[Stock Firmware Analysis](Stock-Firmware-Analysis#ambient-light-display-policy-slep)
for the exact thresholds, persistence evidence, and stock F411 sender path.

## Additional observed vocabulary

The stock firmware contains more tokens than Rewair currently needs. Their
names and likely roles are retained here without claiming complete semantics:

- Display and interaction: `NOTI`, `SUND`, `KNCK`, `ALRM`, `TUTO`,
  `MESG`, `LEDS`
- Identity and status: `VERS`, `SCCD`, `DVID`, `MACA`, `SSID`, `WVER`, `SVER`,
  `WLOG`, `WSTA`
- Update and control: `HASH`, `UPGR`, `DOWN`, `FNOW`, `FDEF`, `DEBG`, `BOOT`
- Test lifecycle: `TEND`

Some tokens may be bidirectional request/response pairs. Direction and payload
meaning should be treated as unknown until observed on the wire or confirmed
in the F103 firmware.

## Confirmed display experiments

- `DISP mode clock` shows the clock.
- `DISP mode default` blanked the display on the tested unit.
- `MESG message hello timeout 5` uses `message` and `timeout` field names.
- `LEDS color white blink 0` produces a steady white LED.
- `SCOR` requires the empty `index` and `sensor` separators used by the bridge.

## Open questions

- Whether the F103 strictly requires `NETW` and `TINF` before starting `SENS`,
  or the stock F411 sends them defensively as display/runtime context.
- Whether `DOWN` refers to network state, firmware download state, or both.
- Which unimplemented tokens are required to clear any F103-side error state.
