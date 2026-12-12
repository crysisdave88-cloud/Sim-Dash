# Xeneon Edge SimHub Dashes

Pixel-exact SimHub dashboards for the Corsair Xeneon Edge touchscreen (2560 x 720).
Full-width dashes plus mix-and-match tiles built at iCUE's exact widget slot sizes,
so they fill the screen with no black bars.

![Edge Full Dash running live on the Xeneon Edge](screenshots/edge-full-dash.png)

## Why this exists

The Xeneon Edge is an unusual shape, and iCUE splits it into widget slots of several
sizes. A dash built for a normal screen gets scaled down and padded with black bars.
Every dash here is built at the exact pixel size of the slot it is meant for, so it
fills that slot edge to edge.

The set is modular. Run one full-width dash, or build your own layout from tiles.

## What is included

| Dash | Size | Slot | Shows |
|---|---|---|---|
| Centre Tile | 840 x 696 | M | Tacho dial, gear, speed, shift lights, fuel, water temperature |
| Left Tile | 840 x 696 | M | Position, lap, current, last and best lap times |
| Right Tile | 840 x 696 | M | Four tyre temperatures, fuel, fuel per lap, laps left, throttle, brake |
| Turbo Tile | 840 x 344 | S | Boost dial, boost figure and bar |
| Inputs Tile | 840 x 344 | S | Steering, clutch, handbrake, lateral and longitudinal g-force |
| Edge Full Dash | 2536 x 696 | XL | Speedometer and tacho dials, three-gauge pod, gear, lap times, fuel |

None of the dashes carry manufacturer badges or emblems.

## iCUE slot sizes

The Edge's widget page is three columns wide.

| Slot | Horizontal size | Space it takes |
|---|---|---|
| S | 840 x 344 | Half of one column |
| M | 840 x 696 | One column |
| L | 1688 x 696 | Two columns |
| XL | 2536 x 696 | All three columns |

A dash placed in a slot of a different shape is scaled to fit and padded with black
bars. It is never stretched or cropped. For a clean fit, match the dash to its slot.

Example layouts:

- **Three M tiles:** Left Tile, Centre Tile, Right Tile.
- **Two M and two S:** Left Tile, Centre Tile, then Turbo Tile above Inputs Tile.
- **One XL:** Edge Full Dash on its own page.

## Requirements

- Corsair Xeneon Edge, connected over USB-C or with USB data alongside HDMI
- Corsair iCUE with the SimHub widget
- SimHub, running, with your game configured for telemetry
- Built against SimHub 9.11.17

## Install

1. Download the `.simhubdash` files you want from this repo.
2. Double-click each one. SimHub opens and imports it.
3. In iCUE, open the Xeneon Edge page and go to Widgets.
4. Add a SimHub widget and choose its size: S, M or XL to match the dash.
5. In the widget's Dashboard dropdown, pick the dash.
6. Repeat for each tile.

SimHub must be running for the widgets to show anything.

## Game notes

The dashes read SimHub's standard properties, so they are not tied to one game.
They were tested live in Forza Horizon 5. What a game does not send stays empty.

| Readout | Forza Horizon 5 |
|---|---|
| RPM, gear, speed, shift lights | Works |
| Lap times, position, lap number | Works |
| Boost | Works. Reads negative at idle, which is correct engine vacuum |
| Throttle, brake, clutch, handbrake | Works |
| Tyre temperatures, g-force | Works |
| Fuel | Sits at full. Horizon does not use fuel |
| Fuel per lap, laps left | Idle, for the same reason |
| Water temperature | Reads 0. Forza does not send it |
| Steering bar (Inputs Tile) | Works in Forza only. It reads Forza's raw steering value |

Other notes:

- Speed follows the unit set in SimHub. The Edge Full Dash speedometer dial is km/h only.
- The Edge Full Dash dials top out at 280 km/h and 8,000 rpm. Faster builds will pin
  the needle; the digital readouts still show the true figure.

## How it was built

This repo is also a showcase of an AI-assisted workflow. Every dash here was written
by Claude (Anthropic's AI model, running in Claude Code) under my direction, and
tested by me on real hardware.

**No Dash Studio.** The dashes were not drawn in SimHub's editor. A `.simhubdash`
file is a zip containing a `.djson` file, which is plain JSON describing every dial,
bar and text item. Claude wrote that JSON directly and packaged it. The first
hand-built tile imported on the first try.

**How the work was split:**

- I set the goal, supplied reference material, made every design decision I wanted
  to make, and tested each build live on the Edge and in game.
- Claude studied sample dashes to learn the file format, researched the Edge's slot
  sizes, designed layouts when I delegated that, wrote the files, and ran checks
  before handing anything over.
- Nothing was written, changed or deleted on my PC without Claude stating exactly
  what would change and getting a yes first.

**The loop:** build, import, screenshot, report, fix. Screenshots of the Edge were
the feedback. Claude could not see the screen, so it labelled its guesses and I
confirmed or corrected them.

**What went wrong, and what we changed:**

- Two tiles shipped broken because a script variable clash wrote invalid component
  types. The files were valid JSON, so the first check passed. The fix was a stricter
  check: every component type is now compared against a known-working dash before
  a file is handed over.
- Fixing those tiles under the same names left broken and fixed copies mixed up in
  SimHub. New rule: a rebuilt dash always gets a new name and a fresh internal ID.

**Lessons for anyone trying this:**

- Build at the exact target size. Scaling hides nothing.
- Keep a set of rules the AI must follow, and make it ask before it acts.
- Make it say what is verified and what is a guess.
- Test on the real device. A file that parses is not a dash that works.

## For tinkerers

- Rename a `.simhubdash` to `.zip` and extract it to read the `.djson`.
- Bindings are NCalc formulas, for example `[Rpms] / 1000` or
  `format([SpeedLocal], '0')`.
- Fast-moving items refresh often; slow ones such as lap times and fuel are set to
  refresh a few times a second to keep the load down.
- All dashes open in SimHub's Dash Studio if you want to restyle them.

## Known limitations

- Standard system font throughout. No segment-style display font yet.
- Some labels on the Centre Tile are small.
- Lights are square. Backgrounds are flat colours with no textures.
- Running many widgets at once adds load. [Your own note on performance, if any]

## Roadmap

- Vehicle-specific dash sets, available separately
- [Preview thumbnails for each dash]
- [Anything else you plan]

## Credits

- Design direction, testing and release: David Da Costa Martins, DaCodeHQ
- Dash files written by Claude, via Claude Code
- Built for SimHub by Wotever

This project is not affiliated with or endorsed by Corsair, SimHub, or any vehicle
manufacturer. Product and vehicle names are used only to describe compatibility
and style.

Copyright © 2026 David Da Costa Martins and DaCodeHQ.

## Licence

All rights reserved. You may download and use these dashes for personal use.
Please do not redistribute or sell them.
