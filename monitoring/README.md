# Monitoring and PTP clock class

Prometheus monitoring for the time stack. For NTP it is optional — but on a
reference clock you really want to know *immediately* if the GNSS fix drops
or the PTP servo unlocks.

For **PTP it is not optional**: besides exporting metrics,
`time-stack-collector` sets the clockClass that ptp4l announces (6 locked,
7 holdover, 248 not synchronised; see
[docs/architecture.md](../docs/architecture.md#ptp4l-a-clock-class-that-tells-the-truth)).
Without it ptp4l stays at the class 248 it starts with.

> **Packaged alternative:**
> [gnss_ptp_exporter](https://github.com/thomas-schreck/gnss_ptp_exporter)
> covers the gpsd, ptp4l, ts2phc and u-blox metrics as a single Go binary,
> and its companion `gnss_ptp_clockclass` manages the PTP clockClass. Its
> metric names may differ from the table below. Let only **one** program
> set the clockClass: don't run `gnss_ptp_clockclass` next to
> `time-stack-collector`.

## Components (all run on the time server)

| File | Installs to | Purpose |
|---|---|---|
| `time-stack-collector` | `/usr/local/sbin/` | textfile collector + PTP clockClass manager |
| `systemd/time-stack-collector.{service,timer}` | `/etc/systemd/system/` | runs the collector every 30 s (as root) |
| `systemd/time-stack-collector.service.d/50-ram-tmp.conf` | `/etc/systemd/system/…` | `PrivateTmp=disconnected`: no temp dir on the SD card per run |
| `tmpfiles.d/prometheus-textfile.conf` | `/etc/tmpfiles.d/` | creates `/run/prometheus-textfile` (tmpfs) at boot |
| `prometheus-node-exporter.default` | `/etc/default/prometheus-node-exporter` | bind address + **two** textfile directories |
| `systemd/prometheus-node-exporter.service.d/` | `/etc/systemd/system/…` | wait for network-online; sandboxing (without `ProtectClock`, so the timex collector keeps working) |
| `systemd/prometheus-node-exporter-apt.service.d/50-ram.conf` | `/etc/systemd/system/…` | optional: `apt.prom` in RAM too |
| `systemd/chrony-exporter.service(.d)` | `/etc/systemd/system/` | [SuperQ/chrony_exporter](https://github.com/SuperQ/chrony_exporter): tracking/sources/sourcestats |
| `systemd/chrony.service.d/30-pull-exporter.conf` | `/etc/systemd/system/…` | starting chrony also starts chrony-exporter |

The collector writes `/run/prometheus-textfile/time-stack.prom` — in RAM,
because it is rewritten every 30 s and would otherwise be a steady write
load on the SD card. node_exporter reads that directory in addition to the
usual `/var/lib/prometheus/node-exporter`, which keeps files that must
survive a reboot. The receiver poll result is cached next to it in
`gnss-ubx.cache` (node_exporter only reads `*.prom`).

## Install

```sh
apt-get install -y prometheus-node-exporter jq gpsd-clients
install -m 0755 time-stack-collector /usr/local/sbin/
install -m 0644 tmpfiles.d/prometheus-textfile.conf /etc/tmpfiles.d/
systemd-tmpfiles --create /etc/tmpfiles.d/prometheus-textfile.conf
# chrony_exporter: download the release binary to /usr/local/bin/chrony_exporter
cp -r systemd/* /etc/systemd/system/      # includes the *.d drop-in dirs
cp prometheus-node-exporter.default /etc/default/prometheus-node-exporter
systemctl daemon-reload
systemctl enable --now time-stack-collector.timer chrony-exporter
systemctl restart prometheus-node-exporter
```

Then scrape ports `9100` (node), `9123` (chrony) from your Prometheus.

The receiver poll uses `ubxtool -P 29.25` — the protocol version of the
ZED-F9T TIM 2.25 firmware. Check yours with `ubxtool -p MON-VER` and adapt.

## Metrics

| Metric | Meaning |
|---|---|
| `gpsd_up`, `gpsd_fix_mode` | gpsd answers; 3 = 3D fix |
| `gpsd_satellites_used`, `gpsd_satellites_visible` | max over the SKY reports of one sample |
| `gpsd_satellites_used_by_gnss{gnss}` | used satellites per constellation (`GPS`, `Galileo`, `BeiDou`, `GLONASS`, …, `all`) |
| `gpsd_snr_used_mean_dbhz{gnss}`, `gpsd_snr_used_max_dbhz{gnss}` | C/N0 of the used satellites per constellation |
| `gnss_ubx_poll_success` | 1 if the last UBX poll (every 5 min) returned MON-RF and NAV-STATUS |
| `gnss_rf_jamming_indicator{block}` | CW jamming indicator, 0 = none … 255 = strong (block 0 = L1, 1 = L2/L5) |
| `gnss_rf_jamming_state{block}` | 0 unknown/disabled, 1 ok, 2 warning, 3 critical |
| `gnss_rf_noise_per_ms{block}`, `gnss_rf_agc_ratio{block}` | noise level, AGC (0..1) — watch for steps |
| `gnss_rf_antenna_status{block}`, `gnss_rf_antenna_power{block}` | antenna supervisor (1 = unknown without supervisor circuit) |
| `gnss_spoofing_state` | 0 unknown/off, 1 no spoofing, 2 indicated, 3 multiple indications |
| `ts2phc_up`, `ts2phc_servo_state` | service active; 2 = s2 locked |
| `ts2phc_master_offset_nanoseconds`, `ts2phc_log_age_seconds` | latest PHC offset and age of that log line |
| `ts2phc_frequency_ppb` | frequency correction of the i226 crystal vs GPS |
| `chrony_server_ntp_packets_received_total`, `…_dropped_total` | NTP requests served / dropped by `ratelimit` |
| `chrony_server_ntp_authenticated_packets_total` | NTS-authenticated requests |
| `chrony_server_ntske_connections_total{result}` | NTS-KE handshakes, `accepted` / `dropped` |
| `chrony_server_clients{window}` | distinct clients in the last hour / ever |
| `ptp4l_up`, `ptp4l_port_state`, `ptp4l_grandmaster_role` | port state (5 = MASTER) |
| `ptp4l_clock_class` | class currently announced (6, 7 or 248) |
| `time_collector_last_run_timestamp_seconds`, `time_collector_duration_seconds` | collector health (runs ~4 s) |

`chrony_server_*` comes from `chronyc serverstats` / `clients`, which need
chronyd's local command socket — over UDP chronyd answers `501 Not
authorised`. The collector runs as root anyway, so chrony_exporter can stay
unprivileged.

## Metrics worth alerting on

- `gpsd_fix_mode < 3` for several minutes → lost the 3D fix (antenna?).
- `gpsd_satellites_used == 0` → antenna disconnected / sky blocked.
- `ts2phc_servo_state != 2` → PHC servo not locked.
- `ptp4l_clock_class != 6` for more than a few minutes → the grandmaster
  announces holdover or unsynchronised.
- `ts2phc_up == 0` or `ptp4l_grandmaster_role == 0` → grandmaster down.
- `chrony_tracking_stratum > 1` → fell off GPS to the NTS fallback.
- `gnss_spoofing_state >= 2` or `gnss_rf_jamming_indicator` far above its
  usual level → interference.
- Offset of the system clock against **two external NTS servers** (from
  chrony_exporter's sourcestats) above a few ms → the local chain is
  confidently wrong (see [kernel-notes](../docs/kernel-notes.md)).
- `time_collector_last_run_timestamp_seconds` stale → collector itself died.

> Prometheus alert *rules* live on your Prometheus server, not here —
> wire the above expressions into your existing alerting setup.
