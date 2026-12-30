# Connect services to Deckstarr

## Connect in the dashboard

Open **Edit layout → Add widget → Integrations**. Choose a service, enter its base URL as reachable from Deckstarr and paste a read-only key if required. Include any proxy prefix. Choose **Test and connect**, then pick a field to add a widget. Changes take effect immediately. Anyone signed in as admin can see the readings and manage connections.

<img src="assets/integrations.png" alt="Deckstarr Integrations panel showing a connected Sonarr service and its readings" width="340">

When you open **Integrations**, Deckstarr checks public status endpoints for Jellyfin, Nextcloud, Immich, Home Assistant, Prometheus, Sonarr, Radarr, Prowlarr, Lidarr and Readarr. Detected services appear first. Verify the suggested address before entering a key. Detection never sends a saved key or connects a service automatically.

Deckstarr checks the service’s lowercase DNS name on the server network, the dashboard’s private IPv4 address when opened by IP, and any existing Jellyfin base URL. The checks use default HTTP ports and cache results for a minute. Docker service names usually work on a shared network. For other containers, proxy prefixes, custom ports, HTTPS or services without public status endpoints, choose the preset and enter the URL directly.

### Add another instance

In **Integrations**, select the **+** button beside a connected service (**Add another**) and give the second instance a unique source ID. Use its own address and key. You can now select readings from each instance separately. Use the settings button beside a connection to update its key or disconnect it. Disconnecting keeps the widgets in your layout.

### Move an existing file source

1. Keep the current entry in `sources.json` and its environment variables while you test the move.
2. In **Integrations**, select the settings button beside the file source. For example, **Move Sonarr to dashboard** opens the connection form with the service URL filled in. Re-enter the credential if required and choose **Test and connect**.
3. Check the readings in the existing widgets. The dashboard connection takes over the same source ID immediately. If you disconnect it, the original file entry takes over again as long as it is still configured.

### Connect a custom JSON API

Select **Custom JSON API**, enter a unique source ID and configure the field paths. Choose **None**, **Bearer token**, **X-Api-Key**, **Basic auth**, **Custom header** or **Query parameter** to match the API. For Basic auth in the dashboard, enter `username:password`. For a custom header or query parameter, enter its name and any required prefix or suffix. Prefer a header when the service supports it, since query parameters can appear in access logs.

Use HTTPS to protect the dashboard and service credentials. Keys are stored in plaintext in the server’s private `connections.json` beside `admin.json`. Restrict access to that directory and its backups. Connection settings are separate from browser layouts. Resetting the admin password preserves the connections.

## Proxmox storage

For Proxmox VE enter the node name and an audit token in the form `user@realm!tokenid=secret`. For a cluster-issued certificate, expand **Use a private cluster CA** and paste the public certificate from `/etc/pve/pve-root-ca.pem`. Use the node hostname on the certificate. Deckstarr limits this trust to the Proxmox connection.

The **Proxmox VE** preset reads the node status from `/api2/json/nodes/<node>/status` and adds two companion lists. Enter the Proxmox host's reachable HTTPS base URL and the node name. A Docker container inside a Proxmox container can use this same connection to read the host's inventory from Proxmox.

Add **Physical drives** for the node's device paths, models and drive capacities. Add **Configured storage** for used, total and free capacity reported for each storage ID. A drive can contain several configured storages, and a storage can span several drives or use a remote server. The two lists use the same connection as CPU and memory. Each remains usable if another endpoint fails.

