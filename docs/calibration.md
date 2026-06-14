# Antenna cable-delay calibration

GNSS timing accuracy depends on knowing how long the satellite signal
takes to travel from the **antenna phase centre** to the receiver. That
delay has two parts:

1. **Cable propagation** — the coax between antenna and receiver.
2. **Active-antenna group delay** — the LNA + SAW filters inside an active
   antenna add a few nanoseconds. This is usually *not* published.

The u-blox ZED-F9T compensates for this with a single setting,
`CFG-TP-ANT_CABLEDELAY` (nanoseconds), which advances the time pulse so it
lands on the true second *at the antenna*, not at the receiver.

## The default is probably wrong for you

Out of the box `ANT_CABLEDELAY = 50 ns`, which roughly corresponds to
**~10–12 m of typical coax**. If your antenna lead is much shorter, 50 ns
*over-compensates* and your pulse is a few tens of ns early.

> At LAN scale a few tens of ns is negligible (network asymmetry dwarfs
> it). Calibrate this only if you care about absolute accuracy — but it's
> easy and correct, so why not.

## Computing the cable delay

```
delay_ns = cable_length_m / (velocity_factor × c) × 1e9
```

with `c = 299 792 458 m/s`. Common coax velocity factors:

| Coax | Velocity factor | ns per metre |
|---|---|---|
| RG-174 | ~0.66 | ~5.05 |
| RG-58  | ~0.66 | ~5.05 |
| RG-58 (foam) | ~0.79 | ~4.22 |
| LMR-240 | ~0.84 | ~3.97 |

### Worked example (this build)

ArduSimple "Budget Survey" antenna: **2.5 m** lead, assume RG-174
(VF 0.66):

```
2.5 / (0.66 × 299 792 458) × 1e9  ≈  12.6 ns  →  set 13 ns
```

We set the **cable-only** value (13 ns) and omit the unpublished LNA
group delay — a small residual that's irrelevant on a LAN. If your
antenna's datasheet gives a total group delay, add it.

## Setting it with ubxtool

`ubxtool` (from `gpsd-clients`) talks through gpsd. Layers are a bitmask:
`1=RAM, 2=BBR, 4=Flash`; use **7** to write all three so it survives
reboots.

```sh
# Read current value
ubxtool -g CFG-TP-ANT_CABLEDELAY

# Write 13 ns to RAM + battery-backed RAM + Flash (persistent)
ubxtool -z CFG-TP-ANT_CABLEDELAY,13,7

# Verify it stuck (read RAM then Flash)
ubxtool -g CFG-TP-ANT_CABLEDELAY,0    # layer 0 = RAM
ubxtool -g CFG-TP-ANT_CABLEDELAY,2    # layer 2 = Flash
```

Expect a `UBX-ACK-ACK` to the VALSET and the value read back from both
layers.

## After changing it

The change shifts the time pulse by a few tens of ns; chrony re-converges
within a minute or two. Confirm with:

```sh
chronyc tracking            # Stratum 1, offset back to sub-µs
chronyc sources -v          # "#* PPS" still selected, ±tens of ns
```

To revert to the factory default:

```sh
ubxtool -z CFG-TP-ANT_CABLEDELAY,50,7
```
