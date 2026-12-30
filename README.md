# Deckstarr

Deckstarr puts server readings, shortcuts and service data on a self-hosted dashboard. Compare CPU load across cores, check a Proxmox storage pool or see how many Jellyfin streams are playing.

[Install](#installation) · [Upgrade from v0.1.0](docs/install.md#upgrades) · [Connect services](docs/sources.md) · [Customize your board](docs/board.md) · [Changelog](#changelog)

<img src="docs/assets/dashboard-overview.png" alt="Deckstarr dashboard showing CPU history, memory, storage and Jellyfin streams with a three-tone border" width="1200">

## Installation

Choose Docker Compose, systemd or Helm. You can install [Deckstarr 0.1.1](https://github.com/teelwood/Deckstarr/releases/tag/v0.1.1) without a GitHub account or registry token. See the [full installation guide](docs/install.md) for upgrades and troubleshooting.

After installation, open [http://127.0.0.1:4780](http://127.0.0.1:4780/) and [create your admin password](docs/install.md#first-sign-in).

### Docker Compose

Use Docker with Compose 2.24 or later on Linux AMD64 or ARM64. Run these commands in an empty directory.

```sh
base=https://github.com/teelwood/Deckstarr/releases/download/v0.1.1
arch=amd64  # Use arm64 on 64-bit ARM hosts
curl -fsSL "$base/compose.yaml" -o compose.yaml &&
  curl -fsSLO "$base/deckstarr-linux-$arch.tar.gz" &&
  docker load -i "deckstarr-linux-$arch.tar.gz" &&
  docker compose up -d --wait
```

### Linux with systemd

Use systemd 252 or later, curl and system-wide Node.js 26.

```sh
curl -fsSL https://github.com/teelwood/Deckstarr/releases/download/v0.1.1/install-systemd.sh -o install-systemd.sh &&
  sh install-systemd.sh
```

### Kubernetes with Helm

Use Helm 3.8 or later and kubectl. [Load the matching image on every eligible node](docs/install.md#load-the-release-image) first.

```sh
curl -fsSL https://github.com/teelwood/Deckstarr/releases/download/v0.1.1/deckstarr-0.1.1.tgz -o deckstarr-0.1.1.tgz &&
  helm upgrade --install deckstarr ./deckstarr-0.1.1.tgz --set image.pullPolicy=Never \
    --namespace deckstarr --create-namespace --wait
kubectl -n deckstarr port-forward svc/deckstarr 4780:4780
```

## Documentation

- [Installation, upgrades and troubleshooting](docs/install.md)
- [Themes, widgets, backgrounds and reactions](docs/board.md)
- [Service connections and API fields](docs/sources.md)
- [Releases](https://github.com/teelwood/Deckstarr/releases)

## Changelog

### v0.1.1

- **Service connections.** Test and save connections from the dashboard, add several instances of the same service, or move an existing file source without rebuilding its widgets. The picker suggests detected services and includes local icons. Custom JSON connections support Basic auth, custom headers and query parameters.
- **Proxmox VE.** View physical drives and configured storage separately. A missing reading from one endpoint leaves the others available.
- **Widget editor.** Search readings, preview chart types and compare CPU load by core. Area and column charts can use recent server history. Editing a widget while data is unavailable keeps its saved display.
- **Themes and borders.** Save up to 12 custom themes, give individual widgets their own colors and choose from seven border styles with up to four tones. Preview the result and adjust thickness and corner radius.
- **Reliability and accessibility.** Retry a failed theme save without creating duplicates. Chart previews show the selected colors, keyboard focus follows border edits and compact previews leave the theme name visible.
- **Admin passwords.** New passwords must be 7–128 characters long and include a capital letter and a number or symbol. Existing passwords keep working.

[Download v0.1.1](https://github.com/teelwood/Deckstarr/releases/tag/v0.1.1) · [Upgrade guide](docs/install.md#upgrades)

### v0.1.0

The [first public release](https://github.com/teelwood/Deckstarr/releases/tag/v0.1.0) included the widget board, media and shader backgrounds, service reactions, admin sign-in and 92 service presets. It introduced standalone downloads for Docker Compose, systemd and Helm.