Use a read-only API token with `Sys.Audit` on `/nodes/<node>` and `Datastore.Audit` on `/storage/<id>` for each storage ID you want to see. Proxmox lists only the storage IDs visible to the token. An em dash indicates an unavailable capacity. [Proxmox API reference](https://pve.proxmox.com/pve-docs/api-viewer/).

## Optional file setup

File definitions remain available and keep their credentials until you move a source into the dashboard. To manage sources through files, open **Manual file setup** and copy the configuration into the array in `sources.json`. Store credentials in the server environment.

| Install | Settings and credentials       | Source definitions                                        | Apply changes                                                                                                                                      |
| ------- | ------------------------------ | --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Compose | `.env` beside `compose.yaml`   | `private/sources.json`                                    | `docker compose up -d --force-recreate`                                                                                                            |
| systemd | `/etc/deckstarr/deckstarr.env` | `/etc/deckstarr/sources.json`                             | `sudo systemctl restart deckstarr`                                                                                                                 |
| Helm    | Secret named by `envSecret`    | `sources.json` key in the Secret named by `sourcesSecret` | Pass the Secret names to Helm on install or upgrade. For updated Secret contents, run `kubectl -n deckstarr rollout restart deployment/deckstarr`. |

For Helm, [create the integration Secrets](install.md#integration-secrets-and-ingress) and include them in your saved values. For Compose, ensure the container user (UID 1000) can read `private/sources.json`. Keep keys, private files and Secrets out of Git.

Reopen **Integrations** and choose a field. Use **Customize endpoint and fields** to change what Deckstarr reads or [discover fields](#discover-fields) on a configured endpoint.

## Local readings

CPU and memory describe the environment visible to the server process. Disk use refers to the filesystem containing the app. A container or VM may report different readings from the physical host.

`CPU cores in use` counts logical cores with more than 5% utilization in the interval between samples. `Per-core load` lists the utilization of each logical core for comparison bars. Both become unavailable when the core count changes between samples. `RAM used` and `RAM total` report GiB alongside the memory percentage.

The status endpoint shares samples across tabs for two seconds. Its `history` array contains up to 60 earlier samples from the past two minutes, oldest first, for the built-in numeric readings (CPU, memory, disk, uptime, core counts, RAM and disk capacities). Opening the dashboard restores those series so area and column charts have history immediately. Missing readings have a JSON value of `null`. CPU and core utilization need elapsed CPU ticks between measurements.

## Jellyfin

Connect Jellyfin in the dashboard for library fields and the built-in active stream count. A saved dashboard connection takes precedence for the built-in widget even when `JELLYFIN_URL` is set in the environment, so you can manage it without editing or restarting Docker files. Without a saved connection, an explicit `JELLYFIN_URL` takes precedence for the built-in widget. With that setting, add `JELLYFIN_API_KEY` in the environment for streams or omit the key for availability only. The browser receives the server origin, connectivity state and aggregate count. A session counts when it has a now-playing item and playback is unpaused. Zero indicates an authenticated response with no playing sessions. An unreachable service is offline. A rejected key or unexpected response produces an error state. [Jellyfin system API](https://typescript-sdk.jellyfin.org/classes/generated-client.SystemApi.html) and [Jellyfin session model](https://typescript-sdk.jellyfin.org/interfaces/generated-client.SessionInfoDto.html).

## Service presets

Prefer the **Integrations** picker for new connections; it works in the app without file edits or restarts. The file setup below is optional and useful for automation or custom endpoints. Add entries to the same `sources.json` array shown below. For a preset, use the server's **base URL**, including any reverse proxy prefix. Set keys in the server environment and restart Deckstarr. For example, set `SONARR_KEY` to a Sonarr API key, `PVE_READ` to a Proxmox token in the form `user@realm!tokenid=secret`, and `HA_TOKEN` to a Home Assistant token.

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

For most APIs, choose **Custom JSON API** in the Integrations picker and paste the credential in the app. The optional file configuration below configures endpoints in the same `sources.json` array as the single metrics below. Restart Deckstarr after file changes. Everyone with access to the dashboard can read every configured field, even if no widget shows it. Choose read-only endpoints and least-privilege credentials. Some GET requests have side effects. Never select keys, account details or other sensitive data for display.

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

The server projects all custom fields from one JSON GET. Only the chosen fields reach the browser. Dashboard settings cannot redirect file-managed requests or reuse their credentials. Polling happens on demand at most once every `interval` seconds (2–86400, default 30). The board may refresh more frequently and repeat the last sample. Authentication problems, network failures and invalid responses clear affected values on the next upstream poll. A successful response with a missing field leaves that field unavailable. Every projected field—number, text, count, keys, list, sum or average—uses the same widget data object with its source and display capabilities, so a widget can switch among the views that fit the field's shape.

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
