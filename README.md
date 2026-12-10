# Entity Insights

[![hacs][hacs-badge]][hacs] [![Validate][validate-badge]][validate] [![Buy Me a Coffee][bmc-badge]][bmc]

A **history dialog** for lights, switches, covers, thermostats, locks,
players, sensors and more that opens from **any card** — a tile, a button, a floor plan — or **instead of the entity
dialog**. Not a card: a module that adds the dialog to your dashboards.

- **how long it was on** (or a cover closed), how many times, average per
  day, and the change against the previous period
- **bars per hour, day or week**, and **at what hours of the day** it is on
- **fun facts**: usually turned on / off at, the longest session, nights,
  days never on, **place in the house** among the other lights or covers
- **who moves a cover**: an automation (by name), a person in the app,
  Google Assistant, or the device itself (a wall button)
- **today, yesterday, 7, 14, 30 days, 3 months** — the longer ranges from
  InfluxDB through [InfluxDB Proxy][proxy], when it is installed
- the controls on top: switches (several circuits of one lamp side by
  side), cover up / stop / down and a position slider
- **thermostats and water heaters**: hours of heating or cooling, the
  temperature against the set one, − / + to change it, the modes
- **locks, the alarm, players, robot vacuums and mowers, fans,
  humidifiers, valves, sirens**: when and how long they were unlocked,
  armed, playing, cleaning…, with their own buttons; **sliders** for a
  fan's speed, a humidifier's target and a player's volume
