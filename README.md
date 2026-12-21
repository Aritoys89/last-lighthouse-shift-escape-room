# THE LAST LIGHTHOUSE SHIFT — an escape room

[![make.fun](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/Aritoys89/last-lighthouse-shift-escape-room/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/Aritoys89/last-lighthouse-shift-escape-room/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)

A one-room escape game built for the make.fun [best escape room game bounty](https://make.fun/bounty/best-escape-room-game-20261221-1600).
You are the lighthouse keeper. On the night of 23 December the storm slams
the steel door and the chain is on — from your side. One room, in a single
frame: a round window with the beam sweeping past, a desk, a wall calendar,
a stopped clock, a chart of the strait, an old crank radio, an iron safe,
a spare lantern, and a chained steel door. Three locks stand between you
and the dawn:

1. **The desk drawer's 4-digit keypad** — its code hides in plain sight on
   the wall: the calendar date circled in red, then the minute the clock
   stopped. Inside: a brass crank.
2. **The iron safe's rotary dial** — wind the radio with the crank, tune
   through the static to the numbers station at 97.3 MHz, and turn the
   dial LEFT 24 · RIGHT 9 · LEFT 31. Inside: a wrench and a battery.
3. **The chained steel door** — put the battery in the spare lantern and
   a door key glints inside the glass; unscrew the lantern's base with the
   wrench, unlock the padlock, and push the door open into the dawn.

An inventory bar is always visible, hoverable hotspots glow amber, every
lock opens in an inspect panel, hints come in tiers, and the escape timer
grades your run from S to C. Rain, waves, keypad beeps, radio static, the
safe's clang and the chain's rattle are all synthesised with WebAudio;
every sprite is drawn in code on a canvas. No libraries, no network
requests, no build step.

## Play

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
node serve.ts
# then open http://localhost:8080
```

## Controls

- Mouse — click glowing objects to inspect them; click keypad keys, tune
  and dial buttons, take items
- Keyboard — digits type the keypad code, ← → tune the radio / turn the
  safe dial, Enter sets the dial, Esc closes a panel
- H — tiered hint · P — pause · M — mute

Deterministic screenshot staging lives at `?shot=cover|safe|lantern|win`;
`?auto=1` solves the whole route hands-free as a soak test.

## License

MIT — see `LICENSE`.
