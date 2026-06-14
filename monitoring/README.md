# Monitoring (optional)

Prometheus monitoring for the time stack. Entirely optional — the
grandmaster works without it — but on a reference clock you really want to
know *immediately* if the GNSS fix drops or the PTP servo unlocks.

## Components (all run on the time server)

| File | Installs to | Purpose |
|---|---|---|
| `time-stack-collector` | `/usr/local/sbin/` | textfile collector: gpsd fix/sats, ts2phc servo state/offset, ptp4l port state |
| `systemd/time-stack-collector.{service,timer}` | `/etc/systemd/system/` | runs the collector every 30 s |
| `systemd/chrony-exporter.service(.d)` | `/etc/systemd/system/` | [SuperQ/chrony_exporter](https://github.com/SuperQ/chrony_exporter): tracking/sources/sourcestats |
| `prometheus-node-exporter.default` | `/etc/default/prometheus-node-exporter` | node_exporter bind addr + textfile dir |

The collector writes `/var/lib/prometheus/node-exporter/time-stack.prom`,
which `prometheus-node-exporter` (with `--collector.textfile.directory`)
picks up automatically.

## Install

```sh
apt-get install -y prometheus-node-exporter jq
install -m 0755 time-stack-collector /usr/local/sbin/
# chrony_exporter: download the release binary to /usr/local/bin/chrony_exporter
cp systemd/* /etc/systemd/system/         # (mind the .d subdir)
cp prometheus-node-exporter.default /etc/default/prometheus-node-exporter
systemctl daemon-reload
systemctl enable --now time-stack-collector.timer chrony-exporter prometheus-node-exporter
```

Then scrape ports `9100` (node), `9123` (chrony) from your Prometheus.

## Metrics worth alerting on

- `gpsd_fix_mode < 3` for several minutes → lost the 3D fix (antenna?).
- `gpsd_satellites_used == 0` → antenna disconnected / sky blocked.
- `ts2phc_servo_state != 2` → PHC servo not locked.
- `ts2phc_up == 0` or `ptp4l_grandmaster_role == 0` → grandmaster down.
- `chrony_tracking_stratum > 1` → fell off GPS to the NTS fallback.
- `time_collector_last_run_timestamp_seconds` stale → collector itself died.

> Prometheus alert *rules* live on your Prometheus server, not here —
> wire the above expressions into your existing alerting setup.
