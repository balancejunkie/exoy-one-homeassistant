# Exoy ONE - Home Assistant Integration (REST API)

Control your [Exoy ONE](https://exoy.io) LED cube directly from Home Assistant using the device's local HTTP API. No cloud, no custom integration required — just REST commands.

## Features

- **Power on/off** via REST API
- **Brightness & Speed** sliders
- **9 Packs** with **70+ Modes** — full scene control
- **Music Sync, Auto Change, Scene Generation** toggles
- **Dashboard UI** with dynamic pack/mode selector
- Works alongside a **Zigbee relay** (e.g., SONOFF ZBMINIL2) for physical power control

## Prerequisites

- Exoy ONE lamp connected to your WiFi network
- Home Assistant (2024.1+)
- [Mushroom Cards](https://github.com/piitaya/lovelace-mushroom) (HACS)

## Installation

### 1. Add to `configuration.yaml`

Copy the contents of `configuration.yaml` into your HA config. This adds:
- `rest_command` entries for all Exoy ONE API endpoints
- `input_select` helpers for Pack and Mode selection
- `input_number` helpers for Brightness and Speed

**Important:** Replace `10.30.0.239` with your Exoy ONE's IP address. You can find it in the Exoy app under the Connection tab.

### 2. Add Automations

Copy the contents of `automations.yaml` and append them to your existing automations file. These sync the HA input helpers with the Exoy ONE API — when you change a slider or dropdown in HA, the command is sent to the lamp.

### 3. Add Dashboard

Import `dashboard.yaml` as a new view in your Lovelace dashboard. This provides:
- Pack selector buttons (tap to switch packs)
- Dynamic mode buttons (change based on selected pack)
- Brightness and speed sliders
- Feature toggles (Music Sync, Auto Change, Scene Gen)

## Exoy ONE API Reference

The Exoy ONE runs a local web server (GyverPortal) and accepts GET requests:

| Endpoint | Parameter | Values | Description |
|---|---|---|---|
| `/GP_click` | `enableSwitch` | `0` / `1` | Power off/on |
| `/GP_click` | `brightnessSlider` | `60`-`255` | Brightness level |
| `/GP_click` | `speedSlider` | `0`-`250` | Animation speed |
| `/GP_click` | `modPackSelector` | `0`-`8` | Select pack (see table below) |
| `/GP_click` | `effectSelector` | `0`-`10` | Select mode within current pack |
| `/GP_click` | `colorPicker` | `%23RRGGBB` | Set color (URL-encoded `#`) |
| `/GP_click` | `musicSync` | `0` / `1` | Music sync toggle |
| `/GP_click` | `autoChSwitch` | `0` / `1` | Auto effect change toggle |
| `/GP_click` | `sceneGeneratorSwitch` | `0` / `1` | Scene generation toggle |

### Pack Index

| Value | Pack | Modes |
|---|---|---|
| 0 | Rave | Beats Burst, Laser Lash, Electric Ave, Hypnosis, Glow Groove, Whirling Spectrum, Rainbow Rumble |
| 1 | Party | Dance Floor, Rhythm Run, Pop Party, Funky Flash, Jubulo, Gloze, Color Rush, Confetti, Rising Rhythm, Pulse Peaks, Beat Orbit |
| 2 | Chill | Soothing Sound, Euphoria, Dreamscape, Serene Symphony, Svelte, Tranquilo |
| 3 | Mood | Mood Swing, Emotional Express, Feeling Flow, Zenith, Nimbus |
| 4 | Genre | Rockin' Rhythms, Jazz Live, Hip Hop Hues, Country Crescendo, EDM Flow, Hardstyle Beats |
| 5 | Themes | Cosmic Carnival, Summer Breeze, Desert Miracle, Winter Wonderland, Underwater Oasis, Rainbow Ripple, Error, Matrix, Beating Heart |
| 6 | Nature | Wildfire, Thunderstorm, Aurora, Rainbow Reflection, Bloom, Celestial, Ebb & Flow, Majestic, Whirlwind, Lightning, Snowstorm |
| 7 | Cosmic | Galaxy, Cosmic Dust, Solar Flare, Sabre Fight, Black Hole, Meteor, Astro, Super Nova |
| 8 | Background | Ambient Aura, Twilight, Dawn, Custom Hue, Color Carousel, Shimmer, Whisper |

## Optional: Zigbee Relay for Physical Power

If your Exoy ONE's ESP32 has WiFi connectivity issues (common), you can add a Zigbee relay (like SONOFF ZBMINIL2) in-line with the power supply. This gives you reliable physical power control even when the ESP32 drops off the network.

The dashboard includes a relay toggle button alongside the lamp's software controls.

## License

MIT
