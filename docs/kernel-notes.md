# Kernel notes — read before you upgrade

**TL;DR: newer kernels (6.18+) break the i226 PPS capture this whole
build depends on. Pin a known-good kernel and keep a fallback image.**

## The regression

On Linux **6.18**, ts2phc fails at start with:

```
PTP_EXTTS_REQUEST2 failed: Operation not supported
```

The GNSS PPS capture dies, and because on this hardware `/dev/pps0` is
**backed by the i226 PHC** (not a GPIO PPS), chrony loses its PPS
reference *too* and drops to Stratum 2. The whole grandmaster degrades at
once.

### Why

Linux 6.18 added strict validation of external-timestamp (EXTTS) ioctl
flags via a new `.supported_extts_flags` field in `ptp_clock_info`
(moving flag-checking from each driver into the PTP core). The Intel i226
can only do **both-edge** EXTTS in hardware, but ts2phc (and the
`/dev/pps0` capture) request **rising-edge only** with `PTP_STRICT_FLAGS`.

- **Pre-6.18:** the driver silently accepted the rising-only request → it
  worked.
- **6.18+:** the core correctly rejects rising-only-with-strict-flags →
  `-EOPNOTSUPP`.

This is a known issue on i226 timing servers in general, not specific to
this board. See
[geerlingguy/time-pi#15](https://github.com/geerlingguy/time-pi/issues/15).

## Confirming the diagnosis on your box

```sh
# pps0 backed by the PHC (name "ptp0") rather than a GPIO source:
cat /sys/class/pps/pps0/name        # -> ptp0

# on a broken kernel, ts2phc will log the EXTTS error:
journalctl -u ts2phc | grep EXTTS
```

## What to do

### Recommended: pin a known-good kernel

Stay on a kernel where i226 EXTTS works (this build runs Raspberry Pi OS
kernel **6.12.x**). On Debian/RPi:

```sh
sudo apt-mark hold linux-image-rpi-2712 linux-headers-rpi-2712 linux-libc-dev
```

**Keep a fallback kernel image** before any kernel change so you can roll
back if a boot goes wrong:

```sh
sudo cp -a /boot/firmware/kernel_2712.img /boot/firmware/kernel_2712.img.bak
```

Also disable auto-reboot from unattended-upgrades on a time server — you
want to choose when this box reboots.

### Re-probe on each kernel bump

When a new point release appears, test it deliberately (keep the
fallback): boot it, then

```sh
systemctl status ts2phc          # must be active, servo locked
chronyc tracking                 # RefID must be PPS, Stratum 1
```

If you see the EXTTS error, roll back to the fallback image and re-hold.

### The other options (and why they're worse)

1. **ts2phc both-edge workaround** — request both edges:
   `--ts2phc.extts_polarity both --ts2phc.pulsewidth 1000000`. Upstream
   reports the i226 still *skips EXTTS interrupts over time* with this, and
   the `/dev/pps0` path (now double-pulsing) needs re-validation. Not
   trustworthy for a reference clock without testing.
2. **Patched igc DKMS** — the Time Appliances Project ships an
   `intel-igc-ppsfix` DKMS module (GPIO-level rising-edge filter). As of
   2026 the published packages only go up to RPi kernel **6.12.62** —
   there is **no 6.18 build** — so for 6.18 you'd have to port the patch to
   the new igc API yourself. Watch
   <https://github.com/Time-Appliances-Project/TimeHAT>.
3. **Wait for a fixed upstream kernel** that advertises the i226's EXTTS
   flags correctly, then re-test. Lowest effort, lowest risk.

## Device tree

The i226 PHC only appears as `/dev/ptp0` because of this overlay in
`/boot/firmware/config.txt`:

```
dtoverlay=pciex1-compat-pi5,mmio-hi
```

If `/dev/ptp0` is missing after a firmware/DT change, check this line
first. On a time server, consider not auto-updating `raspi-firmware`
either, so the device tree stays stable.
