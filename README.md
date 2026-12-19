# Ember Coast Airmail

![make.fun bounty](https://make.fun/badge/best-flight-game-20261219-1200.svg)
![rank](https://make.fun/badge/best-flight-game-20261219-1200/benzplay/makefun-ember-coast-airmail/rank.svg)
![reward](https://make.fun/badge/best-flight-game-20261219-1200/benzplay/makefun-ember-coast-airmail/reward.svg)

An entry for the make.fun bounty [Best Flight Game](https://make.fun/bounty/best-flight-game-20261219-1200).

![Ember Coast Airmail cover](screenshots/1-cover.jpg)

## The game

You fly the last mail run of the day in a little ember-red mail plane, in chase view over a
dusk-lit coast: sparkling sea, islands, a striped lighthouse, patchwork fields, pine forests,
a harbour town, snow-capped mountains — and one grass-and-gravel airstrip.

Each route asks you to:

- **Fly through every golden ring** strung along the coast (+250 each).
- **Drop mail parcels** over the four glowing villages — Brinewick, Goldfield, Cove Hamlet
  and Pine Hollow (+400 each). Lead your target: parcels drift forward and fall under a
  little parachute.
- **Keep clear of storm cells.** Inside one the plane shakes, the heading wanders, lightning
  cracks and the hull takes damage.
- **Mind the fuel gauge.** Land slow and straight on the runway to refuel and patch the hull,
  then throttle up to take off again.
- **Finish before dusk.** Complete the route and land on the strip to win the day, with
  bonuses for time and fuel remaining. Each next level adds more rings, more storms and
  less daylight.

The cockpit is fully instrumented: compass tape, altitude / speed / heading readouts, a
minimap with rings, villages, storms and the strip, plus a brass-rimmed instrument panel
(altimeter, airspeed, artificial horizon, heading, fuel) and a throttle quadrant. Engine
hum, ring chimes and thunder are synthesized with WebAudio — no audio files, no network,
no libraries: one self-contained `game/index.html` that runs offline.

## Controls

| Input | Action |
| --- | --- |
| Arrow keys / WASD | Pitch and roll |
| Mouse position | Steer (pitch and roll toward the pointer) |
| Shift / Ctrl or + / − | Throttle up / down |
| Space (or click) | Drop a mail parcel |
| P | Pause |
| R | Restart route |
| M | Mute |
| Enter | Start / next level / fly again |

## How to play

Open `game/index.html` in a desktop browser — that's it. Press Enter to take off from over
the sea, follow the golden rings inland, drop mail over each village's green beacon, and
when the route is complete, line up on the runway (heading 360° or 180°, slow and gentle)
to land. Running low on fuel mid-route? Land anyway to refuel, then take off again.

Screenshot scenes are built in for capture: append `?shot=cover`, `?shot=rings`,
`?shot=landing` or `?shot=storm` to the page URL for deterministic in-flight views.
