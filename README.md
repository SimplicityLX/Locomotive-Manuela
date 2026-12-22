# Locomotive-Manuela

> Just a fun little side project — nothing too serious :)
>
> I'll keep working on it and adding random stuff until I get bored.

A single-file browser control-room simulator of Indonesia's **CC 206 (GE CM20EMP)** diesel-electric locomotive, operated by PT Kereta Api Indonesia (KAI).

Open [`index.html`](index.html) in a browser — no build step, no server, no dependencies, no network requests. Everything (artwork, physics, gauges, engine audio) lives in that one HTML file.

## About the locomotive

| | |
| --- | --- |
| Model | GE CM20EMP, built for KAI by GE Transportation (bogies by PT Barata Indonesia, motors by PT Pindad) |
| Prime mover | GE 7FDL-8, 4-stroke V8 turbodiesel, 8 cylinders, 2,250 hp (1,680 kW) @ 1050 rpm |
| Electric | GE 761 alternator, rectifier/inverter, 6 traction motors |
| Weight / layout | 90 t, C-C (Co'Co'), 1,067 mm cape gauge |
| Tractive effort | 248 kN starting, 207 kN continuous |
| Speed | 120 km/h operational (160 km/h record) |
| Brakes | Westinghouse 26-L air brake, dynamic braking |

Sources: [GE CM20EMP, Wikipedia](https://en.wikipedia.org/wiki/GE_CM20EMP) and [Wabtec C20ACi](https://www.wabteccorp.com/locomotive/light-weight-locomotives/c20aci-locomotive) (7FDL-8 rating: 2,250 hp @ 1050 rpm).

Idle speed (450 rpm), fuel burn, tank size (4,000 L), temperatures, boost and braking curves are tuned game approximations, not official KAI specifications.

## Features

- **Exterior view** — CC 206 in KAI white/blue/orange livery on a scrolling Java landscape (volcanoes, paddies, palms, joglo house, Purwosari station sign).
- **Engine cutaway** — the hood opens onto a live GE 7FDL-8 V8 bay: eight upright pistons in two offset rows, crankshaft, firing glow, turbo, aftercooler, GE 761 alternator, radiator and flow lines.
- **Blueprint view** — white-on-blue systems schematic with live outline gauges: engine → alternator → rectifier/inverter → six traction motors, coolant loop, 26-L brake circuit.
- **Simulation** — start/stop cranking, 8-notch throttle with governor lag, constant-power tractive-effort curve, wheel slip on wet rail, sander, dynamic brake, train brake with brake-pipe pressure, Light / Passenger / Coal consists, grade −1.5 % to +2.5 %, fuel burn and heat model.
- **Audio** — startup, idle and rev sounds are taken from an embedded recording of a large Cummins standby generator starting up; the idle loop runs at native pitch and a rev layer crossfades in at higher RPM.
- **RPM gauge needle** with spring/damper physics (lags, overshoots slightly, settles).
- **Horn and bell** synthesised with Web Audio (horn chord D + A, matching the CC 206's Nathan P2 tuning).

## Controls

| Input | Action |
| --- | --- |
| `0`–`8`, `↑` / `↓` | Throttle notch |
| `Space` | Dynamic brake on/off |
| `H` / `B` | Horn / bell |
| `P` | Pause |
| `E` | E-stop (emergency brake + engine cut) |
| `Shift` + `R` | Reset simulation |

On-screen controls: throttle ±, reverser (Fwd / Neutral / Rev), dynamic brake, sander, wet rail, train brake slider with quick Release / Emergency buttons, consist selector, grade slider, Start/Stop engine, Horn, Bell, Sound on/off, Reset.

## Browser support

Tested in Chromium (Chrome / Edge). The embedded engine sample is Ogg Opus, which decodes in Chrome, Edge and Firefox; if it cannot be decoded the game falls back to a synthesized engine sound. Safari does not decode Ogg Opus in Web Audio.

## Repository layout

```
index.html   the complete game (single self-contained file)
README.md    this file
LICENSE      MIT
```

## Credits

- Engine audio: big thanks to the uploader of ["Big Cummins Backup Generator starting up"](https://www.youtube.com/watch?v=kFDi0UnELzE) — embedded in `index.html`.
- Locomotive references linked above; livery and scene are stylised illustrations drawn in SVG.
- Interface design pass follows the unslop checklist by Damir Sokolovsky (CC BY 4.0).
