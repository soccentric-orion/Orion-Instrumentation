# Orion-Instrumentation

## Overview

Orion-Instrumentation is a C++17 on-device management and observability suite for embedded Linux, with the `istate` hub daemon and nine spoke daemons communicating over gRPC on Unix sockets. It includes its own Yocto layer and tests.

## How it fits

![How Orion-Instrumentation fits in](docs/diagrams/system.drawio.svg)

Orion-OS includes its `yocto/` layer through kas, but does not yet add the package to an image. No other connection to an Orion repository was confirmed.

## Getting started

See [Getting started](docs/getting-started.md).

Background: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
