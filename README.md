# Ultra pace and cutoff calculator

A free, single-file web calculator for trail races and ultramarathons. Load the course GPX (or type the aid stations),
set a goal finish time, and get for every aid station:

- the arrival time as a clock time,
- the buffer to its cutoff (cutoffs are clock times, as in race roadbooks),
- the leg time and the carbohydrate to eat on that leg.

**Use it online:** https://sliekery.github.io/apps/pocketcrew/calculator/

Everything runs in the browser. Nothing is uploaded, there is no sign-up, and a plan can be shared as a link (the plan
is stored in the URL fragment) or printed as a pace card.

## The model

The goal time minus planned stops is spread over the course by effort, not by distance.

- **Grade:** each 100 m stretch is weighted by `1 + 0.034·g + 0.0021·g²` (g = grade in %, clamped to ±40 %). This is
  the quadratic fit used by [ultraPacer](https://github.com/ultrapacer/core), after Minetti et al. (2002). It is
  cheapest around −8 % and rises for steeper descents and for climbs.
- **Elevation** is smoothed over about 50 m before grades are taken, so GPS noise doesn't add phantom climbing.
- **Late-race slowdown:** a linear fatigue factor `1 + F · (distance fraction)` (default F = 10 %) shifts time to the
  second half, because almost every ultra is positive-split.
- **No GPX:** each leg's effort is distance plus 1 km per 100 m of climb (the ITRA km-effort rule), with the race's
  climb spread evenly.
- **GPX waypoints** with a name become aid stations at the nearest point on the track.

It is a planning tool, not a prediction of what you can run: pick the goal time, and it tells you what that goal means
at every station.

## Files

- `index.html`: the whole calculator (HTML, CSS and JavaScript, no build step, no dependencies besides Google Fonts).

## Race day

The same model drives the free iPhone app **Pocket Crew**, which adds a fuel plan from food you've tested, a crew link,
watch export and an offline race-day screen: https://apps.apple.com/app/id6757974111

## License

MIT © 2026 Tom Graulus
