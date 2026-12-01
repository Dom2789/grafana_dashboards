# Grafana dashboards (homelab)

Grafana dashboard JSON for InfluxDB v2 (Flux). Files live in `dashboards/` and are imported manually via Grafana → Import.

## Credentials
- `influx.env` (gitignored) holds `INFLUX_URL`/`INFLUX_TOKEN`/`INFLUX_ORG`/`INFLUX_BUCKET`. Never commit, print or log the token.
- Query with: `set -a; source influx.env; set +a`, then
  `curl -s -X POST "$INFLUX_URL/api/v2/query?org=$INFLUX_ORG" -H "Authorization: Token $INFLUX_TOKEN" -H "Content-Type: application/vnd.flux" -H "Accept: application/csv" --data '<flux>'`

## Data (bucket `telemetry`)
- **Proxmox nodes:** `cpustat`, tag `host` (`prox-main`, `prox`, `prox-test`). Fields `cpu`, `wait` (IO wait; don't use `iowait`, it's a raw counter), `avg1`/`avg5`/`avg15`, `cpus`. `system` has only `uptime` for nodes.
- **Proxmox guests:** `system`, tags `nodename` + `vmid` + `object` (`qemu`/`lxc`), fields `cpu`, `name`. Node `host` == guest `nodename`, so one node filter works for both.
- Proxmox `cpu`/`wait` are fractions 0–1 → multiply by 100.
- **Glances (Raspberry Pis):** tag `hostname` (`clockpi`, `deskpi`, `nextcloudpi`); `cpu` (`total`), `mem` (`percent`), `load` (`min1`/`min5`/`min15`), `sensors` (`type == "temperature_core"`, field `value`, tag `label`). Already in percent, no ×100.
- **`environment`**, tag `room`: `roomtemperature` (`living`, `office`, `outside`), `humidity` + `pressure` (living/office only), `watertemperature` (`techroom`).
- **`power`** (Shelly), tags `room`/`device`/`channel`: `power` (W), `energy` (cumulative counter in **Wh**), `output` 0/1, `voltage`, `current`, `temperature`. A device is identified by device+room (`schrank` exists in two rooms); `strip` has channels `switch:0`–`switch:3`; `rack` (pm1) reports every ~2 s and has no `output`.
- Always inspect the real data before building a dashboard — don't guess field or tag names.

## Dashboard conventions
- Variables: `datasource` (type influxdb), `bucket` (textbox, default `telemetry`), plus filter variables as needed (multi + All, filtered with `contains(value: r["room"], set: ${room:json})`).
- German titles and descriptions; `uid` = file name without `-dashboard`; refresh 1m, default range 24h.
- Name series with `displayName: "${__field.labels.<tag>}"`.
- File name `<topic>-dashboard.json`; add every new dashboard to the README table and data sources list.

## Flux pitfalls
- `aggregateWindow()`, `sum()` etc. drop columns that aren't in the group key → add label columns via `map()` only *after* aggregating.
- Energy over a range: `aggregateWindow(fn: spread)` + `sum()` (copes with counter resets better than last − first).
- Daily buckets: `import "timezone"` + `option location = timezone.location(name: "Europe/Berlin")`.
- Before committing, run every panel query against the DB (substitute `${bucket}`, `${room:json}`, `v.windowPeriod`, `v.timeRangeStart`/`v.timeRangeStop`).

## Git
- Commit directly on `main`, short lowercase messages (e.g. "dashboard für xyz").
