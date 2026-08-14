# Stock Firmware Analysis

This page records static-analysis results from the stock sensor-board STM32F103
and EMW3165 STM32F411 images recovered from the unit used to develop Rewair.
Function addresses below are Thumb addresses with the low bit cleared. Unless a
bench observation is called out explicitly, the findings come from firmware
control flow and data references rather than guessed command names.

## Firmware provenance

| Image | SHA-256 |
| --- | --- |
| `stm32f103ve_flash.bin` | `1695a9810d61544e7d41faf386da1bba205f0b4dfa6638e4a84826a4a18eb604` |
| `emw3165_stm32f411_internal_flash.bin` | `0b33f9920d03a1410fbf7b66b82fc169fdb92b8239952076b699ea6183a1d284` |

The F411 registration payload identifies this firmware as device type `awair`,
not `awair-element`. Results for this F103/GP2Y1023 design should therefore not
be generalized to Element firmware or its Honeywell laser PM sensor.

## GP2Y1023 PM acquisition on the F103

The Sharp GP2Y1023AU0F performs its own optical measurement, temperature
correction, and averaging. The F103 does not drive or calibrate the optical
front end; it measures the module's PWM output on `PB0`.

1. `0x08016966` configures the capture timer with prescaler 71. With the 72 MHz
   timer clock, each counter tick is one microsecond.
2. The edge handler at `0x080168f0` resets the counter on one PWM edge and reads
   it on the other. The latest width is stored at `0x20007320`.
3. `0x080168ce` applies this integer conversion:

   ```c
   pulse_us = clamp(pulse_us, 1400, 4900);
   pm = ((pulse_us - 1400) * 250) / 3500;
   ```

   This is equivalent to `floor((pulse_us - 1400) / 14)`, clamped to
   `0...250`. The 1,400, 4,900, and 250 values are instruction immediates; no
   offset, gain, baseline, or scale factor is loaded from persistent storage.
   The F103's 250 ceiling explains why this device clips before the
   GP2Y1023's wider published range.
4. `0x08013410` samples the converted value approximately once per second and
   retains the maximum in a ten-loop window. `0x08013468` builds a `SENS`
   report approximately every ten seconds and clears the window peak.
5. During roughly the first 120 seconds of F103 uptime, the decay branch is
   bypassed and the current window peak is reported. Afterwards the reported
   value is:

   ```text
   max(current_window_peak, floor(previous_report * 0.707106781))
   ```

   Consequently a transient can remain visible for several reports. With no
   new peak, 83 decays approximately as `83, 58, 41, 28, 19, 13, 9`.

The `SENS` formatter at `0x080099dc` emits processed fields `temp`, `humid`,
`co2`, `voc`, `dust`, and `light`, followed by `temp_raw`, `humid_raw`,
`co2_raw`, `voc_raw`, and `dust_raw`. `dust_raw` is the last captured PWM width
in microseconds; it is not necessarily the pulse that established the current
ten-second peak. All F103 dust filter state is RAM-only and is cleared by an
F103 reset.

## Stock F411 PM handling

The stock `SENS` handler at `0x08013bac` parses the processed `dust` float just
like the other processed measurements and passes it unchanged to
`0x08015e40`. That function:

- stores dust in a six-entry ring;
- averages the nonzero entries currently present;
- stores the mean in the score state;
- evaluates it against dust breakpoints `0`, `8`, `22`, `37`, and `52`.

The same mean is sent back to the F103 in `SCOR` with `%0.1f` formatting. A
separate cloud formatter computes `ceilf(dust * 10) / 10` for positive dust
values. That operation only quantizes to one decimal place; it does not change
the unit or magnitude. Raw dust is kept separately and is never substituted
for the processed value.

`SCOR` is event-driven: the stock F411 generates it after a complete `SENS`
update. The F103 does not spontaneously generate `SCOR`, and `SCOR` is not a
calibration exchange.

## Calibration audit

Neither stock image contains a callable PM calibration, zero, offset, gain, or
baseline routine.

- The F103 PM curve is fixed in code, and its persistent environment does not
  contain a PM coefficient.
- Generic F103 environment get/set commands exist, but the PM call graph never
  reads an environment key. The recovered redundant environment slots contain
  only ordinary runtime settings such as `TEST`, `DISP`, and `SLEP`.
- `TEST` accepts only a numeric mode. `DEBG` accepts only a string. The factory
  shell's `TRST` resets the temperature sensor, while `CHCK` is a sensor health
  test; neither touches dust acquisition.
- Higher-level F103 `FDEF` handling can invoke general factory defaults and a
  reboot, but it cannot change the hard-coded PM curve.
- The only calibration-reset action found on the F411 is `voc-cal-reset`. It
  changes local VOC state and sends no UART command to the F103.

The complete statically resolved set of commands sent by the stock F411 is:

```text
LEDS MESG KNCK SUND TUTO ALRM NOTI SLEP DISP NETW TEND TIME TINF
SCOR FDEF HASH UPGR
```

There is no PM calibration command hidden behind an unimplemented Rewair
token.

## Ambient-light display policy (`SLEP`)

The UART-facing F103 owns a persistent three-state display policy. Its `SLEP`
parser at `0x08008f7c` accepts the key `mode` and maps the canonical values as
follows:

