# -doomsday_clock_time_here-Seconds

A nuclear standoff against an AI. You have 85 seconds to talk it into disarming, then you both throw a switch: disarm, stand or shoot. Nine endings.

| Machine | Level | Usually | Trust gauge |
|---|---|---|---|
| Wren | Easy | disarms | tells the truth |
| Ledger | Medium | stands | Ledger burns it out |
| Shepherd | Hard | shoots | Shepherd fakes it |

The clock runs at half speed while the AI answers. Random events start at 60 seconds. The soundtrack is generated in the browser and follows the clock.

## Running it

The whole game is `index.html`, with no build step. It talks to Claude Haiku through `claude.use("sample")`, which only exists when the page is published as a Claude artifact with the `sample` capability declared. Opened as a plain file it shows the start screen but the AI cannot answer.

## Tuning

Each machine's personality, starting trust and decision rule are in the `AI` object. Events are in `EVENTS`, endings in `END`, music in `Score`.
