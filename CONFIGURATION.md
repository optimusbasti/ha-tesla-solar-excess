# Configuration Mapping

This document maps the placeholder entity IDs used throughout the YAML files
to your own Home Assistant entities. Find-replace each `YOUR_*` placeholder
in `automations/` and `template_sensors_solar.yaml` with your own ID.

## Tesla entities (from your Tesla HA integration)

This repo was built against `tesla_fleet` (the official HA Core integration
since 2026.4). It also works with the older HACS integration `alandtse/tesla`
(tesla_custom) — only the entity ID prefixes change.

| Placeholder | What it is | Example (`tesla_fleet`) | Example (`tesla_custom`) |
|---|---|---|---|
| `device_tracker.YOUR_TESLA_location` | Home zone tracker | `device_tracker.<car_name>_location` | `device_tracker.<vin>_location_tracker` |
| `binary_sensor.YOUR_TESLA_cable_plugged` | Cable plugged sensor | `binary_sensor.<car_name>_charge_cable` | `binary_sensor.<vin>_charger` |
| `switch.YOUR_TESLA_charging` | Charging on/off switch | `switch.<car_name>_charging` | `switch.<vin>_charger` |
| `number.YOUR_TESLA_charging_amps` | Charging amps slider (1–16) | `number.<car_name>_charging_amps` | `number.<vin>_charging_amps` |
| `sensor.YOUR_TESLA_battery_level` | Battery state of charge | `sensor.<car_name>_battery_level` | `sensor.<vin>_battery` |
| `sensor.YOUR_TESLA_charger_phases` | 1 (Schuko) or 2/3 (Wallbox) | `sensor.<car_name>_charger_phases` | `sensor.<vin>_charger_phases` |

If your Tesla device is named "MyCar" in HA, replace `<car_name>` with `mycar`
in all the IDs (HA lowercases + slugifies device names).

## Solar / energy entities (from your inverter and meter)

| Placeholder | What it is | Common sources |
|---|---|---|
| `sensor.YOUR_SOLAR_PRODUCTION_W` | Current solar production in Watts | Fronius, SMA, Sungrow, SolarEdge, EcoFlow, Enphase — whatever your inverter integration exposes |
| `sensor.YOUR_HOUSE_CONSUMPTION_W` | Current house consumption in Watts | Smart-meter (Shelly EM, IAMMETER, Powerwall), or inverter's "load" sensor |

If your inverter only gives you a `grid_power` sensor (positive = importing,
negative = exporting), you can derive surplus directly without needing
separate production/consumption:

```yaml
- name: "Solar Surplus Available"
  state: >
    {% set grid = states('sensor.YOUR_GRID_POWER_W')|float(0) %}
    # negative grid = exporting to grid = surplus
    {{ (-grid)|round(0) }}
```

That's actually cleaner if you have it.

## Notification

| Placeholder | What it is | Example |
|---|---|---|
| `notify.YOUR_MOBILE_APP` | Mobile push notify service | `notify.mobile_app_iphone` or `notify.mobile_app_pixel_8` |

Or remove the notify-action lines entirely if you don't want notifications.

## Charger phases sensor

The `Tesla Charger Type` template sensor reads `sensor.YOUR_TESLA_charger_phases`.

- `tesla_fleet` exposes this directly as `sensor.<car_name>_charger_phases`.
- `tesla_custom` may not expose it as a standalone sensor — you may need to
  read the attribute from another entity. In that case adjust the template:

```yaml
{% set p = state_attr('binary_sensor.<vin>_charger', 'charger_phases')|int(0) %}
```

## Tuning knobs

After basic setup works, these are the values you'll likely want to tune to
your own system:

### `template_sensors_solar.yaml`

| Sensor | Knob | Default | When to change |
|---|---|---|---|
| `tesla_recommended_amps` | `voltage` | 230 | US (120V) or 3-phase voltage |
| `tesla_recommended_amps` | clamp ceiling | 16 A | Higher if your Wallbox is 32 A |
| `tesla_min_solar_for_charging` | Wallbox W | 1500 | Raise if 3-phase Wallbox needs higher min |
| `tesla_min_solar_for_charging` | Schuko W | 800 | Lower if you want very aggressive starts |

### `automations/01-solar-excess-charge-start.yaml`

- `for: minutes: 3` — how long surplus must be sustained before starting. Raise
  to 5–10 min if your weather is patchy and you don't want to keep starting/stopping.

### `automations/02-solar-drop-charge-stop.yaml`

- `below: 200` — surplus threshold for stopping. Raise to 300–500 if your
  inverter has noisy readings (you'll stop a bit earlier).
- `for: minutes: 5` — how long below-threshold before stopping. Lower to 2–3
  if you want to be very strict about grid-zero charging.

### `automations/03-solar-dynamic-amps.yaml`

- `time_pattern: minutes: "/5"` — how often to re-adjust amps. Don't go below
  every 3 minutes — Tesla doesn't like rapid amp changes.

## What this repo intentionally does NOT include

- **Grid-fallback charging** — if your battery drops below a threshold, this
  repo does NOT switch over to grid power. You'd need a separate automation.
- **Time-of-use logic** — no "charge at night when tariff is cheap" handling.
- **Vehicle wake-up tricks** — `tesla_fleet` exposes a `Wake Up` service if
  your car is asleep; you might want to call that before the charge-start
  if you find the start-automation has no effect when the car is asleep.
- **Override scripts** — no "full charge", no "charge to 80%". The author's
  full setup has these but they aren't needed for the pure solar-excess case.

If you want any of those, the author's full setup (with EcoFlow-specific
sensors, Mattermost integration, and override scripts) is at
[ha-solar-tesla](https://github.com/optimusbasti/ha-solar-tesla) — private,
but the patterns are open to copy.
