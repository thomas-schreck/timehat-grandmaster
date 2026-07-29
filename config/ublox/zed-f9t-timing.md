# u-blox ZED-F9T timing configuration

The ZED-F9T is configured with `ubxtool` (from `gpsd-clients`), which
talks through gpsd. Configuration is stored in layers — write to **Flash**
(layer bit 4) so it survives reboots; the bitmask `7` = RAM+BBR+Flash.

```sh
# Read a key:        ubxtool -g <KEY>
# Read from a layer: ubxtool -g <KEY>,<layer>     # 0=RAM 1=BBR 2=Flash
# Write a key:       ubxtool -z <KEY>,<VAL>,<layers>   # layers bitmask
```

## Time-pulse 1 (TP1 → the 1 PPS feeding the i226)

These are the settings this build uses. TP1 produces a 1 Hz pulse, on the
**UTC** time grid, **only when GNSS-locked**, aligned to the top of
second:

| Key | Value | Meaning |
|---|---|---|
| `CFG-TP-TP1_ENA` | 1 | TP1 enabled |
| `CFG-TP-SYNC_GNSS_TP1` | 1 | sync pulse to GNSS time |
| `CFG-TP-USE_LOCKED_TP1` | 1 | use the LOCK values once GNSS-locked |
| `CFG-TP-ALIGN_TO_TOW_TP1` | 1 | align to top of second |
| `CFG-TP-POL_TP1` | 1 | rising edge at the second |
| `CFG-TP-TIMEGRID_TP1` | 0 | 0 = UTC time grid |
| `CFG-TP-PERIOD_LOCK_TP1` | 1000000 | 1 000 000 µs = 1 s period (locked) |
| `CFG-TP-LEN_LOCK_TP1` | 10000 | 10 000 µs = **10 ms pulse width** (locked) |
| `CFG-TP-FREQ_LOCK_TP1` | 1 | period expressed as frequency (1 Hz) |

> The **10 ms pulse width** matters twice.
>
> 1. ts2phc needs it in `--ts2phc.pulsewidth` (10 000 µs = **10000000 ns**)
>    to tell the two captured edges apart and discard the wrong one.
> 2. If your kernel timestamps the **late** edge, `chrony.conf` has to
>    compensate it with `offset 0.010`. Which edge you get is kernel-
>    dependent — check `ppstest /dev/pps0` instead of assuming.
>
> Note that `CFG-TP-POL_TP1 = 1` puts the **rising** edge on the second, so
> the late edge is the falling one. See docs/kernel-notes.md.

Query the whole time-pulse group at once:

```sh
ubxtool -g CFG-TP
```

Example writes (only if your module isn't already set this way):

```sh
ubxtool -z CFG-TP-TIMEGRID_TP1,0,7      # UTC grid
ubxtool -z CFG-TP-ALIGN_TO_TOW_TP1,1,7  # align to top of second
ubxtool -z CFG-TP-LEN_LOCK_TP1,10000,7  # 10 ms pulse width
```

## Antenna cable delay

See [../../docs/calibration.md](../../docs/calibration.md). In short:

```sh
ubxtool -g CFG-TP-ANT_CABLEDELAY            # read (default 50 ns)
ubxtool -z CFG-TP-ANT_CABLEDELAY,13,7       # set 13 ns (2.5 m RG-174)
```

## Useful diagnostics

```sh
ubxtool -p MON-VER     # module model + firmware (e.g. ZED-F9T-20B, TIM 2.25)
ubxtool -p MON-RF      # antenna status, jamming indicator, AGC
ubxtool -p NAV-SAT     # per-satellite C/N0 and use flags
ubxtool -p NAV-TIMEUTC # current UTC time solution
```

`MON-RF` `antStatus` values: 0=init, 1=unknown, 2=OK, 3=short, 4=open.
On boards without an antenna-supervisor circuit you'll see `1 (unknown)`
even with a perfectly good antenna — judge antenna health by C/N0 (50+
dB-Hz is excellent) and a stable 3D fix instead.
