# Just The Config

No talk. Just the config.

Working ESPHome configs from the Just The Config YouTube channel. Every file here is shown in a video and runs on real hardware.

| Folder | Device | What it does |
|---|---|---|
| [`cyd-weather-panel`](cyd-weather-panel/) | CYD — ESP32-2432S028 (ST7789) | 2-page touch weather panel for Home Assistant: outside conditions, air quality, station status |
| [`geekmagic-weather-cube`](geekmagic-weather-cube/) | GeekMagic SmallTV Ultra (ESP8266) | 6-screen weather cube: clock, temperature, pressure trend, wind, air quality, ice/wind/rain alerts, auto brightness |

## How to use a config

1. In Home Assistant, open **ESPHome Builder** and create a new device.
2. Copy the lines from [`secrets.example.yaml`](secrets.example.yaml) into **Secrets** and fill in your own values.
3. Paste the device's YAML into the editor.
4. At the top, under `substitutions:`, set your location and replace the entity IDs with your own sensors.
5. Install.

## Requirements

- Home Assistant with the ESPHome add-on (ESPHome 2026.x)
- An outdoor weather sensor in Home Assistant (any brand)
- Optional: an air quality sensor (PM1 / PM2.5 / PM4)

## License

MIT — see [LICENSE](LICENSE).
