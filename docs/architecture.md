# Architecture

This document explains *why* the pieces are arranged the way they are.

## The two clocks

A GNSS-disciplined PTP grandmaster has **two clocks that both need to be
locked to GPS**, and it's important to keep them separate in your head:

1. **The system (CPU) clock** — what `clock_gettime()`, `date`, NTP and
   NTS read. Disciplined by **chrony**.
2. **The NIC's PTP Hardware Clock (PHC)**, `/dev/ptp0` on the i226 — what
   PTP packets are timestamped against. Disciplined by **ts2phc** and
   announced to the network by **ptp4l**.

They are disciplined from the **same physical GNSS 1 PPS pulse**, but by
different daemons, because they serve different consumers.

## Roles of each daemon

| Daemon | Locks | From | Serves |
|---|---|---|---|
| `gpsd` | — | ZED-F9T NMEA on `/dev/ttyAMA0` | a coarse time + the chrony SOCK |
| `chrony` | system clock | `/dev/pps0` (PPS) + NMEA anchor | NTP / NTS to the LAN |
| `ts2phc` | `/dev/ptp0` (PHC) | PPS on the i226 pin (EXTTS) + system clock time-of-day | the PHC for ptp4l |
| `ptp4l` | — | `/dev/ptp0` | PTPv2 grandmaster on `eth1` |
| `time-stack-collector` | — | ts2phc servo state, chrony leap status | the clockClass ptp4l announces (+ metrics) |

`ts2phc -s generic` takes the time of day for each pulse from the **system
clock**, i.e. from what chrony has already locked to GPS. No NMEA feed is
involved. (Earlier versions of this repo shipped a gpspipe/socat PTY bridge
for ts2phc; with `-s generic` it was never read, and it has been removed.)

### Why chrony uses three refclocks

```
refclock PPS  /dev/pps0  lock GPS prefer refid PPS   # + "offset 0.010" on some kernels
refclock SOCK /var/run/chrony.ttyAMA0.sock refid GPS precision 1e-1 noselect
refclock PHC  /dev/ptp0  poll 0 dpoll -5 tai noselect
```

- **PPS** is the real reference: sub-microsecond, `prefer`red. But a bare
  PPS pulse only tells you the *fraction* of a second — it can't tell a
  10:00:00 pulse from a 10:00:01 pulse.
