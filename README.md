# UniFi Zabbix Monitoring RestAPI

Why use SNMP in 2026?

This repository contains a Zabbix template for monitoring UniFi OS / UniFi Network devices through the local REST API. The template uses one built-in Zabbix JavaScript `SCRIPT` item to log in to the UniFi console, collect data from local API endpoints, normalize the payload, and feed dependent items plus low-level discovery rules.

## Included Template

Import this file into Zabbix:

```text
zbx_export_templates.yaml
```

Template details:

| Field | Value |
| --- | --- |
| Zabbix export version | `7.4` |
| Template name | `Template Net Ubiquiti UniFi UCG` |
| Group | `Templates/Network devices` |
| Vendor | `SiggeiX7` |
| Template version | `7.1.0` |

## What It Monitors

The template collects UniFi Network data from the console API and exposes metrics for:

- API availability and collector status
- UniFi Network application version, console version, uptime, update status, and unsupported device count
- Gateway CPU, memory, uptime, firmware, name, and WAN IP
- Device, gateway, access point, and switch totals and online/offline state
- Client totals split by WiFi, wired, guest, and IoT clients
- WiFi client average signal, satisfaction, and TX retry percentage
- WAN, LAN, WLAN, and VPN health status
- WAN latency, drops, and throughput
- UniFi alarms, events, rogue APs, flagged rogue APs, firewall rules, port forwards, and WLAN count
- Network, static route, user group, and enabled port-forward counts
- Device port link state, speed, RX/TX rate, and PoE power through discovery; speed values are normalized to `bps` for Zabbix unit scaling
- Access point radio channel, utilization, noise, and TX power through discovery
- Access point client load, satisfaction, RX bytes, and TX bytes through discovery
- Device CPU, memory, IP, state, uptime, firmware, and upgrade status through discovery
- WLAN enabled state and security through discovery
- Value maps for availability, health status, and boolean items

## Requirements

- Zabbix 7.4 or a compatible version with JavaScript `SCRIPT` items
- Network reachability from the Zabbix server or proxy to the UniFi OS console
- A local UniFi user with read-only permissions where possible
- HTTPS access to the UniFi OS console URL configured in `{$UNIFI.URL}`

## Import

1. Open Zabbix.
2. Go to `Data collection` > `Templates` > `Import`.
3. Upload `zbx_export_templates.yaml`.
4. Import the template.
5. Create or select the host that represents the UniFi OS console.
6. Link `Template Net Ubiquiti UniFi UCG` to the host.
7. Set the required host macros.

## Required Macros

Set these macros on the host linked to the template:

| Macro | Default | Description |
| --- | --- | --- |
| `{$UNIFI.URL}` | `https://192.168.1.1` | Base URL of the UniFi OS console / UCG-Fiber |
| `{$UNIFI.USER}` | `zabbix-readonly` | Local UniFi OS username |
| `{$UNIFI.PASSWORD}` | secret | Local UniFi OS password stored as `SECRET_TEXT` |
| `{$UNIFI.SITE}` | `default` | UniFi Network site name |

Optional tuning macros:

| Macro | Default | Description |
| --- | --- | --- |
| `{$UNIFI.INTERVAL}` | `1m` | Master collector polling interval |
| `{$UNIFI.TIMEOUT}` | `25s` | JavaScript item timeout |
| `{$UNIFI.HTTP_PROXY}` | empty | Optional proxy for Zabbix `HttpRequest` |
| `{$UNIFI.NODATA}` | `5m` | No-data trigger window |
| `{$UNIFI.CPU.WARN}` | `85` | CPU warning threshold |
| `{$UNIFI.MEM.WARN}` | `85` | Memory warning threshold |
| `{$UNIFI.WAN.LATENCY.WARN}` | `80` | WAN latency warning threshold in ms |
| `{$UNIFI.ALARMS.MAX}` | `0` | Allowed open alarms |
| `{$UNIFI.ROGUEAP.MAX}` | `0` | Allowed rogue / neighbor AP count |
| `{$UNIFI.ROGUEAP.FLAGGED.MAX}` | `0` | Allowed APs explicitly flagged as rogue |
| `{$UNIFI.UNSUPPORTED.MAX}` | `0` | Allowed unsupported UniFi devices |
| `{$UNIFI.AP.CLIENTS.MAX}` | `80` | Warning client count per AP |
| `{$UNIFI.AP.SAT.MIN}` | `70` | Minimum AP satisfaction percentage |
| `{$UNIFI.RADIO.CU.WARN}` | `80` | Radio channel utilization warning threshold |

## API Access

The collector logs in with the configured local user and tries these UniFi login endpoints:

```text
/api/auth/login
/api/login
```

After authentication, it queries UniFi Network endpoints under:

```text
/proxy/network/api/s/{site}/
```

Use a local read-only account dedicated to monitoring. Do not reuse a personal administrator account for Zabbix monitoring.

## Triggers

The template includes triggers for common operational issues, including:

- UniFi API unavailable
- Open UniFi alarms
- Devices offline or not connected/adopted
- High gateway or device CPU and memory
- High WAN latency or degraded WAN health
- Rogue / neighbor AP count above threshold
- Flagged rogue AP count above threshold
- Unsupported UniFi devices detected
- UniFi Network application update available
- High AP client load or low AP satisfaction
- High AP radio channel utilization
- Firmware upgrade available
- Collector no-data detected through `UniFi: API last collection timestamp`

The master raw item keeps history disabled; no-data detection is attached to `unifi.api.ts`, which keeps history.

## Troubleshooting

- Verify `{$UNIFI.URL}`, `{$UNIFI.USER}`, `{$UNIFI.PASSWORD}`, and `{$UNIFI.SITE}` first.
- Confirm the Zabbix server or proxy can reach the UniFi OS console over HTTPS.
- Check `UniFi: API availability` in Latest data.
- Check the Zabbix server or proxy log for messages prefixed with `[UniFi UCG v2]`.
- If needed during debugging, temporarily enable history on `UniFi: API collector raw` to inspect the normalized JSON payload.

## License

This project is released under the MIT License. See `LICENSE` for details.