| UART frame | Stored value | Dark-room behavior |
| --- | ---: | --- |
| `SLEP mode dim` | 0 | Adapts brightness but never blanks |
| `SLEP mode on` | 1 | Fixed brightness 50; never blanks |
| `SLEP mode sleep` | 2 | Adapts brightness and blanks in darkness |

The parser explicitly recognizes `dim` and `on`; any other value selects state
2. The F103's own mode-name table at `0x2000019c` confirms that the canonical
state-2 spelling is `sleep`, not `off`.

The policy routine at `0x08012a9c` reads the raw 16-bit light-sensor value and
uses these thresholds:

| Raw light | `dim` | `sleep` |
| ---: | ---: | ---: |
| 0--65 | Brightness 2, dim flag | Display disabled, brightness 0 |
| 66--358 | Brightness 2, dim flag | Brightness 2, dim flag |
| 359--1310 | Brightness 25 | Brightness 25 |
| 1311 and above | Brightness 50 | Brightness 50 |

There is no hysteresis or debounce. The main loop reapplies the policy roughly
every ten seconds after `NETW net=1` and the first `SCOR`, so a light reading
near 66 can make `sleep` visibly alternate between off and on. The off branch
sends a real display-disable packet; it is not merely a zero-brightness value.

Applying `SLEP` immediately updates the policy and saves the enum in the F103
environment. The recovered flash's newer environment slot stores state 2
(`sleep`), while its preceding slot stores state 0 (`dim`); the factory default
table contains state 1 (`on`). This explains how a display can retain
lux-triggered blanking across replacement or OTA updates of the F411 firmware.

The stock F411 contains one `SLEP` sender: the MQTT handler for
`org/%s/device/awair/%s/command/led/format/json` parses the cloud JSON and
forwards its fields to the F103. It does not send `SLEP` in the `REDY` boot
path. Rewair likewise sends it only after an explicit settings change, avoiding
unnecessary writes to the F103's persistent environment on every boot.

## Boot, reset, and update triggers

| Trigger | Stock behavior |
| --- | --- |
| Normal F411 boot | Releases F103 reset by driving `PB12` high and waits up to about 10 seconds for `REDY`. It does not pulse reset low as part of normal boot. |
| `REDY` from F103 | Stores the sensor version, sends `NETW`, waits 20 ms, then sends `TINF`. No calibration or factory reset occurs. |
| Valid `SENS` | Updates the six-sample state and sends `SCOR`. |
| More than 30 seconds without any valid F103 frame | Pulses `PB12` low for 10 ms, releases it, and waits up to 10 seconds for `REDY`. If recovery fails, the F411 waits another 3 seconds and resets itself. |
| `FDEF` | Sent only after a roughly four-second startup factory-reset-button hold, a cloud/MQTT factory-reset request, or an F103-initiated factory-default exchange. It is not periodic. |
| Sensor OTA | `HASH` and `UPGR` are sent only when a new sensor image has actually been selected. The OTA manager checks hourly, but the check itself sends neither command. |
| `TEST`, `BTST`, or `RUNN` | Updates manufacturing/test state only; no PM command or sensor-reset pulse is issued. |

Useful F411 entry points are `0x0801382c` for sensor initialization,
`0x08013768` for `REDY`, `0x08012f98` for the receive/watchdog task,
`0x080138f0` for score/`SCOR` formatting, `0x08013ee4` for inbound `FDEF`, and
`0x08013578` for sensor-image transfer.

`TIME` is also refreshed by the network-time event and an hourly synchronization
state machine. `TINF` is resent when timezone configuration changes. Neither
path alters sensor calibration.

## Hardware cross-check and bench observation

The exposed potentiometer inside the GP2Y1023 is the factory sensitivity
adjustment. Sharp warns not to move it and also tells designers to allow for
50% infrared-LED output degradation after five years of long continuous
operation. That figure is a design allowance and should not be extrapolated
linearly. Ordinary emitter fade should reduce optical sensitivity and bias
readings low, although analog gain, offset, stray light, contamination, and the
trimmer can move the baseline in either direction. The module also has a
failure mode in which `Vo` remains continuously high. Because the F103 updates
`dust_raw` only on PWM edges and has no dust-edge timeout, that failure could
leave a stale last measurement in RAM.

On the approximately ten-year-old bench unit, the unadjusted baseline was
about 80--90 µg/m³ while a nearby Awair Element reported about 10 µg/m³. Both
responded concurrently to an introduced particulate source, ruling out a
continuously-high GP2Y1023 output. Moving the factory trimmer approximately
5/8 turn counterclockwise in five steps brought the idle readings into the same
range while preserving a response to particulates. This is evidence of an
analog sensitivity/baseline problem. It is not a calibrated recovery, and
absolute readings from the aged sensor should not be treated as trustworthy.

References:

- [Sharp GP2Y1023AU0F specification](https://www.socle-tech.com/doc/IC%20Channel%20Product/SHARP_GP2Y1023AU0F.pdf)
- [Sharp dust/PM sensor lineup](https://global.sharp/products/device/lineup/selection/opto/dust/index.html)
- [Awair Element sensor specifications](https://support.getawair.com/hc/en-us/articles/360060843933-Technical-Accuracy-of-Awair-Element-Sensors)
- [Kelleher et al., field evaluation of low-cost PM sensors](https://amt.copernicus.org/articles/11/1087/2018/amt-11-1087-2018.html)
