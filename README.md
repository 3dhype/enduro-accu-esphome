# Read an Enduro battery with ESPHome

An ESP32 reads an Enduro lithium battery (LiFePO4) over Bluetooth, without the Enduro app. You
see the values on its own web page, and in Home Assistant if you like.

**Read-only.** The ESP32 changes nothing on the battery. It connects for a few seconds and then
disconnects again.

In this folder:

- `enduro-battery.yaml`: the ESPHome configuration for the ESP32.
- `blueprints/battery_charge_cheapest_hours.yaml`: an optional Home Assistant blueprint that
  charges the battery through a smart plug during the cheapest hours (see below).

## Which batteries

Tested with an Enduro 12 V 30 Ah LiFePO4. It probably also works with other Enduro batteries that:

- show up in the **ENDURO PRO** app (by Haidi Energy), and
- have a name starting with **`HD`** in a Bluetooth scanner.

## What you get

State of charge, voltage, current, remaining and full capacity, charge cycles, two temperatures,
the four cell voltages and the time of the last reading.

Two things are not confirmed yet:

- **Current:** the sign (charging or discharging) and the scale have not been checked while
  charging and discharging.
- **Charge cycles and temperatures:** their meaning is inferred, not official.

## Installation

1. Copy `secrets.yaml.example` to `secrets.yaml` and fill in your wifi and passwords.
2. Flash `enduro-battery.yaml` to an ESP32 (for example an ESP32 DevKit) with
   [ESPHome](https://esphome.io). Tested with ESPHome 2026.11.2.
3. Place the ESP32 within about 10 metres of the battery.
4. **Close the Enduro app on your phone completely.** The battery accepts only one connection at
   a time.
5. Open `http://enduro-battery.local`. After half a minute, **Found battery** shows the Bluetooth
   address. Nothing found? Press **Find battery**.
6. Fill in that address as `battery_mac` at the top of `enduro-battery.yaml` and flash again.

The first values appear after a minute. **Read now** reads the battery immediately.

Not using Home Assistant? Remove the `api:` block.

## Settings

At the top of `enduro-battery.yaml`, under `substitutions`:

| Setting | Default | Meaning |
|---|---|---|
| `battery_mac` | `00:00:00:00:00:00` | Bluetooth address of the battery |
| `read_interval` | `5min` | How often the ESP32 reads by itself, while **Auto read** is on |
| `name` / `friendly_name` | `enduro-battery` / `Enduro battery` | Name of the ESP32 |

If no reading comes in for 30 hours, the values become *unknown*. **Last reading** shows how old
the values are.

## Troubleshooting

- **"Connection open error" or no connection:** the Enduro app is still connected, or the ESP32
  is too far away.
- **"No valid response":** try again. If it keeps happening, your battery may use a different
  protocol.

## The protocol

Decoded from a capture of the app's Bluetooth traffic. No encryption or pairing is needed.

- **Connection:** Nordic UART service `6E400001-B5A3-F393-E0A9-E50E24DCCA9E`.
- **Request:** send without acknowledgement (write without response):
  1. `AT+SLEEP=1,1\r\n` to `6E400004-…`
  2. right after that `5A 13 00 5C E3` to `6E400002-…`
  3. after 250 ms `AT+EXIT\r\n` to `6E400004-…`

  Repeat this every half second, alternating with the version request `AC BD B0 04 00 00`. The
  first request often goes unanswered.
- **Response:** arrives as a notification on `6E400003-…`. It is 166 bytes long, starts with
  `5A 13 A1` and ends with a CRC16-Modbus (little-endian). Values are big-endian, and the offset
  is counted from the start of the response:

| Offset | Size | Value |
|---|---|---|
| 3 | int32 | current in mA (sign unconfirmed) |
| 7 | uint32 | design capacity in mAh |
| 11 | uint32 | full capacity in mAh |
| 15 | uint32 | remaining capacity in mAh |
| 19 | uint16 | voltage in mV |
| 21 | uint16 | state of charge in % |
| 23 | uint16 | charge cycles (probably) |
| 33 | uint16 | temperature 1 × 0.1 °C (probably) |
| 35 | uint16 | temperature 2 × 0.1 °C (probably) |
| 47 | 4 × uint16 | cell voltages in mV |

**Warning:** never write to service `1D14D6EE-FD63-4FA1-BFA4-8F47B42119F0` (characteristics
`F7BF3564-…` and `984227F3-…`). That is the firmware update of the Bluetooth module; writing to
it puts the battery into update mode.

## Blueprint: charging during the cheapest hours

If the charger is plugged into a smart plug, this blueprint charges the battery automatically.

- At 50 %, it picks the cheapest 4-hour block within 24 hours. From then on it charges up to
  100 % and turns the plug off.
- At 20 % or lower, it charges right away.
- It also stops after 12 hours of charging, or when no reading comes in for half an hour.
- All levels and times are adjustable.

**Prices:** select a price sensor with a forecast. Recognised attributes are `forecast`,
`raw_today` and `raw_tomorrow` (for example Nord Pool), `prices` and `data`, with prices per
hour or per quarter hour. Without a price sensor, charging starts at a fixed time, 02:00 by
default.

**Reading:** select **Read now** as the read button and **Auto read** as the switch. The
blueprint then turns that switch off and triggers the readings itself: every day at a fixed time
(15:00 by default, when tomorrow's prices are usually known), every 5 minutes while the charger
is on or charging is due, and every hour again if the daily reading failed. If one reading a day
is too few for you, leave the switch out: the ESP32 then simply reads every 5 minutes.

After heavy use of the battery, it is best to press **Read now**, so charging gets scheduled
right away.

**Installation:**

1. Put `blueprints/battery_charge_cheapest_hours.yaml` in Home Assistant under
   `config/blueprints/automation/`, and reload automations.
2. Create two helpers: a **toggle** (input_boolean), for example "Battery charge", and a
   **date and/or time** (input_datetime with date and time), for example "Battery charge from".
3. Create an automation from the blueprint and select the sensors, the plug and the helpers.

Turning the "charge" helper on yourself charges to full now. Turning it off stops charging.
Switching only happens on a reading less than 10 minutes old.

Use at your own risk. This project is not made or endorsed by Enduro or Haidi.
