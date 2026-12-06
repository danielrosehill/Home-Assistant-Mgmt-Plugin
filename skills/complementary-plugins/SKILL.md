---
name: complementary-plugins
description: List and install plugins that complement home-assistant-mgmt: smart-home (MQTT observability and Zigbee network maintenance).
---

# Complementary plugins

Plugins that split a job with `home-assistant-mgmt` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `smart-home` | `danielrosehill` | Observe and interact with an MQTT broker (monitor all payloads, watch a topic, publish, `/smart-home:mqtt-setup`) and maintain a home Zigbee network (`zigbee-onboard`: MQTT broker, coordinator such as SMLight / Sonoff / ConBee, Home Assistant) | https://github.com/danielrosehill/Claude-Smart-Home-Plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install smart-home@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- home-assistant-mgmt administers Home Assistant, including the Alarmo alarm and the Device Metadata inventory.
- smart-home runs the Zigbee coordinator and broker and watches the MQTT payloads, home-assistant-mgmt consumes the entities.
