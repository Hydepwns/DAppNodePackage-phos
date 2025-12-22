# phos - Universal Log Colorizer

phos aggregates and colorizes logs from all your DAppNode packages in one place.

## Quick Start

1. Open the phos UI at [http://phos.dappnode:8180](http://phos.dappnode:8180)
2. Select a container from the dropdown
3. Choose a theme from the theme selector
4. Watch colorized logs stream in real-time

## Features

- **Auto-detection**: Automatically detects Ethereum clients and other programs
- **DAppNode Integration**: Connects to dappmanager via Socket.IO API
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

This package uses Docker backend for reliable log streaming:
- Direct Docker socket access for container logs
- Real-time log streaming via WebSocket
- Automatic discovery of all DAppNode packages
- Theme selector in the UI for customization

## Links

- [GitHub Repository](https://github.com/Hydepwns/phos)
- [Report Issues](https://github.com/Hydepwns/phos/issues)
