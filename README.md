# timehat-grandmaster

A **Stratum-1 GPS time server and PTP grandmaster** built on a
Raspberry Pi 5 with the [Time Appliances Project
TimeHAT](https://github.com/Time-Appliances-Project/TimeHAT)
(Intel i226 NIC + u-blox ZED-F9T GNSS) running Debian 13.

It serves time to a LAN three ways at once:

- **NTP** (classic, for everything)
- **NTS** (authenticated NTP, RFC 8915 — clients can verify they're
  talking to *your* server, not a spoofed one)
- **PTP / IEEE 1588v2** (hardware-timestamped, sub-microsecond for
  capable clients)

The system clock is disciplined directly from the GNSS **1 PPS** signal
captured in the i226's hardware clock (PHC), giving sub-microsecond
accuracy to UTC with the public internet only as an authenticated
fallback.

> This repo is a sanitized, reusable copy of a working home-lab setup.
> Replace the example IP addresses, interface names and the antenna
> cable length with your own. **No secrets, keys or coordinates are
> included.**

---

## What you get

| Metric | Typical observed value |
|---|---|
| Reference | GNSS 1 PPS, **Stratum 1** |
| chrony RMS offset to UTC | **< 1 µs** (≈ 850 ns) |
| PPS sample jitter | **±55 ns** |
| ts2phc servo (PHC discipline) | **±8 ns** |
| ptp4l grandmaster clockClass | **6** (locked to primary ref) |
| ptp4l clockAccuracy | **0x21** (≤ 100 ns) |
| GNSS receiver self-reported time accuracy | **≈ 17 ns** |

---

## Hardware

- **Raspberry Pi 5** (4 GB+).
- **TimeHAT** by the Time Appliances Project — carries an **Intel i226**
  2.5 GbE NIC (with hardware PTP clock + SDP pins) and a **u-blox
  ZED-F9T-20B** multi-band timing GNSS receiver. The GNSS 1 PPS is wired
  into an i226 SDP pin so it can be timestamped in hardware.
- **Active multi-band GNSS antenna** with a clear sky view. This build
  uses an ArduSimple "Budget Survey" triple-band antenna (active, 40 dB
  LNA, 2.5 m cable) — see [docs/calibration.md](docs/calibration.md).
- microSD card, USB-C PSU, and ideally a case with the antenna mounted
  outdoors / on a window with sky view.

The Pi's **onboard NIC (`eth0`)** is used for management/SSH and for
reaching the upstream NTS fallback servers. The **i226 (`eth1`)** serves
PTP and NTP to the LAN and does the hardware timestamping.

---

## Architecture — the time discipline chain

```
 GNSS (ZED-F9T)
   │
   ├── NMEA  /dev/ttyAMA0 ──► gpsd ──► chrony SOCK refclock (refid GPS, noselect)
   │                                     └─ coarse ~100 ms: only the "which
   │                                        second is it" anchor for PPS
   │
   └── 1 PPS ──► i226 SDP pin ─┬─► /dev/pps0  ──► chrony PPS refclock (PRIMARY)
                               │                  └─ disciplines the SYSTEM CLOCK
                               │                     (sub-µs, "prefer")
                               │
                               └─► ts2phc ──► /dev/ptp0 (i226 PHC, freq-locked)
                                    ▲            │
                SYSTEM CLOCK ───────┘ time-of-day (ts2phc -s generic)
                                                 │
                                                 └─► ptp4l ──► PTPv2 grandmaster
                                                              on eth1 (LAN)
```

Key idea: **two consumers of the same GNSS PPS.**

1. **chrony** locks the **system clock** to PPS (`/dev/pps0`), using the
   NMEA seconds-of-day only to label which second each pulse belongs to.
   This is what `date`, NTP and NTS serve from.
2. **ts2phc** locks the **i226 PHC** (`/dev/ptp0`) to the same PPS, and
   **ptp4l** then announces that PHC to the network as a PTP grandmaster.

chrony also keeps three **NTS-authenticated public servers** configured
as `noselect`-able fallback (Cloudflare, Netnod, PTB). If the antenna
ever fails, the box degrades gracefully to authenticated internet time
instead of free-running.

A deeper write-up is in [docs/architecture.md](docs/architecture.md).

---

## Repository layout

```
config/
  chrony/chrony.conf            chrony: PPS primary, NMEA anchor, NTS fallback, NTS server
  gpsd/gpsd                     /etc/default/gpsd
  linuxptp/ptp4l.conf           minimal grandmaster ptp4l config (/etc/ptp4l.conf)
  systemd/
    ptp4l.service(.d)           ptp4l + ExecStartPost that sets GM dataset, hardening
    ts2phc.service(.d)          ts2phc + chrony-ready gate, both-edge PPS, hardening
    rtc-sync.service / .timer   write GPS-disciplined clock back to the RTC (gated on sync)
  sysctl/
    99-arp-isolation.conf       dual-NIC same-subnet ARP isolation
    50-hardening.conf           generic kernel/network hardening
  apt/99-no-autoreboot.conf     unattended-upgrades: install, but never auto-reboot
                                (safe default; the reference box auto-reboots, see step 7)
  boot/config.txt.snippet       device-tree overlays (i226 PCIe, UART, disable-wifi)
  ublox/zed-f9t-timing.md       ubxtool commands: time-pulse config + cable-delay calibration
docs/
  architecture.md              roles, dual-NIC design, ARP isolation
  calibration.md               antenna cable-delay (ANT_CABLEDELAY) calibration
  kernel-notes.md              IMPORTANT: i226 EXTTS, both-edge fix, the kernel-dependent 10 ms
monitoring/                    optional Prometheus stack (collector + exporters + metrics)
slides/
  presentation.md              Marp slide deck for talks
```

---

## Installation outline

> Tested on Debian 13 (Trixie) on a Raspberry Pi 5. Commands assume you
> are root or using `sudo`. Adjust interface names (`eth1`) and IPs.

1. **Base OS + packages**

   ```sh
   apt-get update
   apt-get install -y chrony gpsd gpsd-clients pps-tools linuxptp
   ```

2. **Device tree** — append [`config/boot/config.txt.snippet`](config/boot/config.txt.snippet)
   to `/boot/firmware/config.txt`. The critical line is
   `dtoverlay=pciex1-compat-pi5,mmio-hi`, which makes the i226 PHC appear
   as `/dev/ptp0`. Also enables the GNSS UART and disables onboard Wi-Fi.
   Reboot.

3. **GNSS receiver** — wire the antenna, then configure the ZED-F9T time
   pulse and **calibrate the antenna cable delay** following
   [`config/ublox/zed-f9t-timing.md`](config/ublox/zed-f9t-timing.md).

4. **gpsd** — install `config/gpsd/gpsd` to `/etc/default/gpsd`
   (`DEVICES="/dev/ttyAMA0"`, 38400 baud). Enable `gpsd`.

5. **chrony** — install `config/chrony/chrony.conf`. Edit the
   `bindaddress` / `allow` lines for your network. For NTS *serving* you
   need a TLS cert (e.g. Let's Encrypt) referenced by `ntsservercert` /
   `ntsserverkey`; remove that block if you only want plain NTP.

6. **PTP** — install `config/linuxptp/ptp4l.conf` to `/etc/ptp4l.conf`
   and the systemd units from `config/systemd/`. Then:

   ```sh
   systemctl daemon-reload
   systemctl enable --now ts2phc ptp4l
   systemctl restart chrony
   ```

7. **Supporting config** (recommended):
   - `config/sysctl/99-arp-isolation.conf` → `/etc/sysctl.d/` if you run
     two NICs on one subnet (skip on single-NIC).
   - `config/apt/99-no-autoreboot.conf` → `/etc/apt/apt.conf.d/` so the
     box never auto-reboots itself. This is the safe default: a kernel
     change can move the captured PPS edge, and the box then serves time
     that is off by the pulse width while every local metric still looks
     perfect. The reference box does allow auto-reboot — but only because
     it compares its clock against two external NTS servers. See
     [Auto-reboot: what this repo ships vs. what we run](docs/kernel-notes.md#auto-reboot-what-this-repo-ships-vs-what-we-run).
   - `config/systemd/rtc-sync.{service,timer}` to keep the RTC fresh.
   - Optional Prometheus monitoring: see [monitoring/](monitoring/).

8. **Read [docs/kernel-notes.md](docs/kernel-notes.md) before your next
   kernel upgrade.** Install `ts2phc.service.d/30-both-edge.conf` (both-edge
   PPS capture) — mandatory on 6.18+, harmless before — and check whether
   your kernel needs chrony's `offset 0.010`. Keep a fallback of **both**
   `kernel_2712.img` and `initramfs_2712`.

---

## Verifying it works

```sh
# System clock locked to PPS, Stratum 1?
chronyc tracking            # Reference ID = PPS, Stratum 1, offset < 1 µs
chronyc sources -v          # "#* PPS" should be the selected source

# Is the GNSS PPS actually pulsing?
sudo ppstest /dev/pps0      # one assert per second

# Is the PHC disciplined?
journalctl -u ts2phc -n 5   # "offset <N> s2" with small N = servo locked

# Are we a PTP grandmaster?
sudo pmc -u -b 0 'GET PORT_DATA_SET'            # portState MASTER
sudo pmc -u -b 0 'GET GRANDMASTER_SETTINGS_NP'  # clockClass 6, accuracy 0x21

# GNSS health
gpspipe -w -n 10            # mode 3 = 3D fix
```

---

## Gotchas worth knowing

- **ts2phc's default PPS request is one the i226 cannot serve.** It asks
  for the rising edge only; the chip does both-edge or nothing. On kernel
  6.18 that fails outright (`PTP_EXTTS_REQUEST2: Operation not supported`)
  and takes chrony's PPS reference down with it. The fix is one drop-in
  (`--ts2phc.extts_polarity both`), **not** a pinned kernel. This is the
  single most important thing in this repo — see
  [docs/kernel-notes.md](docs/kernel-notes.md).
- **Whether the PPS arrives "10 ms late" depends on your kernel.** The
  10 ms-wide pulse means the captured edge may be the late one, in which
  case `chrony.conf` needs `offset 0.010` — 6.12.75 did, 6.18.34 must not.
  Check with `ppstest /dev/pps0` after every kernel change and confirm the
  absolute time against your NTS servers, because a 10 ms error is
  invisible in `chronyc tracking`.
- **Antenna cable delay defaults to 50 ns**, which assumes ~10 m of coax.
  Short cables should be recalibrated — see
  [docs/calibration.md](docs/calibration.md).
- **Two NICs on one subnet** need ARP isolation so each NIC only answers
  for its own IP — see [docs/architecture.md](docs/architecture.md).

---

## Credits & references

- [Time Appliances Project — TimeHAT / TimeNIC](https://github.com/Time-Appliances-Project)
- [Jeff Geerling — time-pi](https://github.com/geerlingguy/time-pi) and
  [the i226 rising-edge issue](https://github.com/geerlingguy/time-pi/issues/15)
- [chrony](https://chrony-project.org/), [linuxptp](https://linuxptp.sourceforge.net/),
  [gpsd](https://gpsd.gitlab.io/gpsd/)
- u-blox ZED-F9T integration manual & interface description

Further reading:

- [Jeff Geerling — A PTP Wall Clock is impractical and a little too precise](https://www.jeffgeerling.com/blog/2026/ptp-wall-clock-impractical-too-precise/)
  and the matching [ptp-wallclock](https://github.com/Gemini2350/ptp-wallclock)
  for a Raspberry Pi — a PTP client to show this grandmaster off
- [NTPinfo (SIDN Labs)](https://ntpinfo.sidnlabs.nl/) — inspect public NTP
  servers, handy for sanity-checking the NTS fallbacks

## License

[MIT](LICENSE) — use it, fork it, build your own clock.
