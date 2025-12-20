# phos - Universal Log Colorizer

phos aggregates and colorizes logs from all your DAppNode packages in one place.

## Quick Start

1. Open the phos UI at [http://phos.dappnode:8080](http://phos.dappnode:8080)
2. Select a container from the dropdown
3. Watch colorized logs stream in real-time

## Features

- **Auto-detection**: Automatically detects Ethereum clients and other programs
- **DAppNode Integration**: Connects via WAMP to DAPPMANAGER (no Docker socket required)
- **15 Ethereum clients**: Lighthouse, Geth, Prysm, Lodestar, Teku, Nimbus, and more
- **84+ programs**: Docker, kubectl, systemd, nginx, cargo, npm, and many others
- **13 themes**: Dracula, Nord, Catppuccin, Gruvbox, Tokyo Night, and more
- **Alerts**: Optional Discord/Telegram webhook notifications for errors

## Supported Programs

### Ethereum Clients
Lighthouse, Prysm, Teku, Nimbus, Lodestar, Grandine, Geth, Nethermind, Besu, Erigon, Reth, Mana, Charon, MEV-Boost

### Other Programs
Docker, kubectl, Terraform, systemd, nginx, PostgreSQL, Redis, and 70+ more

## Configuration

You can change the theme and alert settings in the DAppNode package config.

## Architecture

This package uses DAppNode's WAMP protocol to communicate with DAPPMANAGER for retrieving container logs. This approach:
- Does not require Docker socket access
- Works within DAppNode's security model
- Automatically discovers all DAppNode packages

## Links

- [GitHub Repository](https://github.com/Hydepwns/phos)
- [Report Issues](https://github.com/Hydepwns/phos/issues)
