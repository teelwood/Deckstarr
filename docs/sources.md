# Connect services to Deckstarr

Open **Edit layout → Add widget → Integrations** and choose a preset or **Custom JSON API**. Copy the configuration object into the array in `sources.json`. Use a URL reachable from Deckstarr and store credentials in the server environment. Anyone who can sign in to the board can see your configured fields.

| Install | Settings and credentials       | Source definitions                                        | Apply changes                                                                                                                                      |
| ------- | ------------------------------ | --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Compose | `.env` beside `compose.yaml`   | `private/sources.json`                                    | `docker compose up -d --force-recreate`                                                                                                            |
| systemd | `/etc/deckstarr/deckstarr.env` | `/etc/deckstarr/sources.json`                             | `sudo systemctl restart deckstarr`                                                                                                                 |
| Helm    | Secret named by `envSecret`    | `sources.json` key in the Secret named by `sourcesSecret` | Pass the Secret names to Helm on install or upgrade. For updated Secret contents, run `kubectl -n deckstarr rollout restart deployment/deckstarr`. |

For Helm, [create the integration Secrets](install.md#integration-secrets-and-ingress) and include them in your saved values. For Compose, ensure the container user (UID 1000) can read `private/sources.json`. Keep keys, private files and Secrets out of Git.

Reopen **Integrations** and choose a field. Use **Customize endpoint and fields** to change what Deckstarr reads or [discover fields](#discover-fields) on a configured endpoint.

## Local readings

CPU and memory describe the environment visible to the server process. Disk use refers to the filesystem containing the app. A container or VM may report different readings from the physical host.

The status endpoint shares samples across tabs for two seconds. Its `history` array contains up to 60 earlier CPU, memory and disk percentage samples from the past two minutes, oldest first. Opening the dashboard after startup or a long idle period starts an empty graph. Missing readings have a JSON value of `null`. CPU needs elapsed CPU ticks between measurements.

## Jellyfin

Set `JELLYFIN_URL` to your server's HTTP or HTTPS base URL, including any path prefix such as `/jellyfin`. Leave it unset to disable the integration. With only the URL, the backend reads public system information to check availability. Set `JELLYFIN_API_KEY` in the dashboard process environment to enable the active stream count. The browser receives the server origin, connectivity state and aggregate count. A session counts when it has a now-playing item and playback is unpaused. Zero indicates an authenticated response with no playing sessions. An unreachable service is offline. A rejected key or unexpected response produces an error state. [Jellyfin system API](https://typescript-sdk.jellyfin.org/classes/generated-client.SystemApi.html) and [Jellyfin session model](https://typescript-sdk.jellyfin.org/interfaces/generated-client.SessionInfoDto.html).

## Service presets

Add entries to the same `sources.json` array shown below. For a preset, use the server's **base URL**, including any reverse proxy prefix. Set keys in the server environment and restart Deckstarr. For example, set `SONARR_KEY` to a Sonarr API key, `PVE_READ` to a Proxmox token in the form `user@realm!tokenid=secret`, and `HA_TOKEN` to a Home Assistant token.

```json
[
  { "preset": "sonarr", "url": "https://media.example/sonarr" },
  {
    "preset": "proxmox",
    "url": "https://pve.example:8006",
    "endpoint": "/api2/json/nodes/pve1/status",
    "authEnv": "PVE_READ"
  },
  {
    "preset": "homeassistant",
    "id": "office",
    "label": "Office",
    "url": "https://home.example",
    "authEnv": "HA_TOKEN",
    "endpoint": "/api/states/sensor.office_temperature",
    "fields": [
      {
        "id": "temperature",
        "label": "Temperature",
        "path": "state",
        "unit": "°C"
      }
    ]
  }
]
```

Open `/api/presets` after signing in for the full catalog, endpoint paths, authentication conventions, version notes and field mappings. That route only serves built-in defaults. These are read-only starting points tested with simulated responses. Versions, permissions and pagination affect the actual data returned.

- Use the preset's ID and default environment variable or override `id`, `label`, `authEnv`, `interval`, `endpoint` or the whole `fields` array. Give each instance its own ID. Use an explicit endpoint to replace placeholders like `{node}`. Include the leading slash and any query parameters. Unresolved templates are skipped.
- Store the raw key unless the preset specifies a different encoding. For Basic auth, store the base64 encoding of `username:password`. Deckstarr adds the prefix. For an expiring session token, rotate the value and restart before it expires. A public preset can use a protected proxy by adding authentication fields.
- Keep Docker and administrative APIs behind existing restricted routes. Do not disable TLS checks, logins or other safeguards for a preset. For an unsupported service, or a different authentication scheme, use the full custom configuration below.
- The `keys` field kind counts properties of a JSON object without exposing names or content. Presets and custom sources share all the other kinds and limits below.

## Discover fields

Replace `sonarr` with the source ID from `sources.json`. It defaults to the preset ID. Save a new endpoint with an example field first. The inspector reads the file each time.

| Installation       | Command                                                              |
| ------------------ | -------------------------------------------------------------------- |
| Docker Compose     | `docker compose exec deckstarr ds-search sonarr`                     |
| Plain Docker       | `docker exec deckstarr ds-search sonarr`                             |
| Linux with systemd | `ds-search sonarr`                                                   |
| Kubernetes         | `kubectl -n deckstarr exec deployment/deckstarr -- ds-search sonarr` |

The Docker image includes the inspector. The systemd installer adds the host command and requests sudo when needed. Systemd gives a temporary unprivileged process access to the private configuration.

The command issues one GET to that configured endpoint. It prints suggested field definitions without scalar response values and makes no configuration changes. **Keep the output private.** JSON property names can contain identifiers. The inspector omits common credential names, but cannot recognize every sensitive field. Choose only fields you want to share. Give them stable IDs and labels, put those definitions in the source's `fields` array, and restart Deckstarr. Keep existing field IDs if widgets or rules already use them.

Suggestions cover the current response, skipping null scalars, using the first non-null array item for lists and sampling up to eight nested tuple positions. They stop at 250 fields or 16 levels per path. You can also write paths manually. To inspect a different endpoint, use a separate source ID and the same `authEnv`. Use only read-only requests.

## API integrations

Configure endpoints in the same `sources.json` array as the single metrics below. Restart Deckstarr after changes. Everyone with access to the dashboard can read every configured field, even if no widget shows it. Choose read-only endpoints and least-privilege credentials. Some GET requests have side effects. Never select keys, account details or other sensitive data for display.

For example, to monitor a pool with a response like `{"disks":[{"name":"A","used":12},{"name":"B","used":0}],"healthy":true}`, put the token in the service environment as `POOL_TOKEN` and use this entry.

```json
[
  {
    "id": "pool",
    "label": "Storage",
    "url": "https://storage.example/api/pool",
    "authHeader": "Authorization",
    "authPrefix": "Bearer ",
    "authEnv": "POOL_TOKEN",
    "interval": 30,
    "fields": [
      { "id": "health", "label": "Healthy", "kind": "text", "path": "healthy" },
      {
        "id": "used",
        "label": "Total used",
        "kind": "sum",
        "path": "disks",
        "valuePath": "used",
        "unit": "GiB"
      },
      {
        "id": "drives",
        "label": "Per drive",
        "kind": "list",
        "path": "disks",
        "labelPath": "name",
        "valuePath": "used",
        "unit": "GiB"
      }
    ]
  }
]
```

The server projects all fields from one JSON GET. The browser cannot choose the upstream URL or see the full response. Polling happens on demand at most once every `interval` seconds (2–86400, default 30). The board may refresh more frequently and repeat the last sample. Authentication problems, network failures and invalid responses clear affected values on the next upstream poll. A successful response with a missing field leaves that field unavailable.

- Keep source and field IDs stable, unique within their group and at most 63 characters each. The metric named `pool.used` can be selected for charts and threshold reactions. A malformed field or duplicate field ID invalidates that source.
- Use a complete endpoint URL. Repeat the entry with a different ID to read another endpoint using the same `authEnv`. For a query-only API replace `authHeader` with `authQuery` (for example, `"apikey"`). Upstream access logs may record query credentials. Optional `authPrefix` and `authSuffix` wrap the environment value. Omit all auth fields for a public endpoint.
- Each field uses a dotted `path`, an array of exact keys like `["sensor.name","0"]` for keys containing dots, or `""` for the response root. The default `number` kind accepts finite numbers and decimal strings. Set `scale`, `unit` or a positive `max` for gauges and bars. Use `text` for a string, boolean or number (up to 256 characters).
- For arrays, use `count`, `sum`, `average` or `list`. Use `valuePath` to read a field relative to each item, or omit it for scalar arrays. Lists include up to 50 rows and use `labelPath` or the row number. Aggregates use the whole returned array. A missing or invalid number makes the sum or average unavailable. Empty arrays count and sum to zero, with no average.

## Numeric JSON sources

Use `private/sources.json` with Compose, `/etc/deckstarr/sources.json` with systemd, or the `sources.json` key of the Secret named by `sourcesSecret` with Helm. The file takes an array of objects. This example reads watts from a local meter that returns `{"sensor":{"milliwatts":12750}}`. The widget receives 12.75 W. Replace the example URL with one reachable from the service or container.

```json
[
  {
    "id": "power",
    "label": "Power",
    "url": "http://127.0.0.1:9100/status",
    "path": "sensor.milliwatts",
    "unit": "W",
    "scale": 0.001,
    "max": 100,
    "authHeader": "Authorization",
    "authEnv": "METER_AUTHORIZATION"
  }
]
```

- `id` starts with an ASCII letter. Remaining characters may be letters, digits, underscores or hyphens. Choose a unique ID outside the built-in metric names. The first valid entry for a repeated ID wins.
- `label` is the public widget label. `url` is a complete, preconfigured HTTP or HTTPS endpoint. `path` traverses own JSON properties, using dots between keys and numeric indices for arrays, such as `sensors.0.temperature`. Prototype keys are reserved.
- `unit` defaults to an empty string. `scale` multiplies the number and defaults to 1. `max` optionally provides the display maximum in scaled units. Only finite JSON numbers become readings.
- Omit both authentication fields for a public source. Otherwise set `authHeader` to the header name and `authEnv` to the name of the environment variable containing its entire value, including any required `Bearer ` prefix. Use HTTPS for credentials sent between machines. Keep labels and units suitable for display.

The backend uses GET requests, a 1.8-second deadline and a 2 MiB decoded response limit per request. Redirects, missing credentials, invalid JSON and unavailable values leave the affected reading empty. Malformed configuration files disable custom sources. Invalid entries are skipped individually. The status response exposes the configured ID, label, unit, optional maximum and number.
