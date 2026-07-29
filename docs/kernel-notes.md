# Kernel notes — read before you upgrade

**TL;DR: kernel 6.18 works. The fix is one ts2phc option, not a pinned
kernel.** Ask the i226 for *both* PPS edges and let ts2phc discard the one
it doesn't want. If you are coming from a 6.12-era setup, read the
[10 ms section](#the-10-ms-offset-is-kernel-dependent) — it is the part
that will silently give you a wrong clock if you skip it.

Earlier versions of this document recommended pinning 6.12 and called the
both-edge option untrustworthy. That advice was wrong; this page has been
rewritten after actually testing it. See
[Why this and not the alternatives](#why-this-and-not-the-alternatives).

## The symptom

On Linux **6.18**, ts2phc fails at start with:

```
ts2phc[…]: PTP_EXTTS_REQUEST2 failed: Operation not supported
ts2phc[…]: failed to initialize PPS sinks
```

The service then restart-loops. Because on this hardware `/dev/pps0` is
**backed by the i226 PHC** (not a GPIO PPS), chrony loses its PPS
reference too and drops to Stratum 2. The whole grandmaster degrades at
once.

## What actually happens

The request ts2phc makes by default is one this hardware can never
satisfy. Verified in the sources rather than assumed:

1. **linuxptp** (`ts2phc_pps_sink.c`) sends
   `extts.flags = polarity | PTP_ENABLE_FEATURE`. It does **not** set
   `PTP_STRICT_FLAGS` itself, and it has no fallback to the older ioctl.
   The default polarity is `PTP_RISING_EDGE` (`config.c`, unchanged from
   linuxptp 4.2 through master).
2. **The PTP core** adds the strict flag for the v2 ioctl:
   `PTP_EXTTS_REQUEST2` → `req.extts.flags |= PTP_STRICT_FLAGS`. This code
   is **identical in 6.12 and 6.18** (`drivers/ptp/ptp_chardev.c`).
3. **The igc driver** rejects exactly that combination:

   ```c
   /* Reject requests failing to enable both edges. */
   if ((rq->extts.flags & PTP_STRICT_FLAGS) &&
       (rq->extts.flags & PTP_ENABLE_FEATURE) &&
       (rq->extts.flags & PTP_EXTTS_EDGES) != PTP_EXTTS_EDGES)
           return -EOPNOTSUPP;
   ```

   This block is **also identical in both trees** — the i226 can only do
   both-edge EXTTS in hardware, so a rising-only request is refused.

So the popular explanation ("6.18 added strict validation, older drivers
silently accepted rising-only") does not hold up: the rejection is not new,
and 6.18's igc even advertises `PTP_RISING_EDGE` in its
`supported_extts_flags`. What is true is narrower — **older point releases
had not received that check yet**. A box on 6.12.75 runs the default
rising-only request happily; today's `rpi-6.12.y` HEAD contains the same
rejection.

> **Therefore pinning 6.12 is not a durable escape.** The next 6.12 point
> release can break the identical way. Fix the request instead.

## The fix

Ask for both edges and tell ts2phc how wide the pulse is, so it can
discard the edge it doesn't want:

```
--ts2phc.extts_polarity both --ts2phc.pulsewidth 10000000
```

Shipped as
[`config/systemd/ts2phc.service.d/30-both-edge.conf`](../config/systemd/ts2phc.service.d/30-both-edge.conf).

**The pulse width must match your receiver.** On this build the ZED-F9T
runs `CFG-TP-LEN_LOCK_TP1 = 10000 µs`, i.e. **10 ms = 10000000 ns**. Do not
copy a 1 ms value from elsewhere (older revisions of this document had
`1000000`, which is wrong for this hardware): with a wrong width ts2phc
discards the wrong edge and your clock is off by the pulse width, while
every local metric still looks perfect.

## The 10 ms offset is kernel-dependent

This is the part that bites. `CFG-TP-POL_TP1 = 1` puts the **rising** edge
on the top of the second, and the pulse stays high for 10 ms. Which edge
ends up in `/dev/pps0` is decided by the kernel driver — and it changed:

| Kernel | `ppstest /dev/pps0` assert | chrony needs `offset 0.010` |
|---|---|---|
| 6.12.75 | `x.009999…` (late edge) | **yes** — without it you are 10 ms off |
| 6.18.34 | `x.000000089` (on the second) | **no** — with it you are 10 ms off |

Measured on the same box, same receiver, same cabling, **same ts2phc
config** — only the kernel differed. So treat the offset as a per-kernel
calibration, never as a constant:

```sh
sudo ppstest /dev/pps0     # assert ~x.0099  -> keep offset 0.010
                           # assert ~x.0000  -> remove it
```

**Always confirm against something outside the box.** With the stale
offset in place, `chronyc tracking` reported a perfectly healthy
`Stratum 1, PPS -43 ns` while three independent NTS servers agreed the
clock was ~9.7 ms slow (ptbtime1 `+9641 µs`, stable over minutes) and a
throwaway `chronyd -Q` said `System clock wrong by -0.011239 seconds`.
A 10 ms error is invisible from the inside. `chronyc sourcestats` on your
NTS servers is the check that catches it.

## Migrating an existing 6.12 box

Do it in two stages so a config change and a kernel change never fail
together.

**Stage 1 — on the kernel you already trust.** Install the drop-in,
`systemctl daemon-reload`, restart ts2phc. Nothing should change: the
service stays up, `ppstest` keeps showing the same edge, chrony keeps its
offset. This proves the option itself is harmless.

**Stage 2 — the kernel.** Back up the boot files, install the new kernel,
reboot, then check `journalctl -u ts2phc` for the EXTTS error, `ppstest`
for the edge, and your NTS servers for the absolute time. Adjust or drop
`offset 0.010` per the table above.

### Back up the initramfs too

```sh
sudo cp -a /boot/firmware/kernel_2712.img \
           /boot/firmware/kernel_2712.img.bak
sudo cp -a /boot/firmware/initramfs_2712 \
           /boot/firmware/initramfs_2712.bak
```

`initramfs_2712` is **not** versioned — installing a kernel overwrites it.
Restoring only `kernel_2712.img` leaves the old kernel with the new
initramfs, which will not find its modules. Earlier revisions of this
document only backed up the kernel image; that rollback is incomplete.

The old kernel's package and `/lib/modules` tree stay installed alongside
the new one, so don't run `apt autoremove` while you are testing.

### Rolling back — three steps, not two

```sh
sudo cp -a /boot/firmware/kernel_2712.img.bak /boot/firmware/kernel_2712.img
sudo cp -a /boot/firmware/initramfs_2712.bak  /boot/firmware/initramfs_2712
# and re-add "offset 0.010" to the PPS refclock in /etc/chrony/chrony.conf
sudo systemctl reboot
```

Forgetting the third step leaves the fleet 10 ms off in the other
direction.

## Why this and not the alternatives

### Not "pin a known-good kernel"

It looks like the safe choice and mostly isn't. The rejection has already
landed in the 6.12 branch, so a pinned box is one point release away from
the same failure — and meanwhile it sits on a frozen kernel while the rest
of the system keeps updating. Security patches for a time server that is
reachable on your LAN are worth more than the illusion of stability.
Re-probing "on every bump" also means a reboot of your grandmaster every
few weeks, each one a chance to discover the breakage at an inconvenient
moment.

### Not the patched igc driver (`intel-igc-ppsfix`)

The Time Appliances Project ships a DKMS module that filters the edge
**inside the driver** (rising-edge EXTTS filter plus a target-time 1PPS
mode). It is a genuinely cleaner mechanism than filtering in userspace —
no doubled event rate, no dependency on the configured pulse width — and
it is worth understanding what it is for: it predates this whole 6.18
story. Its packages target kernels **6.6 and 6.12**, and it exists to
solve the *older* problem, namely that the stock driver hands up the wrong
edge and you have to compensate 10 ms somewhere. In other words, the patch
and the `offset 0.010` hack in this repo were two answers to the same
question.

Reasons not to use it here:

- **No 6.18 build.** The published archives stop at RPi kernel 6.12.62.
  You would have to port the patch to the current igc API yourself.
- **The upstream is dormant.** One commit (April 2026), no releases, no
  tags. `geerlingguy/time-pi#15` reports the module failing to build on
  newer kernels.
- **DKMS on a time server.** Every kernel update becomes a build that can
  fail at exactly the wrong moment, on the one box whose job is to be
  boringly available.

The userspace option needs no out-of-tree code, survives kernel updates,
and — measured over 19 hours on 6.18.34 — held the servo in state `s2`
without a single excursion, worst offset **13 ns**, zero service restarts.

### The residual risk, stated plainly

`geerlingguy/time-pi#15` reports that the i226 can *skip EXTTS interrupts
over time* even with both-edge capture. We did not reproduce that in a
19-hour run, but that is one box and one day. Watch for it: the symptom is
ts2phc losing servo state `s2` and PPS offsets growing. If you run the
Prometheus stack in [monitoring/](../monitoring/), the ts2phc and chrony
rules already cover it.

The other honest caveat: we verified the *effect* of the kernel change
(the delivered edge moved) rather than pinpointing the upstream commit
responsible.

## Auto-reboot: what this repo ships vs. what we run

This repo ships [`config/apt/99-no-autoreboot.conf`](../config/apt/99-no-autoreboot.conf),
which keeps unattended-upgrades from rebooting the box, and the setup steps
tell you to install it. **That is still the right default, and it is not what
the reference box does anymore.** Since 2026-07-29 it reboots itself at 04:30
when a kernel update requires it. Rather than leave that divergence
undocumented, here is the reasoning — and the precondition.

**Why a time server usually must not auto-reboot.** A kernel change can move
the PPS edge that reaches `/dev/pps0` (that is the whole point of the section
above). Afterwards the box serves time that is off by the pulse width — 10 ms
here — while every local metric looks perfect: chrony reports `Stratum 1` with
a sub-microsecond offset, ts2phc sits in servo state `s2`, the PPS source is
selected. An unattended reboot can therefore turn a healthy grandmaster into a
confidently wrong one, and nothing on the box notices.

**What makes it safe to allow anyway.** Exactly one thing: monitoring that
compares the clock against sources *outside* the box. On the reference box that
is a Prometheus rule which fires when **two independent NTS servers**
simultaneously disagree by more than 3 ms for 15 minutes. Two, because a single
server's network path is noisy. It is paired with an inhibition on sustained
WAN saturation, because a busy uplink skews NTP offset measurements by
milliseconds all by itself — we measured 3–18 ms of apparent error during two
multi-hour uploads while the local chain was provably clean.

So the decision rule is:

- **You monitor absolute time against ≥ 2 external servers** → letting the box
  reboot itself is defensible. A broken kernel then costs you one alert and a
  rollback, not a silent month.
- **You don't** → keep `99-no-autoreboot.conf` and choose your reboots. Install
  the updates, hold the reboot, and re-check `ppstest /dev/pps0` afterwards.

Either way, keep a fallback kernel image *and its initramfs* (see above) and
know your rollback before you need it.

## Confirming the diagnosis on your box

```sh
# pps0 backed by the PHC (name "ptp0") rather than a GPIO source:
cat /sys/class/pps/pps0/name        # -> ptp0

# on a broken kernel, ts2phc will log the EXTTS error:
journalctl -u ts2phc | grep EXTTS

# which edge are we getting?
sudo ppstest /dev/pps0

# is the servo actually locked, and how far does it wander?
journalctl -u ts2phc | grep -c 's[01] freq'   # 0 = never left s2
```

## No GPIO PPS fallback on this board

Worth knowing before you plan around it: both PPS devices here are
PHC-backed (`/sys/class/pps/pps0/name` → `ptp0`, `pps1` → `ptp1`, the
onboard-Ethernet PTP timer, which never pulses). There is no GPIO PPS
node, so chrony cannot be given a NIC-independent reference without
establishing from the schematic that TP1 is also wired to a Pi GPIO. The
`pps-gpio` and `pps-rp1` overlays are present should that turn out to be
the case.

## Device tree

The i226 PHC only appears as `/dev/ptp0` because of this overlay in
`/boot/firmware/config.txt`:

```
dtoverlay=pciex1-compat-pi5,mmio-hi
```

If `/dev/ptp0` is missing after a firmware/DT change, check this line
first. On a time server, consider not auto-updating `raspi-firmware`
either, so the device tree stays stable.
