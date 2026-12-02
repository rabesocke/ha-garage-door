# Garage door state for Home Assistant

Detects the state of a garage door – `closed`, `opening`, `open`, `closing` – using a Zigbee
tilt/vibration sensor and controls the opener via a dry contact. In Home Assistant the door
shows up as `cover.garage_door` with a garage icon and open/close/stop buttons.

The cover's states are translated by Home Assistant into the user's language automatically
(e.g. German: *Geschlossen, Öffnet, Offen, Schließt*).

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Frabesocke%2Fha-garage-door%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Frabesocke%2Fgarage_door_state.yaml)

## Hardware

| Component | Model | Purpose |
|---|---|---|
| Tilt/vibration sensor | Tuya **ZG-103Z** (Zigbee2MQTT) | Vibration, tilt and x/y/z acceleration |
| Opener switch | SONOFF **MINI-ZBD** (Zigbee dry contact) | Pulse to the opener's push-button input |

Other sensors work as well (e.g. Aqara DJT11LM with `angle_x/y/z`) as long as they provide a
numeric axis entity and a vibration binary sensor.

## How it works

```mermaid
stateDiagram-v2
    closed --> opening: opener pulse / axis change
    open --> closing: opener pulse / axis change
    opening --> closing: axis value moves towards "closed"
    closing --> opening: axis value moves towards "open"
    opening --> open: idle + axis value near "open"
    closing --> closed: idle + axis value near "closed"
    opening --> closed: idle + axis value near "closed"
    closing --> open: idle + axis value near "open"
```

- **Opener pulse**: direction from the last state – if the door was closed it is opening now,
  and vice versa.
- **Axis value change** (larger than the *minimum change*): direction from the change (moving
  towards "open" or "closed").
- **Vibration / tilt**: with *Confirm movement with axis change* enabled (default), these alone
  do not start a movement from rest – this prevents false `opening`/`closing` caused by wind
  or the door settling. Disable it to react to vibration/tilt immediately.
- **Idle**: once the axis value, vibration and tilt have all been unchanged for the *idle
  time*, the final state `open`/`closed` is taken from the axis value. A short reporting gap
  during travel therefore no longer ends the movement early. The final state is also set after
  the *maximum travel time* and on Home Assistant start.

The state is stored in `input_select.garage_door_state`; the template cover just reads it.
Use the cover in dashboards – the input_select shows the raw, untranslated values.

## Repository layout

```
blueprints/automation/rabesocke/garage_door_state.yaml   # automation blueprint (state logic)
packages/garage_door.yaml                                 # helper, pulse script, template cover
```

## Installation

**Requirements:** Home Assistant ≥ 2024.10, Zigbee2MQTT.

1. **Add the package**
   Copy `packages/garage_door.yaml` to `/config/packages/` and add to `configuration.yaml`:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
   Replace `switch.garage_door_opener` in the package with the MINI-ZBD's entity.
2. **Add the blueprint**
   Copy `blueprints/automation/rabesocke/garage_door_state.yaml` to
   `/config/blueprints/automation/rabesocke/`, or import it directly:

   [![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Frabesocke%2Fha-garage-door%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Frabesocke%2Fgarage_door_state.yaml)
3. Restart Home Assistant (or reload YAML).
4. **Create an automation from the blueprint** and fill in the inputs:

   | Input | Example |
   |---|---|
   | State helper | `input_select.garage_door_state` |
   | Axis sensor | `sensor.garage_door_y` |
   | Vibration sensor | `binary_sensor.garage_door_vibration` |
   | Tilt sensor (optional) | `binary_sensor.garage_door_tilt` |
   | Opener switch (optional) | `switch.garage_door_opener` |
   | Confirm movement with axis change | on |
   | Axis value when closed / open | measured values (see calibration) |
   | Minimum change | `10` (2–3× the noise at rest, ≤ ¼ of the range) |
   | Idle time | `10`–`20` s (longer than the sensor's reporting gaps) |
   | Maximum travel time | `60` s (travel time + idle time + buffer) |

## Device configuration

### ZG-103Z (sensor)

- Mount it on the **top door panel** – it is only vertical when the door is closed and lies
  horizontal when the door is open.
- Set sensitivity to `high`. Then press the reset button about once per second until
  Zigbee2MQTT reports the new value (battery device, otherwise asleep).
- Axis values are reported a few seconds after a change in orientation, vibration at most
  every 5 seconds. Keep the *idle time* well above that (10 s or more); with shorter values
  the state flips back and forth during travel.

### SONOFF MINI-ZBD (opener)

- Wire the dry contact output **NO** in parallel to the wall button on the opener's
  push-button terminals.
- Power: 100–240 V AC or 12–48 V DC (e.g. the opener's 24 V accessory output – check voltage
  and current rating first).
- Enable inching in Zigbee2MQTT so the relay releases by itself:
  ```json
  {"inching_control_set": {"inching_control": "ENABLE", "inching_time": 1, "inching_mode": "ON"}}
  ```
  (publish to `zigbee2mqtt/<FRIENDLY_NAME>/set` or use the device settings in the Z2M UI)

## Calibration

1. Close the door, wait a few seconds, read the x/y/z sensors in **Home Assistant** (history of
   the entities). Zigbee2MQTT may show the values with a different sign – the blueprint uses
   the Home Assistant values.
2. Open the door, wait, read again.
3. The axis with the largest difference is the **axis sensor**; the two values go into
   *Axis value when closed* and *Axis value when open*.
4. If the value fluctuates a lot while idle, increase the *minimum change*.

## Limitations

- Without an opener pulse (e.g. handheld remote) movement start is detected via the axis value
  (or vibration/tilt if confirmation is disabled) – `opening`/`closing` may appear a few
  seconds late.
- With single-button openers (open → stop → close) a stop mid-travel is only corrected via the
  axis value after the idle time.
- If no new axis value arrives after a movement, the state stays at / falls back to the last
  final state.

## License

[MIT](LICENSE)
