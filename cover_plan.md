# Cover Plan

A Home Assistant blueprint with one simple flow per room. It opens and closes one or more covers at two times, and builds on the same idea as `cover_scheduler.yaml`.

Requires Home Assistant 2024.10 or newer, and covers that can be set to a position.

## Install

1. Go to **Settings → Automations & scenes → Blueprints** and select **Import blueprint**.
2. Paste the address of `cover_plan.yaml`:

   ```text
   https://github.com/OnlyDrey/ha-blueprints/blob/main/cover_plan.yaml
   ```

3. Create the open and close times. See [Times](#times).
4. Create one automation from the blueprint for each room.

## Fields

| Field | Required | If left out |
|---|---|---|
| Covers | Yes | |
| Open time and close time | Yes | |
| Open and closed position | Yes, prefilled with 75% and 0% | |
| Do not open while this is on | No | Opening is never delayed |
| Light sensor | No | No separate position in sun |
| Temperature sensor | No | No separate position when too warm |
| Different closed position | No | Always closes to the same position |

The close time must be later in the day than the open time.

## Switches

- **Leave the cover alone when it is down** (on by default): Sun and temperature do not open a cover that has been closed. It opens again at the next open time.
- **Sun and temperature can move the cover** (on by default): Off means that only the open and close times move it.

## What moves the cover

| Branch | Result |
|---|---|
| Open time | Opens. If opening is blocked, it waits until 10 minutes after the block clears. It gives up if the block lasts more than 3 hours |
| Close time | Closes |
| The times changed | Opens or closes right away, but only if the change affects what applies now |
| Sun or temperature | Adjusts, only within open hours and in daylight |

While the cover is open, the position is chosen in this order:

1. Too warm (default above 23 °C, until below 22 °C): 15%
2. Sunny (default above 10,000 lx, until below 7,000 lx): 50%
3. Otherwise: 75%

## Times

The simplest setup is two **Date and/or time** helpers (time only).

To use different times on weekends, or per mode, keep the automation as it is and let a template helper pick the time. The sensor shows today's time, so it can also be used on a dashboard.

### Name the time helpers

Create two time helpers per plan, and use the same name format for all of them:

| Plan | Open | Close |
|---|---|---|
| Weekday | `input_datetime.cover_weekday_open` | `input_datetime.cover_weekday_close` |
| Weekend | `input_datetime.cover_weekend_open` | `input_datetime.cover_weekend_close` |
| Vacation | `input_datetime.cover_vacation_open` | `input_datetime.cover_vacation_close` |
| Home office | `input_datetime.cover_home_office_open` | `input_datetime.cover_home_office_close` |

For a mode, the middle part is the mode name in lower case, with `_` instead of spaces. "Home office" becomes `home_office`.

### Create the sensors

Create a **Template sensor** with device class **Timestamp** for the open time. This example uses a mode selector called `input_select.mode`:

```jinja
{% set auto = 'weekend' if now().weekday() >= 5 else 'weekday' %}
{% set mode = states('input_select.mode') | slugify %}
{% set found = states['input_datetime.cover_' ~ mode ~ '_open'] is not none
   and states['input_datetime.cover_' ~ mode ~ '_close'] is not none %}
{% set plan = mode if found else auto %}
{{ today_at(states('input_datetime.cover_' ~ plan ~ '_open')) }}
```

Create one more for the close time. It is the same, except that the last line ends with `_close`:

```jinja
{{ today_at(states('input_datetime.cover_' ~ plan ~ '_close')) }}
```

Select the two sensors as open time and close time in the automation.

Without a mode selector, this is enough:

```jinja
{% set plan = 'weekend' if now().weekday() >= 5 else 'weekday' %}
{{ today_at(states('input_datetime.cover_' ~ plan ~ '_open')) }}
```

### Add a new mode

For a mode called "Guests":

1. Add `Guests` to the mode selector.
2. Create `input_datetime.cover_guests_open` and `input_datetime.cover_guests_close`, and set the times.

The sensors and the automation need no changes. If one of the two helpers is missing, the weekday or weekend times are used.

### Weekend times for one mode

To let a mode apply only on weekdays, such as "Home office", change the `plan` line:

```jinja
{% set plan = mode if found and not (auto == 'weekend' and mode == 'home_office') else auto %}
```

## Troubleshooting

1. Check **Activity** on the cover. It shows the name of the automation that moved it.
2. Open the automation and select **Traces**. The branches have names, such as "Close time".
3. If no cause is shown, the movement came from outside Home Assistant, for example from a button on the cover.
