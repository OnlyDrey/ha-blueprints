# Cover Plan

A Home Assistant blueprint that opens and closes covers. It builds on the same idea as `cover_scheduler.yaml`: one automation per plan, with one open time and one close time. The name of the automation then tells you which plan moved the cover.

Requires Home Assistant 2024.10 or newer, and covers that can be set to a position.

## Install

1. Go to **Settings → Automations & scenes → Blueprints** and select **Import blueprint**.
2. Paste the address of `cover_plan.yaml`:

   ```text
   https://github.com/OnlyDrey/ha-blueprints/blob/main/cover_plan.yaml
   ```

3. Create two **Date and/or time** helpers (time only) per plan: one for opening and one for closing.
4. Create one automation from the blueprint for each plan.

## Fields

| Field | Required | If left out |
|---|---|---|
| Covers | Yes | |
| Open time and close time (helpers) | Yes | |
| Open and closed position | Yes, prefilled with 75% and 0% | |
| Weekdays | No | Every day |
| Mode selector and modes | No | The plan always applies |
| Do not open while this is on | No | Opening is never delayed |
| Light sensor | No | No separate position in sun |
| Temperature sensor | No | No separate position when too warm |

The close time must be later in the day than the open time.

The mode names in the list are suggestions. Type your own if your mode selector uses other names. They must match exactly.

## Switches

- **Leave the cover alone when it is down** (on by default): Sun and temperature do not open a cover that has been closed. It opens again at the next open time.
- **Sun and temperature can move the cover** (on by default): Off means that only times and mode changes move it.

## What moves the cover

| Event | Result |
|---|---|
| Open time | Opens. If opening is blocked, it waits until 10 minutes after the block clears. It gives up if the block lasts more than 3 hours |
| Close time | Closes |
| Mode changes to the plan, within open hours | Opens right away, also after sunset |
| Mode changes to the plan, outside open hours | Closes |
| Sun or temperature | Adjusts, only within open hours and in daylight |

While the cover is open, the position is chosen in this order:

1. Too warm (default above 23 °C, until below 22 °C): 15%
2. Sunny (default above 10,000 lx, until below 7,000 lx): 50%
3. Otherwise: 75%

## Example

With a mode selector that has Auto, Home office, Sick and Vacation:

| Automation | Modes | Days |
|---|---|---|
| Weekday | Auto | Mon–Fri |
| Weekend | Auto, Home office | Sat–Sun |
| Home office | Home office | Mon–Fri |
| Sick | Sick | All |
| Vacation | Vacation | All |

Each combination of mode and day should match only one plan per cover. Otherwise two automations can move the same cover.

## Troubleshooting

1. Check **Activity** on the cover. It shows the name of the automation that moved it.
2. Open the automation and select **Traces**. The branches have names, such as "Close time".
3. If no cause is shown, the movement came from outside Home Assistant, for example from a button on the cover.
