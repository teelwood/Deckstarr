# Install and maintain Deckstarr

Pick [Docker Compose](#docker-compose), [Linux with systemd](#linux-with-systemd) or [Kubernetes with Helm](#kubernetes-with-helm). All three use [public releases](https://github.com/teelwood/Deckstarr/releases). You can install without a GitHub account, access token or registry login. Create your own Deckstarr admin password on first use.

| Task                   | Where to go                                                                               |
| ---------------------- | ----------------------------------------------------------------------------------------- |
| Start using the board  | [Open the dashboard](#open-the-dashboard) and [create the admin password](#first-sign-in) |
| Connect a service      | [Configure data sources](sources.md)                                                      |
| Update an installation | [Upgrades](#upgrades)                                                                     |
| Troubleshoot           | [Admin recovery](#admin-recovery) and [access and data](#access-and-data)                 |

## Verify a download

To check installer files before use, download [SHA256SUMS](https://github.com/teelwood/Deckstarr/releases/download/v0.1.1/SHA256SUMS) from the same release as the files. In that directory, run `sha256sum --ignore-missing -c SHA256SUMS` and check that each file you downloaded reports `OK`.

## Open the dashboard

The web UI and API share port 4780. Compose and systemd listen on the host’s loopback address by default. On that host, open [http://127.0.0.1:4780/](http://127.0.0.1:4780/). For a remote Linux server, run this on your computer with your SSH username and server name, then open the same address locally.

```sh
ssh -N -L 4780:127.0.0.1:4780 user@server
```

For Kubernetes, use the [kubectl port forward](#load-the-release-image). Keep the forwarding terminal open. For permanent access, serve Deckstarr at the root of its own HTTPS hostname and [preserve the Host header](#access-and-data).

## First sign-in

On **Set up admin**, select **Where’s my setup code?** for the commands below. This also applies to upgrades from a version without sign-in. Enter the current code and your new password twice, then choose **Create password**. Restarting before setup generates a new code. After setup the code expires and you can sign in as `admin`.

<img src="assets/admin-setup.png" alt="Deckstarr first-run admin setup form" width="360">

| Runtime      | Read the code                                                                         |
| ------------ | ------------------------------------------------------------------------------------- |
| Compose      | `docker compose exec deckstarr cat /var/lib/deckstarr/setup-code`                     |
| Plain Docker | `docker exec deckstarr cat /var/lib/deckstarr/setup-code`                             |
| systemd      | `sudo cat /var/lib/deckstarr/setup-code`                                              |
| Helm         | `kubectl -n deckstarr exec deployment/deckstarr -- cat /var/lib/deckstarr/setup-code` |

Use your actual container name, namespace and deployment name. Keep the code private. Never put it or a password in a URL, environment file or source configuration.

**Admin account** in the toolbar lets you change the password or sign out. Use a unique password of 7–128 characters with at least one capital letter and one number or symbol. Five failed attempts within one minute temporarily limit new attempts for this account. Sessions expire after 12 hours or when the server restarts. A password change replaces the current session and signs out all others.

## Admin recovery

Recovery requires host access. If you expected an existing account but see setup instead, first check that the right data volume is mounted. To reset a forgotten password, restrict access to the service, move the old `admin.json` aside and restart. Use a different backup name if `admin.previous` already exists.

| Runtime      | Move the old credential                                                                                                | Restart                                                     |
| ------------ | ---------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Compose      | `docker compose exec deckstarr mv /var/lib/deckstarr/admin.json /var/lib/deckstarr/admin.previous`                     | `docker compose restart deckstarr`                          |
| Plain Docker | `docker exec deckstarr mv /var/lib/deckstarr/admin.json /var/lib/deckstarr/admin.previous`                             | `docker restart deckstarr`                                  |
| systemd      | `sudo mv /var/lib/deckstarr/admin.json /var/lib/deckstarr/admin.previous`                                              | `sudo systemctl restart deckstarr`                          |
| Helm         | `kubectl -n deckstarr exec deployment/deckstarr -- mv /var/lib/deckstarr/admin.json /var/lib/deckstarr/admin.previous` | `kubectl -n deckstarr rollout restart deployment/deckstarr` |

Wait for the replacement process, reload the page, and repeat [first sign-in](#first-sign-in). Keep the backup private and remove it after verifying access. This leaves integration settings and browser boards intact. An unreadable or invalid credential file stops startup. Restore a known good backup or use the same recovery procedure on the mounted volume.

## Upgrades

Back up your integration settings, credentials and admin storage first. Keep the same browser profile and URL to see your saved board.

| Method  | Update                                                                                 | Keep                                                           |
| ------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Compose | [Load the new image and replace the release file](#upgrade-or-roll-back)               | Project name, directory, `.env`, `private/` and `admin` volume |
| systemd | [Run the release installer again](#install-directly-from-github)                       | `/etc/deckstarr/` and `/var/lib/deckstarr/`                    |
| Helm    | [Import the new image and upgrade the chart](#load-the-release-image) with your values | Release name, namespace, Secrets and admin claim               |

If you see **Set up admin** after an upgrade and already had an account, check the mounted storage before creating a new one.

### From v0.1.0 to v0.1.1

1. Back up the server data directory and service configuration. Keep the existing volume or claim when you update. **Do not clear browser storage.** The board, media, themes and layout belong to your browser profile and dashboard address.
2. Use the matching v0.1.1 files for your installation method above. For Helm, load the new image on eligible nodes before upgrading the chart. Keep the same project name for Compose or release name and namespace for Helm.
3. Reopen the same URL and sign in with your existing password. Check a service widget and a system reading. The short chart history fills in again after the server restarts.

Your existing `sources.json` can stay in place. To manage a service in the dashboard, [move one source at a time](sources.md#move-an-existing-file-source). A saved Jellyfin connection takes precedence over `JELLYFIN_URL` for the built-in widget. Dashboard-managed keys are stored in plaintext alongside the admin file, so restrict access to that directory and its backups.

## Docker Compose

### Install from a GitHub Release

Use Docker with Compose 2.24 or later on Linux AMD64 or ARM64. Use an empty directory. Run `uname -m` on the Docker host. Set `arch=amd64` for `x86_64` or `arch=arm64` for `aarch64`. You can also transfer the two files to an offline machine and run just the Docker commands.

```sh
base=https://github.com/teelwood/Deckstarr/releases/download/v0.1.1
arch=amd64  # Use arm64 on 64-bit ARM hosts
curl -fsSL "$base/compose.yaml" -o compose.yaml &&
  curl -fsSLO "$base/deckstarr-linux-$arch.tar.gz" &&
  docker load -i "deckstarr-linux-$arch.tar.gz" &&
  docker compose up -d --wait
docker compose ps
```

The file pins the image version. It uses the locally loaded image. If Docker reports that the image is missing, check the tag and confirm you loaded the matching archive. Open [Deckstarr](http://127.0.0.1:4780/) on the host and [create your password](#first-sign-in).

### Upgrade or roll back

From your existing Compose project directory, download the matching files into a separate folder. For rollback, substitute the previous tag. Choose `arm64` for a 64-bit ARM host.

```sh
base=https://github.com/teelwood/Deckstarr/releases/download/v0.1.1
arch=amd64
(
  set -e
  mkdir -p upgrade
  cd upgrade
  curl -fsSLO "$base/deckstarr-linux-$arch.tar.gz"
  curl -fsSLO "$base/compose.yaml"
  curl -fsSLO "$base/SHA256SUMS"
  sha256sum --ignore-missing -c SHA256SUMS
  docker load -i "deckstarr-linux-$arch.tar.gz"
) &&
  docker compose -f upgrade/compose.yaml --project-directory . config --quiet &&
  diff -u compose.yaml upgrade/compose.yaml
```

Check that the image and Compose file both report `OK`. The diff shows what changed. Carry any local edits into `upgrade/compose.yaml`, then run `cp upgrade/compose.yaml compose.yaml` and `docker compose up -d --wait`.

**Keep the admin volume.** Running `docker compose down -v` deletes the admin account and saved dashboard connections.

### LAN and integration settings

By default only the Docker host can open [the board](http://127.0.0.1:4780/). To use the LAN, set the Docker host's actual IPv4 address in a file named `.env` beside `compose.yaml`. For example, on a host at `192.168.1.20` use

```dotenv
DECKSTARR_BIND=192.168.1.20
DECKSTARR_ALLOWED_HOSTS=board.home.arpa
PORT=4780
```

Run `docker compose up -d --force-recreate`. The LAN address replaces the loopback binding. Use the selected address when testing connectivity. The DNS name is optional and must resolve separately. Compose maps the host address and port to the container’s internal port 4780. For a reverse proxy on the same machine, keep the loopback default and set only the hostname that the proxy passes in `Host`. Use HTTPS when connecting remotely.

Add services in the dashboard with **Edit layout → Add widget → Integrations**; no file edits or container restart are needed. For optional file-managed sources, add integration variables to `.env` and place sources in `private/sources.json`. The directory is mounted read-only. Allow UID 1000 to read the file. Recreate after changing file configuration. Run `docker compose logs -f deckstarr` for logs. Run `docker compose down` to remove the service.

### Plain Docker

After loading the [release image](#install-from-a-github-release), you can also run it without Compose. This example stores the admin account in a named volume.

```sh
docker run -d --pull never --name deckstarr --restart unless-stopped --read-only --cap-drop ALL \
  -v deckstarr-admin:/var/lib/deckstarr \
  --security-opt no-new-privileges -p 127.0.0.1:4780:4780 ghcr.io/teelwood/deckstarr:v0.1.1
```

## Linux with systemd

Use a Linux host with systemd 252 or later, sudo, curl, GNU coreutils, tar, gzip and system-wide Node.js 26 in `/usr/bin` or `/usr/local/bin`. A Node installation inside a home directory is unavailable to the service.

### Install directly from GitHub

Run these commands as your regular user in an empty directory to install or upgrade to the latest release.

```sh
curl -fsSL https://github.com/teelwood/Deckstarr/releases/latest/download/install-systemd.sh -o install-systemd.sh &&
  sh install-systemd.sh
```

To review a specific version first, download its installer and read it. Substitute your desired tag for `v0.1.1`.

```sh
curl -fsSL https://github.com/teelwood/Deckstarr/releases/download/v0.1.1/install-systemd.sh -o install-systemd.sh &&
  cat install-systemd.sh
```

Run `sh install-systemd.sh` only if you trust the release. The script downloads the matching archive into a temporary directory and checks its SHA-256 before extraction. Both files come from the same release, so this check detects corruption. Only the local installation uses `sudo`. The temporary files are removed when the script exits.

Check `systemctl status deckstarr` and open [Deckstarr](http://127.0.0.1:4780/) for [first sign-in](#first-sign-in).

### Service settings and upgrades

The installer enables startup at boot and starts the service under a temporary unprivileged systemd identity. It installs the runtime under `/opt/deckstarr` without npm dependencies. Systemd reads the root-only files below and provides a private copy of the JSON to the service.

- Edit `/etc/deckstarr/deckstarr.env` with `sudoedit`. Use the [LAN example](#lan-and-integration-settings) to listen on a specific address, or leave the loopback default for a local reverse proxy. Use a port above 1023. Add Jellyfin and other integration variables here only if you use file-managed sources; otherwise manage connections in the dashboard.
- Optional: put a JSON array in `/etc/deckstarr/sources.json` for file-managed sources. Leave it as `[]` to disable custom metrics from files.

After editing, run `sudo systemctl restart deckstarr`. Check `journalctl -u deckstarr -n 50` and point the health check at the configured IP and port. Use `sudo systemctl stop deckstarr` or `sudo systemctl start deckstarr` to control it.

To upgrade, repeat the release download and install commands. The installer preserves both configuration files and switches the `current` symlink to a new release directory. For rollback, point that symlink at the previous release with `sudo ln -sfn /opt/deckstarr/release.XXXXXXXX /opt/deckstarr/current` using the actual old directory name, then restart the service. Older release directories can be removed after checking the new version.

The installer links `/usr/local/bin/ds-search` to the current release for [field discovery](sources.md#discover-fields). If an unrelated command already occupies that path, use `/opt/deckstarr/current/ds-search` instead.

To uninstall, run `sudo systemctl disable --now deckstarr`, remove `/etc/systemd/system/deckstarr.service`, run `sudo systemctl daemon-reload` and remove the application directory `/opt/deckstarr`. Remove the `/usr/local/bin/ds-search` symlink only if it points to `/opt/deckstarr/current/ds-search`. Keep `/etc/deckstarr` if you want to reuse the configuration.

## Kubernetes with Helm

Use Helm, kubectl and a cluster with a default storage class or matching pre-provisioned volume. The chart creates a single Deployment, a ClusterIP Service and a 64 MiB ReadWriteOnce claim for the admin account. It keeps the claim on uninstall. Upgrades replace the pod before mounting the claim in its successor, briefly interrupting service. The image runs as a non-root user with a read-only root filesystem.

### Load the release image

Use Helm 3.8 or later. Check the cluster with `kubectl config current-context` and the node architectures with `kubectl get nodes -L kubernetes.io/arch`. Download the matching [AMD64](https://github.com/teelwood/Deckstarr/releases/download/v0.1.1/deckstarr-linux-amd64.tar.gz) or [ARM64](https://github.com/teelwood/Deckstarr/releases/download/v0.1.1/deckstarr-linux-arm64.tar.gz) archive. Install it on every node that can run Deckstarr. The image name includes `ghcr.io` as a local tag. The commands below disable registry pulls.

- **kind** — Run `docker load -i deckstarr-linux-amd64.tar.gz` and then `kind load docker-image ghcr.io/teelwood/deckstarr:v0.1.1` for the default cluster. Use `--name` for a named cluster.
- **containerd** — On each node, run `gzip -dc deckstarr-linux-amd64.tar.gz | sudo ctr -n k8s.io images import -`. For K3s use `sudo k3s ctr -n k8s.io images import -` on the right side of the pipe.
- **Other clusters** — Import the matching archive with the node runtime’s image import tool. Loading it on your workstation alone does not make it available on remote nodes.

Substitute the ARM64 filename for ARM nodes. Use the same release for the chart and the image. Helm creates the namespace if needed.

```sh
curl -fsSL https://github.com/teelwood/Deckstarr/releases/download/v0.1.1/deckstarr-0.1.1.tgz -o deckstarr-0.1.1.tgz &&
  helm upgrade --install deckstarr ./deckstarr-0.1.1.tgz --set image.pullPolicy=Never \
    --namespace deckstarr --create-namespace --wait
kubectl -n deckstarr port-forward svc/deckstarr 4780:4780
```

Open [Deckstarr](http://127.0.0.1:4780/) while the forward runs. Use another terminal for [first sign-in](#first-sign-in). For upgrades, import the new images first, use that release’s chart file and include your values with `-f`. Keep the release name and namespace to retain the admin account.

### Integration Secrets and Ingress

For optional file-managed integrations, put `KEY=value` lines such as `JELLYFIN_URL` and `JELLYFIN_API_KEY` in `private/integrations.env` and the [source definitions](sources.md) in `private/sources.json`. Otherwise add service connections in the dashboard. Keep credentials out of Helm values and Git. Create the Secrets in the release namespace.

```sh
kubectl -n deckstarr create secret generic deckstarr-env --from-env-file=private/integrations.env
kubectl -n deckstarr create secret generic deckstarr-sources --from-file=private/sources.json
```

Save the following settings in `~/deckstarr-values.yaml`. Omit names for Secrets you don’t use. Omit the entire `ingress` section unless you have a matching controller, DNS, TLS and access restrictions. If you already have a values file, add only the new settings without replacing your other settings.

```yaml
envSecret: deckstarr-env
sourcesSecret: deckstarr-sources
ingress:
  enabled: true
  className: nginx
  host: board.home.arpa
  tlsSecret: board-tls
```

Apply the saved values on each install and upgrade. Use the chart file that matches the image loaded on the nodes.

```sh
helm upgrade --install deckstarr ./deckstarr-0.1.1.tgz --set image.pullPolicy=Never -n deckstarr -f ~/deckstarr-values.yaml --wait
kubectl -n deckstarr get pods,svc,ingress
```

The chart adds its Service names and enabled Ingress hostname to the allowed hosts. For direct NodePort or LoadBalancer access, set `service.type` and list the browser-facing IPs or names in `allowedHosts`. Adjust `service.port` for a different Service port. Run `helm show values ./deckstarr-0.1.1.tgz` to see all defaults.

After changing external Secrets or reloading the same local image tag, run `kubectl -n deckstarr rollout restart deployment/deckstarr`. If you maintain your own image, change the image tag in your values file and rerun Helm. Use `kubectl -n deckstarr logs deployment/deckstarr` for logs. An `ErrImageNeverPull` event means the selected node lacks the image. Use `helm uninstall deckstarr -n deckstarr` to remove the release. Separately created Secrets remain in the namespace.

## Access and data

- **Access.** Sign-in protects the board, readings and preset catalog. Restrict network access to trusted clients and use an HTTPS reverse proxy on a dedicated hostname. Preserve the browser's original Host header including any nondefault port. Plain HTTP exposes passwords and cookies to the network. Keep the backend port private.
- **Account and connection storage.** The server stores the salted Argon2id password hash in `/var/lib/deckstarr/admin.json` and dashboard-managed API keys in plaintext in `connections.json` alongside it. Protect the directory and its backups. Compose uses the `admin` volume, systemd uses its state directory and Helm uses its claim. Set `DECKSTARR_DATA_DIR` to override the directory, always outside `dist/`. Run one process per directory. Removing the volume resets the account and removes dashboard connections.
- **HTTP 403.** List the hostnames or IP addresses typed in the browser in `DECKSTARR_ALLOWED_HOSTS`, separated by commas without protocols, ports or paths. Use brackets for IPv6 literals. Loopback names and specific bind addresses work automatically. A wildcard bind does not allow arbitrary DNS names. The Host check is independent of client access controls.
- **Readings.** Add services in the dashboard with **Edit layout → Add widget → Integrations**; no file edits or restart are required. See [data sources](sources.md) for optional file-managed Jellyfin and custom JSON configuration. Keep API keys and source files private. In a container, use an address reachable from the container for integrations. Its loopback points to itself. Built-in metrics describe the environment visible to Node, which can differ from the physical host.
- **Storage.** The board, reactions and media stay in the browser profile for that exact scheme, hostname and port. A different address opens separate storage. Signing out leaves that local data in place. Use separate browser profiles on shared devices. Keep a backup of your integration configuration. Restarting the service clears the short in-memory metric history.
- **Checks.** `GET /healthz` responds without a login. After signing in, use `/api/status` to inspect readings. An offline integration does not cause a restart.