- **SOCK** (gpsd's NMEA) is `noselect` — far too coarse (~100 ms) to
  discipline anything — but `lock GPS` on the PPS line uses it as the
  **seconds anchor**: chrony takes the integer second from NMEA and the
  fraction from PPS.
- **PHC** is `noselect` too; it's only there so `chronyc sources` can show
  you how the PTP clock is doing. It does **not** discipline the system
  clock (ts2phc owns the PHC).

### The 10 ms question: `offset 0.010` is kernel-dependent

The ZED-F9T time pulse (`CFG-TP-LEN_LOCK_TP1`) is **10 ms wide** with the
**rising** edge on the top of the second (`CFG-TP-POL_TP1 = 1`). Which of
the two edges ends up timestamped in `/dev/pps0` is decided by the **igc
driver**, not by the receiver or the HAT — and it has changed between
kernels:

| Kernel | `ppstest /dev/pps0` assert | `offset 0.010` |
|---|---|---|
| 6.12.75 | `x.009999…` — the late edge | **required** |
| 6.18.34 | `x.000000089` — on the second | **must be absent** |

Both measured on the same box with the same receiver, cabling and ts2phc
configuration. So treat this as a per-kernel calibration: run
`ppstest /dev/pps0`, and add the offset only if the assert lands ~10 ms
after the second.

**Verify from outside the box.** With a stale offset, everything local
looks perfect — `chronyc tracking` said `Stratum 1, PPS -43 ns` while the
clock was ~9.7 ms slow. Only the three independent NTS servers exposed it
(`chronyc sourcestats`: ptbtime1 `+9641 µs`, stable). A 10 ms error cannot
be seen from the PPS numbers, because the PPS *is* the thing that's
shifted. Full story in [kernel-notes.md](kernel-notes.md).

## ptp4l: a clock class that tells the truth

The clockClass a grandmaster announces is what PTP clients and BMCA use to
decide whether to trust it. Announcing a static `clockClass 6` ("locked to
a primary reference") is easy and wrong: right after a boot ts2phc reports
servo state `s2` within ~2 s while the PHC offset is still several
microseconds, and on the reference box a PHC once ran away to −859 µs while
the configuration kept claiming class 6.

So the class follows the actual state of the PHC:

| State | clockClass | clockAccuracy | time/frequencyTraceable |
|---|---|---|---|
| ptp4l just started, never locked | **248** (default) | 0xFE (unknown) | 0 / 0 |
| ts2phc `s2`, servo line < 75 s old, \|offset\| ≤ 100 ns | **6** (locked to GPS) | 0x21 (≤ 100 ns) | 1 / 1 |
| was locked since ptp4l started, lock lost < 15 min ago | **7** (holdover) | 0xFE (unknown) | 1 / 1 |
| no lock for 15 min | **248** | 0xFE | 0 / 0 |

How it is wired:

- `ptp4l.conf` starts with `clockClass 248` / `clockAccuracy 0xFE`.
- `ptp4l.service` starts after `ts2phc.service`; its `ExecStartPost` writes
  the rest of the grandmaster dataset (UTC offset 37, PTP timescale, time
  source GPS) with that same class 248. It is prefixed with `-`, so a pmc
  hiccup never fails the unit — the config file already starts at 248.
- [`monitoring/time-stack-collector`](../monitoring/time-stack-collector)
  runs every 30 s, reads the latest ts2phc servo line and sets the class
  with `pmc SET GRANDMASTER_SETTINGS_NP` when it differs. Every change is
  logged (`journalctl -t time-stack-collector`) and exported as
  `ptp4l_clock_class`.

Details that matter:

- **Hysteresis.** Class 6 is entered only at |offset| ≤ 100 ns (matching
  clockAccuracy 0x21) and kept up to 1000 ns, so a single noisy sample does
  not flap the class.
- **Holdover is short on purpose.** Without a GNSS lock the ZED-F9T emits
  no pulse at all, and the PHC free-runs on the i226 crystal with unknown
  drift. Holdover therefore announces accuracy *unknown* and gives up after
  15 minutes.
- **Holdover is tied to the ptp4l process.** The last lock is remembered as
  `<ptp4l PID> <epoch>` in `/run`; a restarted ptp4l starts at 248 again
  instead of inheriting an old lock.
- **Leap second flags** (`leap61`/`leap59`) are copied from chrony's
  `Leap status`.
- `currentUtcOffset 37` = TAI−UTC (PTP runs on TAI). ts2phc seeds the PHC
  with `phc_ctl eth1 "set;" adj 37` for the same reason. `timeSource 0x20`
  = GPS.

On the reference box a reboot looks like this: ptp4l starts at 248, ts2phc
reaches `s2`, and about 30 s later the collector announces class 6.

## ts2phc must wait for chrony

`ts2phc` takes the *time of day* for the PHC from the system clock. If it
runs before chrony has stepped the system clock, a stale boot-time clock
gets baked into the PHC and everything locks to the wrong second. The
`ts2phc.service.d/10-wait-chrony.conf` drop-in therefore:

1. orders `After=chrony.service`, and
2. **polls `chronyc tracking` until chronyd actually answers** (bounded
   60 s) before calling `chronyc waitsync`.

Step 2 matters because systemd "active" for chronyd does **not** mean its
command socket is ready yet — without the poll you get
`506 Cannot talk to daemon` and 1–3 fail-restarts at every boot.

## Dual-NIC on one subnet + ARP isolation

This build puts **both** NICs on the same `/24`:

- `eth0` (Pi onboard) — management/SSH, and the *acquisition* path to the
  upstream NTS servers (`bindacqaddress`).
- `eth1` (i226 on the TimeHAT) — serves NTP/PTP and does hardware
  timestamping (`bindaddress`).

Two NICs on one subnet causes ARP flux (the kernel may answer ARP for
either IP out of either NIC). Fix with `arp_ignore`/`arp_announce` so each
NIC only answers for and announces its own address:

```
# /etc/sysctl.d/99-arp-isolation.conf
net.ipv4.conf.all.arp_ignore = 1
net.ipv4.conf.all.arp_announce = 2
```

> **Simpler alternative:** if you don't need the i226's hardware
> timestamping on a separate IP, just use a single NIC. Put everything on
> `eth1` (or `eth0`) and drop the `bindaddress`/`bindacqaddress` split and
> the ARP tuning. You lose nothing except the clean separation of
> management vs. time traffic.

## Graceful degradation

If the antenna or GNSS fails, `/dev/pps0` stops pulsing and chrony falls
back to the three **NTS-authenticated** internet servers — Stratum 2,
millisecond-class, but still trustworthy (NTS prevents an attacker from
feeding you forged time). The box never free-runs blindly.

PTP degrades in the open, too: the PHC has no other reference, so ptp4l
announces clockClass 7 (holdover, accuracy unknown) for up to 15 minutes
and then 248. PTP clients with a better grandmaster available will switch;
others at least know they are no longer following a GPS-locked clock.
