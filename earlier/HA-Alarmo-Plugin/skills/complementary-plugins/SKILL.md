---
name: complementary-plugins
description: List and install plugins that complement ha-alarmo: ha-device-metadata, home-assistant-mgmt. Use on "related plugins".
---

# Complementary plugins

Plugins that split a job with `ha-alarmo` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `ha-device-metadata` | `danielrosehill` | HA device inventory: install, auto-scan, fill metadata | https://github.com/danielrosehill/HA-Device-Metadata-Plugin |
| `home-assistant-mgmt` | `danielrosehill` | Manage a Home Assistant instance via SSH and the HA REST API — guided first-run onboarding, automation/entity authoring, service calls, TTS testing,… | https://github.com/danielrosehill/Home-Assistant-Mgmt-Plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install ha-device-metadata@danielrosehill
   claude plugins install home-assistant-mgmt@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- home-assistant-mgmt administers Home Assistant, ha-device-metadata inventories its devices, ha-alarmo configures the alarm.
