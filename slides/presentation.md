---
marp: true
title: Building a Stratum-1 GPS/PTP Grandmaster on a Raspberry Pi 5
description: A sub-microsecond NTP/NTS/PTP time server with a TimeHAT + ZED-F9T
theme: default
paginate: true
class: lead
---

# Building a Stratum-1 Time Server

### GPS-disciplined NTP / NTS / PTP on a Raspberry Pi 5

A `$200` box that holds UTC to **under a microsecond** —
and serves it three ways to your whole network.

<!--
Speaker notes: This talk is about turning a Raspberry Pi 5 + a timing HAT
into a reference clock you can actually trust, and the handful of gotchas
that bite everyone who builds one.
-->

---

## Why build your own clock?

- Public NTP gives you **~milliseconds** — fine for logs, not for much else.
- Real use cases want better:
  - PTP / industrial & AV gear → **sub-microsecond**
  - Authenticated time (NTS) → **anti-spoofing**, no silent MITM
  - Independence → keep accurate time **even if the internet is down**
- A GNSS receiver gives you UTC **directly from the satellites**, locally.

> Goal: be your own **Stratum 1**, on your own LAN.

---

## What we built

One Raspberry Pi serving time **three ways at once**:

| Protocol | For | Accuracy |
|---|---|---|
| **NTP** | everything | sub-ms over LAN |
| **NTS** (RFC 8915) | clients that verify the server | authenticated |
| **PTP** (IEEE 1588v2) | capable hosts, AV, industrial | **sub-µs** |

Reference: the GNSS **1 pulse-per-second**, captured in hardware.

---

## Results (measured)

| What | Value |
|---|---|
| Reference / stratum | GNSS 1 PPS, **Stratum 1** |
| chrony RMS offset to UTC | **≈ 850 ns** |
| PPS sample jitter | **±55 ns** |
| PHC discipline (ts2phc servo) | **±8 ns** |
| PTP grandmaster accuracy class | **≤ 100 ns** (clockClass 6) |
| Receiver self-reported time accuracy | **≈ 17 ns** |

<!-- Speaker notes: these are steady-state numbers from a running box. -->

---

## The hardware

- **Raspberry Pi 5**
- **TimeHAT** (Time Appliances Project)
  - Intel **i226** 2.5 GbE NIC — has a hardware PTP clock + capture pins
  - u-blox **ZED-F9T** multi-band timing GNSS receiver
  - GNSS **1 PPS wired into an i226 capture pin**
- **Active multi-band GNSS antenna** with sky view

Two NICs: onboard `eth0` for management + upstream;
i226 `eth1` serves time and does the hardware timestamping.

---

## NTP vs PTP in one slide

- **NTP**: software timestamps, packets over UDP, ms–sub-ms.
  Simple, universal.
- **PTP**: **hardware** timestamps in the NIC, ns-class.
  Needs NIC + switch support. A *grandmaster* is the root clock.

We run **both**, from the **same GPS reference**, so every client gets the
best it can use.

---

## Architecture: one PPS, two clocks

```
GNSS (ZED-F9T)
  ├─ NMEA  ─► gpsd ─► chrony SOCK   (which second is it? — coarse anchor)
  ├─ NMEA  ─► gpspipe│socat PTY ─► ts2phc (time-of-day)
  └─ 1 PPS ─► i226 pin ─┬─► /dev/pps0 ─► chrony ─► SYSTEM CLOCK ─► NTP/NTS
                        └─► ts2phc ─► /dev/ptp0 (PHC) ─► ptp4l ─► PTP LAN
```

The **same pulse** disciplines two different clocks for two audiences.

---

## The two clocks (keep them separate)

- **System clock** — what `date`, NTP, NTS read.
  Disciplined by **chrony** from `/dev/pps0`.
- **NIC PHC** (`/dev/ptp0`) — what PTP packets are stamped against.
  Disciplined by **ts2phc**, announced by **ptp4l**.

Same GPS PPS → two daemons → two clocks → two protocols.

---

## chrony's three refclocks

```conf
refclock PPS  /dev/pps0  lock GPS prefer refid PPS offset 0.010
refclock SOCK ...chrony.sock refid GPS precision 1e-1 noselect
refclock PHC  /dev/ptp0  ... noselect
```

- **PPS** = the real reference (sub-µs). But a pulse has no "second number".
- **SOCK** (NMEA) = `noselect`, only the **seconds anchor** (`lock GPS`).
- **PHC** = `noselect`, diagnostics only (ts2phc owns it).

---

## Gotcha #1: the PPS is "10 ms late" — on purpose

- The ZED-F9T time pulse is **10 ms wide**; the **falling edge** gets
  captured.
- So `ppstest` shows the pulse ~9.999 ms *after* the second.
- `chrony.conf` adds it back: `offset 0.010`.

> Don't "fix" this. Sanity check: your independent NTS servers scatter
> symmetrically around zero, not biased by 10 ms.

---

## Gotcha #2: kernels 6.18+ break i226 PPS capture 💥

```
ts2phc: PTP_EXTTS_REQUEST2 failed: Operation not supported
```

- 6.18 enforces strict EXTTS flag validation.
- i226 only does **both-edge** capture; ts2phc asks **rising-only**.
- PPS dies → chrony drops to Stratum 2. **The whole clock degrades.**

**Mitigation:** pin a known-good kernel (6.12.x), keep a fallback image,
re-test on each bump. *(see `docs/kernel-notes.md`)*

---

## Gotcha #3: calibrate the antenna cable delay

- Default `ANT_CABLEDELAY = 50 ns` ≈ assumes ~10 m of coax.
- Short cable → over-compensated → pulse a few tens of ns early.

```sh
# 2.5 m RG-174  →  2.5 / (0.66 × c)  ≈ 13 ns
ubxtool -z CFG-TP-ANT_CABLEDELAY,13,7   # RAM+BBR+Flash
```

Negligible on a LAN, but it's easy and correct. *(see `docs/calibration.md`)*

---

## Gotcha #4: two NICs, one subnet → ARP flux

Both NICs on the same `/24` makes the kernel answer ARP from the wrong
interface. Fix it:

```conf
net.ipv4.conf.all.arp_ignore = 1
net.ipv4.conf.all.arp_announce = 2
```

> Or just use **one NIC** and skip the whole problem — you only lose the
> clean management/time traffic split.

---

## Security & resilience

- **NTS** lets your clients cryptographically verify they're talking to
  *your* server — no silent time-spoofing.
- Three **NTS-authenticated** public servers configured as fallback.
- If the antenna fails: graceful drop to **authenticated** internet time,
  Stratum 2 — never a blind free-run.
- Hardened systemd units (ProtectSystem, NoNewPrivileges, …).

---

## Verify it live

```sh
chronyc tracking        # Reference ID = PPS, Stratum 1, < 1 µs
chronyc sources -v      # "#* PPS" selected
sudo ppstest /dev/pps0  # one assert per second
journalctl -u ts2phc    # "offset <small> s2" = servo locked
sudo pmc -u -b 0 'GET PORT_DATA_SET'   # portState MASTER
```

---

## Build your own

- Repo (configs + docs + these slides):
  **codeberg.org/<you>/timehat-grandmaster**
- Hardware: Time Appliances Project **TimeHAT**
- Read `docs/kernel-notes.md` **before** your first kernel upgrade.

References: chrony · linuxptp · gpsd · u-blox ZED-F9T ·
geerlingguy/time-pi

---

<!-- _class: lead -->

# Thank you

### Questions?

*Be your own Stratum 1.*
