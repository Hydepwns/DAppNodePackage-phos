# Phos DAppNode Package

Log colorizer and aggregator for DAppNode with **smart validator alerts**.

## Quick Start

1. Install the package
2. Add a Discord/Telegram webhook URL in settings
3. Done - you're protected!

**Pre-configured alerts**: errors, peer drops (<10), sync stalls, reorgs, slashing

No configuration needed for basic protection. Just add a webhook to get notified.

## DAppNode Integration

This package uses **WAMP** to communicate with DAPPMANAGER instead of binding the Docker socket directly.

How it works:
- Connects to `ws://wamp.dappnode:8080/ws` (DAppNode's WAMP router)
- Calls `listPackages.dappmanager.dnp.dappnode.eth` to discover running packages
- Calls `logPackage.dappmanager.dnp.dappnode.eth` to stream container logs
- No Docker socket mount required (more secure)

The backend is set via `PHOS_BACKEND=dappnode` (hardcoded in this package).

## Configuration

Configure via DAppNode's package UI:

| Variable | Description |
|----------|-------------|
| `PHOS_CONTAINER_FILTER` | Glob pattern to filter packages (e.g., `*geth*`, `*lighthouse*`) |
| `PHOS_THEME` | Color theme (dracula, nord, catppuccin, etc.) |
| `PHOS_MAX_LINES` | Log lines to keep per container |
| `PHOS_ALERT_WEBHOOK` | Discord/Telegram webhook for alerts |
| `PHOS_ALERT_CONDITIONS` | Alert triggers: `error`, `peer-drop:N`, `sync-stall` |

## Debugging ETH Clients

### Built-in Alert Triggers

| Trigger | Description |
|---------|-------------|
| `error` | Any error/fatal/panic/crit log |
| `error-threshold:N` | Alert after N errors (e.g., `error-threshold:10`) |
| `peer-drop:N` | Peer count dropped below N |
| `sync-stall` | No sync progress detected |

### Custom Regex Patterns

Use `pattern:REGEX` for specific validator issues:

| Pattern | What it catches |
|---------|-----------------|
| `pattern:reorg` | Chain reorganization |
| `pattern:missed.*head` | Missed head vote (~2% is normal) |
| `pattern:attestable_delay` | Late block arrival (>4s = missed attestation) |
| `pattern:optimistic` | EL not synced, can't attest |
| `pattern:MissingBeaconBlock` | Database corruption, resync needed |
| `pattern:deadline\|timeout` | RPC timeouts (common in Prysm) |
| `pattern:slashing` | Slashing event detected |

### Default (Pre-configured)

```
error,peer-drop:10,sync-stall,pattern:reorg,pattern:slashing
```

This is already set for you. Just add a webhook URL to start receiving alerts.

### Filter by Client

| Filter | Layer |
|--------|-------|
| `*geth*`, `*nethermind*`, `*besu*`, `*erigon*`, `*reth*` | Execution |
| `*lighthouse*`, `*prysm*`, `*teku*`, `*nimbus*`, `*lodestar*` | Consensus |

## Links

- [Phos upstream](https://github.com/Hydepwns/phos) - Full documentation
- [DAppNode](https://dappnode.io)
