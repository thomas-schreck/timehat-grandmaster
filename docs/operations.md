# Operations

Things that matter once the box is running: what to restart (and what
not), certificate renewal, and keeping the SD card alive.

## Restarting things

| Service | Restart policy | Notes |
|---|---|---|
| `chrony` | `Restart=on-failure` (drop-in; Debian ships `no`) | re-creates its SOCK socket, `gpsd-restart.path` then restarts gpsd |
| `gpsd` | `Restart=on-failure` (drop-in; Debian ships `no`) | feeds the PPS seconds anchor |
| `ts2phc` | `Restart=on-failure` | **avoid restarting it by hand**, see below |
| `ptp4l` | `Restart=on-failure` | starts at clockClass 248, the collector raises it to 6 |

### Don't restart ts2phc casually

On the reference box, two deliberate ts2phc restarts (testing the clock
class logic) were followed by about 30 seconds of disturbed chrony: the PPS
error bound jumped to ~26 ms, the PPS, GPS and PHC sources showed a common
offset of about −4.7 ms, and chrony corrected ~5.6 ms before the root
dispersion decayed again.

The mechanism is not proven. What is known: `/dev/pps0` is not a GPIO PPS
but the PPS output of the i226 PHC (`/sys/class/pps/pps0/name` → `ptp0`),
and ts2phc reprograms the PHC's EXTTS capture and seeds its time at
start. So chrony's primary reference and the PTP clock share hardware, and
touching one can disturb the other.

Practical rule: restart ts2phc only when it is actually broken, and expect
a short chrony disturbance when you do. The ptp4l clock class drops to 7
(holdover) during the restart and returns to 6 once the offset is below
100 ns again — that part is intended.

### chrony restarts and gpsd

gpsd connects to chrony's SOCK refclock socket
(`/var/run/chrony.ttyAMA0.sock`) when it opens the receiver. A restarted
chronyd creates a new socket, and gpsd keeps writing into the old one: the
`GPS` refclock goes silent and PPS loses its seconds anchor.
[`gpsd-restart.path`](../config/systemd/gpsd-restart.path) watches the
socket and restarts gpsd. Don't add `After=chrony.service` to the path unit
— it creates an ordering cycle at boot (explained in the file).

## NTS certificate renewal

chrony serves NTS with an ordinary TLS certificate for the server's
hostname. The reference box gets it from Let's Encrypt with
[lego](https://go-acme.github.io/lego/) (Debian package `lego`, so it is
updated by unattended-upgrades) via a DNS-01 challenge:

- [`nts-cert.timer`](../config/systemd/nts-cert.timer) starts
  [`nts-cert.service`](../config/systemd/nts-cert.service) daily. It runs
  `lego renew --days 30` directly: lego renews its stored certificate below
  30 days left and does nothing otherwise. The first certificate is issued
  once by hand with `lego … run` (command in the unit file).
- DNS providers can be slow to publish the TXT record; the first validation
  may see NXDOMAIN. The unit retries with `Restart=on-failure` every
  10 minutes, at most five runs; after that it stays `failed` until the next
  day, so alert on failed systemd units.
- [`nts-cert-deploy`](../config/acme/nts-cert-deploy) runs after every
  successful `lego renew` (`ExecStartPost`). It looks at the certificate
  **chrony actually uses** and does nothing while that one is valid for more
  than 30 days. Below that it checks the chain and that key and certificate
  belong together, replaces the files **only if they changed**, then
  restarts chronyd (it reads `ntsservercert` only at start) and gpsd (see
  above). `nts-cert-deploy --check` verifies without
  installing. In practice chronyd restarts about every 60 days, and the PPS
  lock is back within about a minute.
- Settings and the DNS API token live in
  [`/etc/default/nts-cert`](../config/acme/nts-cert.default), mode 0600.

Monitor certificate expiry from outside (a TLS probe against port 4460):
a failed renewal is silent until clients stop accepting NTS-KE.

## Auto-reboot

See [kernel-notes.md](kernel-notes.md#auto-reboot-what-this-repo-ships-vs-what-we-run).
Short version: the repo ships "never auto-reboot"; the reference box
auto-reboots only because it compares its clock against two external NTS
servers.

## SD card wear

A time server writes surprisingly much for a box that "does nothing":
textfile collectors every 30 s, per-run temp directories, apt caches,
audit records, journal commits. On the reference box SD writes went from
**~300 KiB/min to under 10 KiB/min** with the measures below. None of them
touches the time chain.

| Measure | File | Effect / trade-off |
|---|---|---|
| Frequently rewritten metrics in RAM | [`monitoring/tmpfiles.d/`](../monitoring/tmpfiles.d/prometheus-textfile.conf), [`prometheus-node-exporter.default`](../monitoring/prometheus-node-exporter.default) | `time-stack.prom` (every 30 s) lives in `/run/prometheus-textfile`; files that must survive a reboot stay in `/var/lib/prometheus/node-exporter` |
| No per-run temp dirs on disk | [`time-stack-collector.service.d/50-ram-tmp.conf`](../monitoring/systemd/time-stack-collector.service.d/50-ram-tmp.conf) | `PrivateTmp=disconnected` (systemd 257+) instead of a new `/var/tmp` dir every 30 s |
| UBX receiver poll every 5 min | built into the collector | `ubxtool` every 30 s cost CPU and warmed the Pi by 2–3 °C |
| ext4 `commit=60`, `noatime` | [`config/fstab/root.snippet`](../config/fstab/root.snippet) | up to ~60 s of writes lost on power cut; fs stays consistent |
| Dirty page writeback 60 s | [`config/sysctl/60-sd-wear.conf`](../config/sysctl/60-sd-wear.conf) | pairs with `commit=60` |
| No apt source package cache | [`config/apt/54-sd-wear.conf`](../config/apt/54-sd-wear.conf) | ~70 MB less rewritten per list update; also drop the `armhf` foreign architecture if unused |
| RTC kept current by the kernel | `rtcsync` in [`chrony.conf`](../config/chrony/chrony.conf) | no extra timer; the kernel writes the RTC every 11 min while synced |
| zram swap only | [`config/rpi/swap.conf.d/`](../config/rpi/swap.conf.d/50-zram-only.conf) | no `/var/swap` file (delete it after the next boot) |
| No SERVICE_START/STOP audit records | [`config/audit/`](../config/audit/45-exclude-service.rules) | only if auditd is installed; the journal still has unit starts |
| Headless: no vc4/v3d/audio/camera | [`config/boot/config.txt.snippet`](../config/boot/config.txt.snippet) | fewer drivers, less firmware |

More things the reference box does that are not time-specific: run
`lynis` weekly instead of daily (and skip its `PKGS-7392` test, which runs
its own `apt-get update`), remove unused firmware and camera packages, and
put any other frequently written cache (e.g. a backup tool's) under
`/run`.

Leave alone: chrony's drift file and NTS dump directory
(`/var/lib/chrony`), which must survive reboots, and the dpkg state.

To measure, compare the `sectors written` field of
`/sys/block/mmcblk0/stat` over a few quiet minutes.
