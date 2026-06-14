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
| `ts2phc` | `/dev/ptp0` (PHC) | `/dev/pps0` (PPS) + NMEA time-of-day | the PHC for ptp4l |
| `ptp4l` | — | `/dev/ptp0` | PTPv2 grandmaster on `eth1` |
| `gpspipe`+`socat` | — | gpsd | a raw NMEA PTY for ts2phc |

### Why chrony uses three refclocks

```
refclock PPS  /dev/pps0  lock GPS prefer refid PPS offset 0.010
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

### The deliberate `offset 0.010`

The ZED-F9T time pulse (`CFG-TP-LEN_LOCK_TP1`) is **10 ms wide**, and on
this hardware the **falling** edge is what ends up timestamped in
`/dev/pps0`. So the captured "assert" lands ~9.999 ms *after* the top of
the second (you can see this directly in `ppstest /dev/pps0`). The
`offset 0.010` on the PPS refclock adds those 10 ms back, putting the
reference on the true second. This is correct and intentional — verify it
by checking that your three independent NTS servers scatter symmetrically
around zero (they will), not biased by 10 ms.

## ptp4l: announcing grandmaster quality

`ptp4l` by itself starts as a generic clock. The grandmaster *quality*
(what BMCA advertises to the network) is set right after start by the
`ExecStartPost` in `ptp4l.service`:

```
pmc -u -b 0 "SET GRANDMASTER_SETTINGS_NP \
  clockClass 6 clockAccuracy 0x21 ... currentUtcOffset 37 \
  currentUtcOffsetValid 1 ptpTimescale 1 timeTraceable 1 timeSource 0x20"
```

- `clockClass 6` = synchronized to a primary reference (GPS).
- `clockAccuracy 0x21` = within 100 ns.
- `timeSource 0x20` = GPS.
- `currentUtcOffset 37` = TAI−UTC (PTP runs on TAI). ts2phc seeds the PHC
  with `phc_ctl eth1 "set;" adj 37` for the same reason.

## ts2phc must wait for chrony

`ts2phc` captures the *time of day* into the PHC at start. If it runs
before chrony has stepped the system clock, a stale boot-time clock gets
baked into the PHC and everything locks to the wrong second. The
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
