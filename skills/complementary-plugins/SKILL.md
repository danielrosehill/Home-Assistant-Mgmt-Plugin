---
name: complementary-plugins
description: List and install plugins that complement home-assistant-mgmt: ha-alarmo, ha-device-metadata, mqtt-observability, zigbee-home-maintenance.
---

# Complementary plugins

Plugins that split a job with `home-assistant-mgmt` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `ha-alarmo` | `danielrosehill` | Alarmo alarm for HA: sensors, sirens, users, arm | https://github.com/danielrosehill/HA-Alarmo-Plugin |
| `ha-device-metadata` | `danielrosehill` | HA device inventory: install, auto-scan, fill metadata | https://github.com/danielrosehill/HA-Device-Metadata-Plugin |
| `mqtt-observability` | `danielrosehill` | Observe and interact with an MQTT broker — monitor all payloads, watch a specific topic, and publish messages | https://github.com/danielrosehill/mqtt-observability-plugin |
| `zigbee-home-maintenance` | `danielrosehill` | Maintain a home Zigbee network — onboard MQTT broker, coordinator (SMLight / Sonoff / ConBee / etc.), and Home Assistant | https://github.com/danielrosehill/Claude-Zigbee-Home-Maintenance-Plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install ha-alarmo@danielrosehill
   claude plugins install ha-device-metadata@danielrosehill
   claude plugins install mqtt-observability@danielrosehill
   claude plugins install zigbee-home-maintenance@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- home-assistant-mgmt administers Home Assistant, ha-device-metadata inventories its devices, ha-alarmo configures the alarm.
- zigbee-home-maintenance runs the coordinator and broker, mqtt-observability watches the payloads, home-assistant-mgmt consumes the entities.
