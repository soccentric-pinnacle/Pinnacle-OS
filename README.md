# Pinnacle-OS

Yocto build system for the Pinnacle Linux image on NXP i.MX 93.

Pinnacle-OS uses [kas](https://kas.readthedocs.io) in a Docker container to build flashable images and cross-compilation SDKs for the FRDM-IMX93 board. Your host needs Docker and Make, not a Yocto setup.

## Features

- Production and validation images from one command
- A/B system partitions
- SDK and extensible SDK (eSDK), as installers or Docker images
- SWUpdate packaging (incomplete, see [Status](#status))

## Status

The build configuration is complete, but no build, boot or update result on real hardware is recorded in this repository. Treat images as development builds.

Known gaps:

- **OTA packages are not installable yet.** `make swu` leaves the kernel and device tree placeholders in `sw-description` unfilled.
- **Slot selection in the bootloader is incomplete**, so automatic recovery from a failed update cannot be relied on (see the [overview](docs/overview.md)).
- **Instrumentation is not in the image.** Its recipe does not list this board's machine (`imx93-11x11-lpddr4x-frdm`) as compatible.
- **Builds are not reproducible yet.** meta-pinnacle and Pinnacle-Instrumentation follow `master` instead of a commit, so two builds can use different sources.

## Supported boards

| Board | Yocto machine | Hardware |
|---|---|---|
| `frdm-imx93` (default) | `imx93-11x11-lpddr4x-frdm` | NXP FRDM-IMX93 |

Building accepts the NXP/Freescale end-user licence (`ACCEPT_FSL_EULA` in `kas/common.yaml`).

## Quick start

You need:

- A Linux host with Docker (usable without `sudo`), GNU Make, Git and curl
- `bmaptool` to flash the image (package `bmap-tools` on Ubuntu)
- Plenty of free disk space: a Yocto build can take 100 GB or more
- Network access; the first build downloads all sources and takes hours
- A card or disk of 32 GB or more

```bash
git clone https://github.com/soccentric-pinnacle/Pinnacle-OS.git
cd Pinnacle-OS
make setup          # check Docker and add missing plugins
make build frdm-imx93
```

Find the name of your card or disk with `lsblk`, then write the production image to it. **This erases the device.**

```bash
make flash frdm-imx93 DEVICE=/dev/sdX
```

Images are also copied to `deploy/images/frdm-imx93_<timestamp>/`.

## Images

| Image | Use |
|---|---|
| `pinnacle-image-production` | For products; no validation client |
| `pinnacle-image-ivv` | Adds Pinnacle-Client for verification and validation |

Both images include Pinnacle-HAL, WebConfig and an SSH server. `make build` builds both. To build one, add `IMAGE_TARGET=pinnacle-image-production`.

### Logging in

The `pinnacle` account is locked and has no password. Add an SSH key to log in.

### Disk layout

| # | Label | Size | Purpose |
|---|---|---|---|
| 1 | `boot` | 512 MiB | Kernel, device tree and boot configuration |
| 2 | `rootfs-a` | 8 GiB | System slot A, active after flashing |
| 3 | `rootfs-b` | 8 GiB | System slot B, written by updates |
| 4 | `home` | 512 MiB | User data, kept by updates |

## Commands

| Command | Purpose |
|---|---|
| `make build frdm-imx93` | Build and deploy the images (`make image` is the same) |
| `make rebuild-image frdm-imx93` | Clean the image recipe and build again |
| `make shell frdm-imx93` | Open a BitBake shell in the build container |
| `make sdk frdm-imx93` | Build the SDK installer into `deploy/sdk/` |
| `make esdk frdm-imx93` | Build the eSDK installer into `deploy/esdk/` |
| `make sdk-image frdm-imx93` | Build the SDK and a Docker image that contains it |
| `make clean` | Remove `build/` |
| `make clean-all` | Remove `build/` and the download and build caches |
| `make help` | List every target |

The board name is optional and defaults to `frdm-imx93`. `make completion` adds tab completion to Bash.

## Testing

There is no automated test suite here; `make test` and `make lint` only print a notice. `make test-wiring` is expected to fail until the Instrumentation recipe supports this board.

## Repository layout

| Path | Contents |
|---|---|
| `kas/` | Board file, shared configuration and layer sources |
| `docker/` | Build, SDK and eSDK containers |
| `scripts/` | Update signing |
| `feature/` | Feature and layout notes |

`build/`, `deploy/`, `downloads/`, `sstate-cache/` and the checked-out layers are created by the build and are not committed.

## How it fits

![How Pinnacle-OS fits in](docs/diagrams/system.drawio.svg)

The kas configuration pulls in [meta-pinnacle](https://github.com/soccentric-pinnacle/meta-pinnacle) for the Pinnacle image and applications, NXP's [meta-imx](https://github.com/nxp-imx/meta-imx) for board support, and the Yocto layer from [Pinnacle-Instrumentation](https://github.com/soccentric-pinnacle/Pinnacle-Instrumentation).

## Documentation

- [Getting started](docs/getting-started.md)
- [Project summary and feature status](docs/overview.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