- **sensors of words** (a washer's program, a phase): time in each state
- numeric sensors: a chart through [Long-term Chart Card][chart]
- follows your Home Assistant language (English, Polish, German) and
  theme; made for a phone first

**See your home's habits** — when the lights go on, how long the covers
stay closed, who moves them — without building a single chart.

<p>
  <img src="docs/screenshot-light-en.png" width="32%" alt="A lamp with two circuits: switches, ranges, hours lit per day, when it is lit, fun facts">
  <img src="docs/screenshot-cover-en.png" width="32%" alt="A cover: open / stop / close, position, hours closed, who moves it">
  <img src="docs/screenshot-lamp-en.png" width="32%" alt="A dimmable lamp: brightness, three months from InfluxDB">
</p>

<sub>Screenshots from the browser test: a made-up home with generated history.</sub>

## Requirements

- Home Assistant 2024.12 or newer, with the recorder (default) and the
  logbook
- optional: [InfluxDB Proxy][proxy] **1.1.0 or newer** — ranges longer
  than the recorder keeps (30 days, 3 months)
- optional: [Long-term Chart Card][chart] — the chart for numeric sensors

## Installation

### HACS (recommended)

Entity Insights is in the HACS default store:

1. Open **HACS**, search for **Entity Insights** and download it — or click
   the button to open it in HACS directly:

   [![Open your Home Assistant instance and open this repository inside HACS.][hacs-open-badge]][hacs-open]

2. Refresh the browser (the resource is added by HACS)

Not found? Your HACS may not have refreshed its list yet: add it as a custom
repository instead — HACS → ⋮ → **Custom repositories** →
`https://github.com/stryczekk/entity-insights`, category **Dashboard**.

### Manual

Copy `entity-insights.js` to `config/www/`, then add a resource
(**Settings → Dashboards → ⋮ → Resources**): URL
`/local/entity-insights.js`, type **JavaScript module**.

## Use

### From any card — `fire-dom-event`

Any card that supports actions can open the dialog:

```yaml
type: tile
entity: light.kitchen
hold_action:
  action: fire-dom-event
  entity_insights:
    entity: light.kitchen
```

A lamp with two circuits, one dialog:

```yaml
hold_action:
  action: fire-dom-event
  entity_insights:
    name: Living room chandelier
    entities: [light.chandelier_small, light.chandelier_big]
    labels: [x1, x3]
```

| Option | Description |
|---|---|
| `entity` / `entities` | the entity, or several shown as one (any of them on = on) |
| `name` | dialog title (default: the friendly name) |
| `kind` | `onoff`, `cover` or `chart` — normally detected from the entity |
| `labels` | names of the switches, one per entity |
| `rank` | `true` / `false` — the "place in the house" fact (default: lights and covers) |
| `rank_with` | the entities to rank against (default: all of the domain, without groups and hidden ones) |
| `chart` | for sensors: options passed to Long-term Chart Card (without it installed, sensors open Home Assistant's own dialog) |
| `watts` | the power of the entity in W (one number, or one per entity) — the dialog shows its energy over the range and what it cost |
| `price` | the price of a kWh: a number, or a sensor that has it (e.g. `sensor.electricity_price`) |
| `power` | the power sensor(s) measuring the entity (W or kW; several are added up) — when its meter is not on its own device |
| `more` | the device's switches or set values to fold under *More settings* — the rarely used ones (a fridge's sound, its night light) |
| `states` | names of a sensor's states, when its integration gives none: `{ move: Motion, none: Empty }` |

### Energy and cost

For lights and switches the fun facts can show the power and the energy used in the chosen range,
with its cost and the change against the period before:

```yaml
hold_action:
  action: fire-dom-event
  entity_insights:
    entity: light.kitchen_rail
    watts: 18
    price: 1.12        # or a sensor with the price of a kWh
```

- A dimmable light counts with its brightness.
- An entity whose own device has a power sensor (a smart plug, a lamp with a meter) is measured by
  that sensor instead — no `watts` needed. A device with several lights or switches on it (a relay
  board) is not: its meter does not measure one of them.
- With a meter (its own, or one given in `power`) the dialog also draws **the power it drew** over the range and
  **the energy per hour / day / week**, each bar with its cost — a fridge's compressor runs, an air conditioner's
  evening, a washer's cycles. This works for any entity with on / off history (a door, a thermostat, a switch...):

  ```yaml
  entity_insights:
    entity: binary_sensor.fridge_door
    power: sensor.fridge_power
  ```

  <img src="docs/screenshot-fridge-en.png" width="32%" alt="A fridge: the power its compressor drew over 7 days and the energy per day">
- Powers and the price can also be set once for a dashboard, on the invisible card (below).

### The device

When the entity sits on a Home Assistant device with more on it, the dialog shows that device too — its set values
with − / + (a fridge's and a freezer's temperature), its switches (held 1 s, so quick freeze is not switched by a stray
touch), its lists folded under *More settings*, and its readings. A sensor made in a template has no device: given a
`power` meter, the meter's device is used (a fridge's door with the fridge's plug). Diagnostic and hidden entities are
left out, and so is a device carrying more of the dialog's own kind (a relay board's 32 lamps are not one lamp's device).
Settings rarely touched can join the lists there with `more`:

```yaml
tap_action:
  action: fire-dom-event
  entity_insights:
    entity: binary_sensor.fridge_door
    power: sensor.fridge_power
    more: [switch.fridge_sound, switch.fridge_night_light]
```

### Instead of the entity dialog

Put the invisible card on a dashboard; while that dashboard is open, the
entity dialog of the listed domains is replaced by this one (a button in
the dialog still opens Home Assistant's own):

```yaml
type: custom:entity-insights
more_info: [light, cover, switch, climate, lock, media_player]
recorder_days: 10    # your recorder purge_keep_days (default 10)
price: 1.12          # optional: a kWh (a number or a sensor)
watts:               # optional: the power of your lights (W)
  light.kitchen_rail: 18
  light.living_room: 60
```

### From your own card

```js
window.entityInsights.open({ entity: "cover.bedroom" }, this.hass);
window.entityInsights.open({ entity: "light.desk", watts: 9, price: 1.12 }, this.hass);
window.entityInsights.openCustom("My dialog", (body, hass) => { /* draw */ });
```

## Where the history comes from

| Range | Source |
|---|---|
| up to `recorder_days` | Home Assistant recorder |
| longer | InfluxDB through [InfluxDB Proxy][proxy] (shown only when installed) |

"Who moved it" comes from the logbook, so it covers the recorder's days.
The comparison with the previous period is shown only when that period
has data.

## Tests

| Suite | What it covers | Needs |
|---|---|---|
| `tests/helpers.test.js` | ranges, periods, buckets, cover moves, ranking, request parsing, plurals | Node 20+ (`npm test`) |
| `tests/browser/run.sh` | the dialog in headless Chromium with a made-up home (100 days of generated history): lights, two circuits, brightness, switch, cover controls, who moves it, InfluxDB ranges, English, Polish and German, thermostats and the other kinds, phone width, escaping of names, the entity dialog takeover, `fire-dom-event`, `openCustom` — service calls are recorded, nothing is switched | Chromium, Python 3 (`--shots` writes the screenshots above) |

## Support

Everything here is free and will stay free. If it saved you an evening of
tinkering, you can [buy me a coffee][bmc] ☕ — thank you!

## License

MIT

[proxy]: https://github.com/stryczekk/ha-influx-proxy
[chart]: https://github.com/stryczekk/long-term-chart-card
[hacs-open]: https://my.home-assistant.io/redirect/hacs_repository/?owner=stryczekk&repository=entity-insights&category=plugin
[hacs-open-badge]: https://my.home-assistant.io/badges/hacs_repository.svg
[hacs]: https://hacs.xyz
[hacs-badge]: https://img.shields.io/badge/HACS-Default-41BDF5.svg
[validate]: https://github.com/stryczekk/entity-insights/actions/workflows/validate.yml
[validate-badge]: https://github.com/stryczekk/entity-insights/actions/workflows/validate.yml/badge.svg
[bmc]: https://buymeacoffee.com/stryczekk
[bmc-badge]: https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00?logo=buymeacoffee&logoColor=black
