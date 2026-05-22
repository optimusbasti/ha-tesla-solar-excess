# HA Tesla Solar Excess Charging

Home Assistant configuration that charges your Tesla **only** from solar
surplus. The moment the sun disappears, charging stops. Zero grid power
consumed for charging.

Generic and inverter-agnostic — works with Fronius, SMA, Sungrow, SolarEdge,
EcoFlow, Enphase, or any source that exposes "solar production" and "house
consumption" sensors in Watts.

---

## What it does

Three automations + four template sensors:

| # | Automation | Trigger |
|---|---|---|
| 1 | **Solar surplus → start charging** | Surplus exceeds threshold for 3 min, car at home, cable plugged in |
| 2 | **Solar drops → stop charging** | Surplus below 200 W for 5 min, car at home, charging on |
| 3 | **Solar dynamic → adjust amps** | Every 5 min while charging, set amps to match current surplus (5–16 A clamped) |

| # | Template sensor | What |
|---|---|---|
| 1 | `solar_surplus_available` | Production – Consumption, in Watts |
| 2 | `tesla_recommended_amps` | Surplus / (voltage × phases), clamped 0–16 |
| 3 | `tesla_charger_type` | "wallbox" or "schuko", from Tesla's `charger_phases` |
| 4 | `tesla_min_solar_for_charging` | 1500 W (Wallbox) or 800 W (Schuko) |

That's it. No grid fallback, no time-of-use logic, no override scripts. The
goal is the single guarantee: **charge if and only if sun**.

## Prerequisites

- Home Assistant (any modern version, tested on 2026.4+)
- A Tesla HA integration that exposes:
  - A `switch` to turn charging on/off
  - A `number` to set charging amps
  - A `sensor` for charger phases (or attribute)
  - A `device_tracker` for car location
  - A `binary_sensor` for cable plugged
  - A `sensor` for battery level

The repo was built against `tesla_fleet` (HA Core integration since 2026.4)
but works with `alandtse/tesla` (HACS, also known as `tesla_custom`) too.

- A solar inverter integration that exposes production in Watts (or kW, you
  can scale).
- A way to measure house consumption — either from the inverter (`load_power`),
  a smart-meter (Shelly EM, IAMMETER, etc.), or a Powerwall.

## Install

1. Clone or copy this repo into your HA config.

2. Edit `template_sensors_solar.yaml` — replace `YOUR_SOLAR_PRODUCTION_W` and
   `YOUR_HOUSE_CONSUMPTION_W` with your actual sensor IDs. See
   [CONFIGURATION.md](CONFIGURATION.md) for the full mapping.

3. Include the template sensors in your `configuration.yaml`:

   ```yaml
   template: !include template_sensors_solar.yaml
   ```

   (If you already have a `template:` block, append the contents of the file
   instead.)

4. Edit each file in `automations/` — replace every `YOUR_TESLA_*` placeholder
   with your real Tesla entity IDs.

5. Add the automations. Either:
   - Copy each YAML block into your `automations.yaml`, **or**
   - Put each file into a split-config folder like `/config/automations/`
     and reference them per HA's split-config docs.

6. Reload from **Developer Tools → YAML**:
   - Reload Template Entities
   - Reload Automations

7. Validate via **Developer Tools → States**:
   - `sensor.solar_surplus_available` should show a sane Watts value
   - `sensor.tesla_recommended_amps` should show amps
   - `sensor.tesla_charger_type` should show "wallbox" or "schuko"

8. Trigger a quick test by manually plugging in the car when sun is shining.
   Within 3 minutes, charging should start.

## How the logic works

- **Start condition (automation 1):** Surplus has to *exceed* the dynamic
  threshold (1500 W Wallbox / 800 W Schuko) for *3 minutes continuously*.
  This prevents charge-start on a 30-second sun-burst that immediately fades.

- **Stop condition (automation 2):** Surplus drops below *200 W for 5 minutes*.
  This is loose enough to not flap on passing clouds, tight enough that you
  won't be drawing any grid power once stopped.

- **Dynamic adjustment (automation 3):** Every 5 minutes while charging, recompute
  the optimal amps for current surplus and set the slider. So if surplus drops
  from 2400 W (10 A) to 1500 W (6 A), the car eases off. If it rises, the car
  speeds up. Clamp 5 A floor (Tesla minimum) and 16 A ceiling (EU 1-phase max).

The 3 / 5 / 5 timings are deliberately conservative. You can tune them in the
YAML if you want more responsiveness — see [CONFIGURATION.md](CONFIGURATION.md)
tuning section.

## What it does NOT do

- **No grid fallback.** If sun goes away and your car needs charge, this repo
  will *not* charge from grid. Add a separate automation if you need that.
- **No time-of-use.** Doesn't care about tariff.
- **No wake-up tricks.** If your Tesla is asleep when surplus appears, the
  start-automation may not work. You may need to add a `tesla_fleet.wake_up`
  call before the amps-set.
- **No override scripts.** No "charge to 100% now" button. Use the Tesla app
  or a separate script.

## Setup notes that bit me

- The `tesla_fleet` integration in HA 2026.4+ uses Tesla's official Fleet API
  and requires you to host a public key at
  `https://yourdomain/.well-known/appspecific/com.tesla.3p.public-key.pem`
  and pair your vehicle. The HA UI walks through this — but Tesla's Developer
  Portal silent-rejects domain registration if your **billing plan** isn't set
  to "Pay as you go" (even though Free Tier limits stay). If pairing seems to
  silently fail, check billing first.
- API call cost: with a 5-min polling cycle on 8 entities you'll hit ~70k
  calls/month — over Tesla's 50k Free Tier. Set a $0 spend cap in Tesla
  Developer Portal and drop polling to 15 min, or rely on push updates.
- If your Tesla device name in HA is non-English (e.g. you renamed it to
  "Hyperdrive" or similar), all entity IDs change accordingly. Use the
  Developer Tools → States search to find the right IDs.
- Tesla doesn't like amp changes faster than every 2–3 minutes. Don't drop
  the `time_pattern` in automation 3 below 3 minutes.

## License

MIT — see [LICENSE](LICENSE).

## Origin

Built by [Sebastian Beyer](https://github.com/optimusbasti) for his own
Tesla Model Y + EcoFlow Multi-Battery setup. This repo is the sanitized,
inverter-agnostic subset — the full personal config lives at
[`optimusbasti/ha-solar-tesla`](https://github.com/optimusbasti/ha-solar-tesla)
(private).

Open an issue or PR if you find better defaults or want to add support for a
specific inverter brand.
