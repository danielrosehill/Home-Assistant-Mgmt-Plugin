# Home Assistant Management Plugin

A Claude Code plugin for managing a [Home Assistant](https://www.home-assistant.io/) instance. REST API + SSH-based ops for automations, entities, service calls, TTS, and logs.

Per-host details (IP, install type, SSH access, API URL, long-lived token reference, default TTS target) are stored **outside the plugin** at `$CLAUDE_USER_DATA/home-assistant-mgmt/config.json`, so the same install works against any number of Home Assistant environments and survives plugin updates.

## Skills

- `onboard` — interactive first-run setup. Captures host, install type (HAOS / Container / Core / Supervised), optional SSH access, REST API URL, long-lived token reference, default TTS target, and config dir. Writes `config.json`.
- `home-assistant-ops` — automation/entity authoring, service calls, TTS testing, log review, and config validation via the HA REST API and (optionally) SSH. Reads from `config.json`.
- `group-automations` — group automations with a label and turn them on or off as a batch.
- `pause-automations` — pause automations between dates with AutoSnooze; they resume by themselves.
- `complementary-plugins` — related plugins (MQTT, Zigbee).

### Alarmo (absorbed from `ha-alarmo`)

Manage [Alarmo](https://github.com/nielsfaber/alarmo), the local alarm for Home Assistant, via its websocket/REST API. Helper: `scripts/alarmo.py` (`uv run`, needs `HA_URL` and `HA_TOKEN`, an admin long-lived token). Settings persist in `.../ha-alarmo/config.json` (path unchanged from the old plugin).

- `alarmo-status` — panel state, open sensors, readiness to arm, modes, sensors, actions, users (no codes).
- `alarmo-setup` — install via HACS, area name, arm modes (exit/entry/trigger times), global code settings.
- `alarmo-sensors` — find candidate binary sensors, add with type-appropriate defaults, tune, remove.
- `alarmo-actions` — sirens on trigger / off at disarm (created disabled), notifications, enable/disable.
- `alarmo-users` — list and manage users; codes are typed by the user, never the agent.
- `alarmo-arm` — arm/disarm only on explicit request, plus a supervised test with sirens off.

### Device Metadata (absorbed from `ha-device-metadata`)

Skills for the [Device Metadata](https://github.com/danielrosehill/HA-Device-Metadata) Home Assistant integration. Helper: `scripts/dm.py` (`uv run`). Config in `.../ha-device-metadata/config.json` (path unchanged).

- `device-metadata-install` — install or update the integration through HACS, create the config entry, verify the panel.
- `device-metadata-scan` — infer protocol, hub, device type, power, battery and cloud dependency from the registry (dry run first).
- `device-metadata-fill-in` — interview the user in batches for location, function and description.

## Requirements

- A long-lived access token from Home Assistant: **Profile → Security → Long-lived access tokens**
- (Optional) SSH access — typically via the HAOS *SSH & Web Terminal* add-on, a Container/Core install, or your own SSH server

## Installation

```
claude plugins install home-assistant-mgmt@danielrosehill
```

## Quick start

1. Install the plugin.
2. Create a long-lived access token in HA and store it somewhere referenceable (1Password, an env var, or a file).
3. Run the `onboard` skill — Claude will interview you for the connection details and write them to `$CLAUDE_USER_DATA/home-assistant-mgmt/config.json`.
4. Ask Claude things like *"check home assistant"*, *"call light.turn_on for the kitchen"*, or *"test TTS"* — it'll read the config, resolve the token, and connect.

## Storage convention

This plugin follows the [`rudder:plugin-data-storage`](https://github.com/danielrosehill/Claude-Rudder) convention:

- **Plugin code** lives at the install path (read-only, replaced on update).
- **User config** lives at `${CLAUDE_USER_DATA:-${XDG_DATA_HOME:-$HOME/.local/share}/claude-plugins}/home-assistant-mgmt/config.json`.
- **Secrets** (long-lived access token) are never stored in the config — only a *reference* to where they live (1Password item, env var, file path). Skills resolve the reference at runtime.

## Complementary plugins

- [`mqtt-observability`](https://github.com/danielrosehill/mqtt-observability-plugin): Observe and interact with an MQTT broker — monitor all payloads, watch a specific topic, and publish messages
- [`zigbee-home-maintenance`](https://github.com/danielrosehill/Claude-Zigbee-Home-Maintenance-Plugin): Maintain a home Zigbee network — onboard MQTT broker, coordinator (SMLight / Sonoff / ConBee / etc.), and Home Assistant

## Absorbed plugins

Absorbed ha-alarmo on 2026-11-29.
Absorbed ha-device-metadata on 2026-11-29.
Old READMEs and the retired `complementary-plugins` skills are in `earlier/`.

## License

MIT
