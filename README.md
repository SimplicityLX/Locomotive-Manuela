# Locomotive-Manuela

> Just a fun little side project — nothing too serious :)
>
> I'll keep working on it and adding random stuff until I get bored.

A single-file browser control-room simulator of Indonesia's **CC 206 (GE CM20EMP)** diesel-electric locomotive, operated by PT Kereta Api Indonesia (KAI).

Open [`index.html`](index.html) in a browser — no build step, no server, no dependencies, no network requests. Everything (artwork, physics, gauges, engine audio) lives in that one HTML file.

**Current release:** [Release 1.1.1](https://github.com/SimplicityLX/Locomotive-Manuela/releases/tag/v1.1.1) · [Changelog](CHANGELOG.md)

## About the locomotive

| | |
| --- | --- |
| Model | GE CM20EMP, built for KAI by GE Transportation (bogies by PT Barata Indonesia, motors by PT Pindad) |
| Prime mover | GE 7FDL-8, 4-stroke V8 turbodiesel, 8 cylinders, 2,250 hp (1,680 kW) @ 1050 rpm |
| Firing order | 1R-1L-2R-2L-4R-4L-3R-3L |
| Electric | GE GT601 main generator, rectifier / DC bus, 6× GE 761 DC traction motors |
| Weight / layout | 90 t, C-C (Co'Co'), 1,067 mm cape gauge |
| Tractive effort | 248 kN starting, 207 kN continuous |
| Dynamic brake | 123.6 kN/unit grid-brake capacity (adhesion-limited) |
| Speed | 120 km/h operational (160 km/h record) |
| Brakes | Westinghouse 26-L air brake, independent loco brake, dynamic braking |
| Fuel | 4,000 L tank (starts 90% full) |

Sources: [GE CM20EMP, Wikipedia](https://en.wikipedia.org/wiki/GE_CM20EMP) and [Wabtec C20ACi](https://www.wabteccorp.com/locomotive/light-weight-locomotives/c20aci-locomotive) (7FDL-8 rating: 2,250 hp @ 1050 rpm).

Idle speed (450 rpm), fuel burn, temperatures, boost, battery behaviour and braking curves are tuned game approximations, not official KAI specifications.

## Features

- **Three views** — **Exterior** (CC 206 in KAI white/blue/orange livery on a scrolling Java landscape with volcanoes, paddies, palms, joglo houses, route signals and station boards), **Engine cutaway** (live GE 7FDL-8 V8 bay with eight pistons, crankshaft, firing glow, turbo, aftercooler, GE GT601 generator, radiator shutters and flow lines), and **Blueprint** (white-on-blue drafting schematic with live outline gauges, MR/BP/BC air values, GT601 bus volts, aux DC volts, transition stage and animated vent/recharge air lines).
- **Real cab setup** — industrial vertical red-LED rocker switches (no auto-start). Switch on **Batt**, **Fuel Pump**, **Gen Field** and **Eng Run**, then press **Start engine**. Turning Batt off makes the cab dead; Gen Field off gives 0 kN; Eng Run off cuts the engine; Fuel Pump off while running starves it out. On the SD40 sample the recording's fuel-pump whine plays quietly as a live pump-active indicator and ducks sharply once the engine fires. In 2× MU each cab has its own breakers, battery, fuel tank and engine — use the A/B cab tabs and the both-unit strip to start and monitor each unit.
- **64 V / 74 V DC battery bank** — modelled lead-acid auxiliary bank: ~68 V resting, ~74 V float charge when running, live terminal voltage gauge with sag under cranking, and **-1V / +1V / Recharge** testing controls. Capacity is sized for long realistic cranks and at least two cold-soaked SD40 starts at -40 °C without recharging. Weak batteries or a cold-soaked engine crank slower, sag deeper and need more voltage; low voltage leads to starter chatter instead of a clean start, and adding voltage mid-crank smoothly speeds the crank back up.
- **Ambient temperature & engine thermodynamics** — a **Temp** slider (-40 °C to +40 °C) sits under the Time / Weather controls in Free run (scenarios run at a fixed 20 °C), with a subtle blue/amber tint on the illustration. Ambient temperature drives cold-start drag, battery sag and cutoff, plus coolant, oil, EGT, turbo boost, oil pressure, fuel burn, engine power, fuel-rail pressure and the smooth temperature derate. A warm engine adapts and starts easily even in extreme cold; leave it stopped and it cools back toward ambient.
- **Fuel & ignition behaviour** — priming builds rail pressure, running pressure drops with load and ripples with the pump, and pulling the fuel pump while running makes the engine cough, choke down and stop. Cranking progress is kept when Fuel Pump is switched on mid-crank: ignition needs both the accumulated crank time and at least ~3.0 bar of rail pressure, so the engine catches as soon as both are satisfied. Catch RPM ramps quickly and continuously from cranking speed into idle, with the tachometer needle following the flare and settling.
- **Driving physics** — 8-notch throttle (450–1050 rpm) with governor lag, constant-power tractive-effort curve, wheel-slip adhesion clamp, sander, wet rail, dynamic brake with changeover delay, Westinghouse 26-L brake pipe (90 → 64 psi service, then emergency to 0), reservoir-limited release, independent loco brake, and brake fade/heat. **Dynamic temperature derate** is smooth and per unit: power ramps from 100% at 95 °C coolant / 110 °C oil to 50% at 112 °C / 130 °C while the RPM ceiling slides from the selected notch toward 600 rpm, with hysteresis on recovery; the hard EGT protection at 615 °C remains, and overheat never shuts the engine down. **Hidden notch 9**: press `9` with a running engine and dynamic brake off to unlock an Overspeed notch — 115% per running unit (1207.5 rpm, 2,587.5 hp, 1,932 kW, 285.2 kN TE cap), no 160 km/h speed clamp, rapid heat build-up, red OVERSPEED display replacing the throttle and a gold NOTCH 8 button; `0`–`8` returns to normal. Reverser buttons are labelled R / N / D with a REVERSE (orange) / NEUTRAL (green) / FORWARD (white) LED bar.
- **Consists, MU & world** — Light, Passenger, Coal 20 and Coal 10 consists, grade from -1.5% to +2.5%, independent 2× CC 206 multiple-unit mode (separate engines, batteries, fuel, breakers, temperatures, derate and audio voices per unit; A/B cab tabs; both-unit strip; dual cutaway engines and dual blueprint locos with live A/B data plates), Dawn/Day/Dusk/Night, Clear/Overcast/Monsoon rain, headlight settings, and free-run world controls.
- **Scenarios & scoring** — five scored runs: **Purwosari Morning Start**, **Argo Express**, **Southern Coal Haul**, **Monsoon Night Freight** and **Babaranjang Double-Header** (2× CC 206 MU). Each has a pre-run briefing, signals/limits, stop accuracy, schedule, fuel and smoothness scoring, a debrief breakdown, saved best grades, and a scenario-only green **Autopilot** rocker in place of Wet rail. The player still starts engines and sets breakers; Autopilot drives brakes, reverser, throttle, DB, sander, limits, signals and the station stop (controls lock while active; switch off anytime to retake control; pressing `9` disengages it). Each successful Autopilot ride adds **+10** to a persistent Autopilot total shown top-right; failures add 0.
- **Audio** — two selectable engine recordings in Cab controls: **SD40** (long realistic starter crank, low-volume fuel-pump whine indicator, smooth catch-to-idle handoff) and **Cummins** (quick-start generator). Each MU unit has its own independent voice (startup, idle/rev loops, crank, pump whine, synth), so one unit starting, cranking or stopping never disrupts the other; hot-throttle restarts hand straight from startup into the rev layer. Also: long shuffled crank loops that slow as crank speed drops and crossfade seamlessly with no pause, starving choke-down, low-voltage relay chatter, synthesised Nathan P2 horn and bell, mixer sliders, and a fallback synth if a sample cannot decode.
- **Interface** — responsive 1440×900 zero-scroll desktop layout and clean 800×900 narrow layout, vertical red-LED industrial rocker switches (red in Free run, green Autopilot in scenarios), 10-lamp annunciator strip (Wheel slip, Hot engine, Derate, Brake fade, Low air, Dyn brake, High speed, Overspeed, Fuel, Undervoltage), reverser R / N / D with LED bar, throttle/overspeed display swap, gold-plated battery buttons (`-1V` red, `+1V` green, `RECHARGE` blue), engine-audio selector beneath Sound/Reset, text auto-fit for tight numeric readouts (power drum, fuel, voltage cells, etc.), keyboard shortcuts, keymap overlay, contrast/readability pass and `prefers-reduced-motion` support.

## Scenarios

| Scenario | Setting |
| --- | --- |
| Purwosari Morning Start | Crank the 7FDL-8, clear the platform on time and stop at the Purwosari board under a temporary restriction |
| Argo Express | 450 t passenger express on a tight schedule — pace the grades and brake smoothly into the stop zone |
| Southern Coal Haul | Ten loaded hoppers over a damp 1.8%–2.2% climb and back down — sand the climb, dynamic brake the descent |
| Monsoon Night Freight | Twenty wet hoppers in a night downpour — recover from wheel slip, obey signals and stop in the yard |
| Babaranjang Double-Header | Two coupled CC 206 in MU hauling twenty coal hoppers over the Southern Sumatra climb and descent |

Scenarios run at a fixed 20 °C with the route strip, the persistent **Autopilot total** panel at top-right (replacing the Free-run Time / Weather / Temp controls), and the green Autopilot rocker in the Brake column.

## Engine audio samples

| Sample | Source | Startup behaviour |
| --- | --- | --- |
| **SD40** (default) | ["SD 40 locomotive engine start up"](https://www.youtube.com/watch?v=TxSklJP_-D0) by Anthony Cini | Long realistic starter crank (~13 s warm, longer when cold), fuel-pump whine as a low-volume pump indicator, catch and settle into idle |
| **Cummins** | ["Big Cummins Backup Generator starting up"](https://www.youtube.com/watch?v=kFDi0UnELzE) by Ryan Hansen | Short, quick generator startup (~1.7 s warm) |

Switch between them with the **Engine audio** selector in Cab controls, underneath Sound on / Reset.

## Controls

| Input | Action |
| --- | --- |
| `0`–`8`, `↑` / `↓` | Throttle notch (0 idle – 8 full); `0`–`8` also leaves Overspeed notch 9 |
| `9` | Hidden Overspeed notch (engine running, dynamic brake off; turns Autopilot off in scenarios) |
| `Space` | Dynamic brake on/off |
| `A` / `D` | Train brake release / apply (10% steps) |
| `Q` / `W` | Independent brake release / apply |
| `S` | Sander on/off |
| `F` / `V` | Reverser forward / reverse |
| `M` | 2× CC 206 multiple-unit on/off |
| `H` | Horn (hold for Nathan P2 chord) |
| `B` | Bell |
| `P` | Pause/resume |
| `E` | E-stop (emergency brake + engine cut) |
| `Shift` + `R` | Reset simulation / retry scenario |
| `F1` or `?` | Keyboard shortcuts |
| `Esc` | Close keymap, briefing, debrief or audio mix |

On-screen controls: vertical red-LED rocker switches for **Batt / Fuel Pump / Gen Field / Eng Run / Dyn brake / Sander / Wet rail** (Wet rail becomes a green **Autopilot** rocker in scenarios), gold-plated battery **-1V / +1V / Recharge**, Start/Stop engine, throttle / **OVERSPEED** display + gold **NOTCH 8** button, reverser **R / N / D** with LED bar, train and independent brake levers, consist selector, MU toggle, A/B cab tabs and both-unit strip, grade, headlight, horn, bell, sound toggle, **Engine audio (SD40 / Cummins)** selector, audio mixer, reset, plus Time / Weather / Temp controls in Free run and the Autopilot total + route strip in scenarios.

## Browser support & storage

Tested in Chromium (Chrome / Edge). The embedded engine samples are Ogg Opus, which decode in Chrome, Edge and Firefox; if a sample cannot be decoded (for example Safari's Web Audio), the game falls back to a synthesized engine sound.

Best scores, the persistent Autopilot total (stored alongside scenario bests as `autopilotTotal` inside `cc206.best.v1`) and audio-mix levels are stored locally in `localStorage` (`cc206.best.v1` and `cc206.audio.v1`). Nothing is sent anywhere — the simulation is fully offline.

## Repository layout

```
index.html             the complete game (single self-contained file)
README.md              project overview and controls
CHANGELOG.md           release history
ENGINE-BEHAVIORS.txt   engine/thermodynamics/MU/autopilot handoff notes
LICENSE                MIT
```

## Credits

- Engine audio: big thanks to **Anthony Cini** for ["SD 40 locomotive engine start up"](https://www.youtube.com/watch?v=TxSklJP_-D0) (primary SD40 sample + fuel-pump whine) and **Ryan Hansen** for ["Big Cummins Backup Generator starting up"](https://www.youtube.com/watch?v=kFDi0UnELzE) (alternate quick-start sample) — both embedded in `index.html` and selectable under Cab controls.
- Locomotive references linked above; livery and scene are stylised illustrations drawn in SVG.
- Interface design pass follows the unslop checklist by Damir Sokolovsky (CC BY 4.0).
