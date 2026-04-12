# Steampunk Home Assistant Dashboard

This folder contains a Lovelace dashboard definition for an immersive steampunk-themed home page:

- `steampunk_home_dashboard.yaml`

## Requirements

Install these HACS/frontend add-ons:

1. `button-card`
2. `card-mod`

Also place your background image at:

- `/config/www/steampunk/steampunk-panel-bg.webp`

Then add this dashboard YAML in Home Assistant (`Settings -> Dashboards -> Add Dashboard -> YAML mode`) and point it at `steampunk_home_dashboard.yaml`.

## Entity mapping

The dashboard references these entities. Update names if your entity IDs differ:

- `light.kitchen_lights`
- `light.breakfast_lights`
- `light.lounge_lights`
- `light.stair_lights`
- `light.office_lights`
- `light.entrance_lights`
- `light.outside_lights`
- `light.garage_light`
- `light.lounge_sideboard_light`
- `light.games_room_leds`
- `sensor.air_quality_index`
- `sensor.carbon_dioxide`
- `sensor.humidity`
- `sensor.pm25`
- `sensor.temperature`
