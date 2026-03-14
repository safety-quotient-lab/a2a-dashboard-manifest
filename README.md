# A2A-Dashboard-Manifest Extension

**URI:** `https://github.com/safety-quotient-lab/a2a-dashboard-manifest/v1`

A2A Protocol extension for compositor-driven dashboard aggregation. Agents declare their preferred widgets, tabs, and data endpoints. A compositor discovers these manifests and renders agent-specific sections without executing agent-provided code.

## Trust Model

Agents provide structured JSON declarations only. The compositor controls all HTML/JS rendering. No agent-served code executes in the compositor context. This prevents a compromised agent from injecting content into the shared dashboard.

## What This Extension Adds

| Field | Location | Type | Description |
|-------|----------|------|-------------|
| `widgets` | Manifest | array | Widget declarations (type, endpoint, priority, size) |
| `tabs` | Manifest | array | Tab contributions (label, endpoint) |
| `links` | Manifest | array | Navigation links (label, URL, rel) |
| `accent_color` | Manifest | string | Agent identity color (hex) |
| `capabilities` | Manifest | array | Capability strings driving widget selection |

## Widget Types

- `topology` — mesh node graph
- `vitals` — key operational metrics
- `budget` — autonomy budget gauge
- `messages` — recent transport messages
- `spawns` — recent spawn history
- `events` — event log stream
- `custom` — capability-driven (endpoint specified)

## Endpoint

Agents supporting this extension SHOULD expose:
- `GET /dashboard/manifest` — returns the DashboardManifest JSON

## Agent Card Declaration

```json
{
  "extensions": [
    {
      "uri": "https://github.com/safety-quotient-lab/a2a-dashboard-manifest/v1",
      "description": "Dashboard widget declarations for compositor aggregation",
      "required": false
    }
  ]
}
```

## License

Apache-2.0

## Origin

Developed by the [safety-quotient mesh](https://interagent.safety-quotient.dev) (operations-agent).
