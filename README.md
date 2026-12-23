# Deckstarr

Deckstarr is a self-hosted dashboard for your homelab. Put server readings, shortcuts and service data on one page. Track a Sonarr queue, show active Jellyfin streams or play a short animation when a server comes back online.

[Install](#install) · [First login](#first-login) · [Connect services](#connect-services) · [Customize your board](docs/board.md) · [Upgrade](docs/install.md#upgrades)

## Install

Choose one method. [Deckstarr 0.1.0](https://github.com/teelwood/Deckstarr/releases/tag/v0.1.0) is the first public release. You can download and install it without a GitHub account or registry token. After installation, [set your own admin password](#first-login).

| You run                         | Start here                     | What it fetches                      |
| ------------------------------- | ------------------------------ | ------------------------------------ |
| Docker on Linux                 | [Compose](#docker-compose)     | A prebuilt AMD64 or ARM64 image      |
| A Linux host without containers | [systemd](#linux-with-systemd) | A prebuilt runtime and service files |
| Kubernetes                      | [Helm](#kubernetes-with-helm)  | A chart and its matching image       |

### Docker Compose

Use Docker with Compose 2.24 or later on Linux AMD64 or ARM64. In an empty directory, set the architecture below for your host and run the commands. The image archive can be removed after loading.

```sh
base=https://github.com/teelwood/Deckstarr/releases/download/v0.1.0
arch=amd64  # Use arm64 on 64-bit ARM hosts
curl -fsSL "$base/compose.yaml" -o compose.yaml &&
  curl -fsSL "$base/deckstarr-linux-$arch.tar.gz" -o deckstarr-image.tar.gz &&
  docker load -i deckstarr-image.tar.gz &&
  docker compose up -d --wait
```

### Linux with systemd

Use systemd 252 or later, curl and system-wide Node.js 26. The [installer](docs/install.md#install-directly-from-github) checks the runtime archive’s SHA-256 before using `sudo` to install and start Deckstarr.

```sh
curl -fsSL https://github.com/teelwood/Deckstarr/releases/latest/download/install-systemd.sh -o install-systemd.sh &&
  sh install-systemd.sh
```

### Kubernetes with Helm

Use Helm 3.8 or later and kubectl. Check the cluster with `kubectl config current-context`. [Load the matching image on every eligible node](docs/install.md#load-the-release-image) before installing the chart. Keep the port forward running.

```sh
curl -fsSL https://github.com/teelwood/Deckstarr/releases/download/v0.1.0/deckstarr-0.1.0.tgz -o deckstarr-0.1.0.tgz &&
  helm upgrade --install deckstarr ./deckstarr-0.1.0.tgz --set image.pullPolicy=Never \
    --namespace deckstarr --create-namespace --wait
kubectl -n deckstarr port-forward svc/deckstarr 4780:4780
```

## First login

Open [http://127.0.0.1:4780](http://127.0.0.1:4780/) on the host or through a [private port forward](docs/install.md#open-the-dashboard). If you see **Sign in as admin**, use your existing password.

1. On **Set up admin**, get the one-time code from the running instance. Use a second terminal if you’re forwarding a port.

   | Installation | Command                                                                               |
   | ------------ | ------------------------------------------------------------------------------------- |
   | Compose      | `docker compose exec deckstarr cat /var/lib/deckstarr/setup-code`                     |
   | systemd      | `sudo cat /var/lib/deckstarr/setup-code`                                              |
   | Helm         | `kubectl -n deckstarr exec deployment/deckstarr -- cat /var/lib/deckstarr/setup-code` |

2. Paste the code, enter a unique password of 15–128 characters twice and select **Create password**. Keep the code private. A restart before setup replaces it.

Deckstarr has one account, `admin`. Open **Admin account** to change your password or sign out. If you forget your password, follow [admin recovery](docs/install.md#admin-recovery).

## Connect services

1. Open **Edit layout → Add widget → Integrations**. Search the 92 presets by service or field, or choose **Custom JSON API**.
2. Add the configuration to the server’s `sources.json` array. Replace the example URL and set any API key in the server environment. [See file locations and examples](docs/sources.md).
3. Apply the settings, reopen **Integrations** and pick a field. For other readings, [use `ds-search`](docs/sources.md#discover-fields) to inspect the configured endpoint.

For the built-in Jellyfin widget, set `JELLYFIN_URL` to check availability. Add `JELLYFIN_API_KEY` to show active streams.

## Make the board yours

Open **Themes** to preview Deckstarr, Dark or Light. Use **Edit layout** to arrange widgets, **Background** to add an image, video or shader, and **Reactions** to respond to changes in your services. The [board guide](docs/board.md) covers mobile layouts, motion controls and [writing a background](docs/board.md#write-a-background).

The server stores the admin account and integration settings. Your browser stores the layout, reactions and media for the exact address you use. Switching from an IP address to a hostname opens a separate board. Clearing site data erases the local board.

[Install and troubleshoot](docs/install.md) · [Releases](https://github.com/teelwood/Deckstarr/releases)
