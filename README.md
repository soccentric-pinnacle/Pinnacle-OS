# Pinnacle-OS

## Overview

Pinnacle-OS is the Yocto/kas build and release repository for the Pinnacle embedded Linux image. The default board is the FRDM i.MX93, and builds run in Docker on a Linux host.

## How it fits

![How Pinnacle-OS fits in](docs/diagrams/system.drawio.svg)

Its kas configuration pulls in the meta-pinnacle layer and the Yocto layer from Pinnacle-Instrumentation.

## Getting started

See [Getting started](docs/getting-started.md).
Project background: [overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
