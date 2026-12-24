# Locomotive-Manuela

> Just a fun little side project — nothing too serious :)
>
> I'll keep working on it and adding random stuff until I get bored.

A single-file browser control-room simulator of Indonesia's **CC 206 (GE CM20EMP)** diesel-electric locomotive, operated by PT Kereta Api Indonesia (KAI).

Open [`LocomotiveManuela.html`](LocomotiveManuela.html) in a browser — no build step, no server, no dependencies, no network requests. Everything (artwork, physics, gauges, engine audio) lives in that one HTML file.

**Current release:** [Release 1.2.0](https://github.com/SimplicityLX/Locomotive-Manuela/releases/tag/v1.2.0) · [Changelog](CHANGELOG.md)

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

- **Three views** — **Exterior** (CC 206 in KAI white/blue/orange livery on a scrolling Java landscape with volcanoes, paddies, palms, joglo houses, route signals and station boards), **Cutaway** (SVG-only cutaway of the whole CC 206 with three depth modes: **Engine Room** default, **Full Cabin**, **Full Exposure**), and **Blueprint** (white-on-blue drafting schematic with live outline gauges, MR/BP/BC air values, GT601 bus volts, aux DC volts, transition stage and animated vent/recharge air lines).
- **Cutaway depth modes & live wiring** — the Cutaway tab shows three sub-pills (default **Engine Room**; Cutaway remembers the last choice). **Engine Room** cuts open the battery/electrical locker, GT601 generator, GE 7FDL-8, turbo/aftercooler/filters/governor and radiator while both cabs stay exterior with their cab interior ghosted ever so slightly on top (faint translucent console, gauges, levers, seat over the livery). **Full Cabin** opens the entire loco body (both control stands, locker, engine room, radiator); the bogies/wheels and diesel tank stay exterior with a very faint ghost of their cutaway internals (traction motors, gear wheels, springs, baffles, diesel level at 19% opacity) on top. **Full Exposure** additionally goes fully cut: both Co′Co′ bogies (axle-hung traction motors, gear wheels, coil springs, sand pipes, bolsters), the 4,000 L diesel tank (live fuel level + litres, slow rising diesel bubbles, baffles, pickup strainer, float sender, filler/vent), underframe air reservoirs/pipes/traction cables, and the coupled carriers (coach interior, coal cross-section). Cut lines are thin; Exterior hides every cutaway layer and ghost. Wires keep their own colours and widths; energised circuits get a thin animated white dotted flow that visibly travels along the wire (headlight Off/Dim/Bright speeds, battery bus, fuel pump + fuel pipes, glowplugs, mist cool, eng run, gen field, cranking, charging, traction, dynamic brake, coolant). The electrical locker mirrors the cab deck: 8 breaker widgets with moving toggles/LEDs, ring/spade terminals, braided battery straps, a copper bus bar, and both control stands' throttle/reverser/brake levers follow the live controls. The 7FDL-8 fires one cylinder at a time in true 1R-1L-2R-2L-4R-4L-3R-3L order with 1R–4R / 1L–4L labels; crank webs carry visible arms and pin bosses so every connecting rod visibly rides on its crank pin.
- **Real cab setup** — industrial vertical red-LED rocker switches (no auto-start) in a 2×4 breaker panel of 8 slots: **Batt**, **Fuel Pump**, **Gen Field**, **Eng Run**, **Glowplugs**, **Mist cool** (blue when on), **Speed Limit** (4-state rocker cycling Off → 120 → 150 → 180 km/h in black / orange / red / purple) plus the live **Fuel pressure** compact bar gauge (fill bar with a 3.0 bar ignition tick, green above ignition pressure and the numeric bar readout underneath). All rocker switches are shown as bare panel-mounted switch units — a metal housing with retaining screws and a tilting rocker, label underneath, no card tiles. Switch on **Batt**, **Fuel Pump**, **Gen Field** and **Eng Run**, then press **Start engine**. Turning Batt off makes the cab dead; Gen Field off gives 0 kN; Eng Run off cuts the engine; Fuel Pump off while running starves it out. In 2× MU each cab has its own breakers, battery, fuel tank and engine — use the A/B cab tabs and the both-unit strip.
- **Fuel, glowplugs & fuel lamp** — priming builds rail pressure; pulling the fuel pump while running makes the engine cough, choke down and stop. Cranking progress is kept when Fuel Pump is switched on mid-crank: ignition needs both accumulated crank time and ~3.0 bar rail pressure. Cranking itself never changes coolant/oil/EGT temperature — it only builds oil pressure. **Glowplugs** warm the block toward ~58 °C coolant / ~56 °C oil while off or cranking, slowly draining battery capacity with a small voltage sag and improving cold starts. The **Fuel** lamp lights if any powered unit has rail pressure below 3.0 bar or tank fuel ≤540 L. Tank level is shown to **0.01 L**. **Out of fuel (0 L)**: the starter is still allowed to crank (battery drains, oil pressure builds) but no fuel comes in — rail pressure stays at 0 and it never catches until refuelled. **Low fuel (below 20 L)**: rail pressure becomes unstable, driven by fuel-dependent supply plus pseudo-random flutter and pickup gulps, so the gauge and the engine run rough (idle hunts/droops, throttle rpm/power surge and sag with the rail pressure). At **10 L** the rail hovers around the 3.0 bar ignition threshold, so starting is flaky; below 10 L the chance of catching drops with the amount as pickup gulps get rarer; at **1 L and below** pressure is hard-capped below ignition, so it cranks but never starts. Below **3 L** idling is rough and flaky and a rolling-dice stall check (7 % per ~1.15 s at 3 L, rising steeply to ~93 % at 0.5 L, driven by pseudo-random pressure luck) can start a choke-down stall; notching up prevents/cancels the stall — the engine retains enough speed to rev again whenever pressure gulps return (at 0.5 L it chokes badly, rpm bouncing between droop and gulps, and low notches let it catch revs on pressure surges). Fuel burning down to 0 L while running stops the engine with Out of fuel. Each MU unit has its own tank, pressure curve and stall dice.
- **Dynamic temperature derate & EGT** — per-unit smooth derate: coolant 95→112 °C / oil 110→130 °C ramps power to a 50% floor while the rpm ceiling slides toward 600 rpm, with hysteresis hold and slow recovery. The exhaust-temperature derate is dynamic: 0 hp lost at 600 °C, −500 hp at 700 °C, then the same 5 hp/°C slope to the 50% power floor at 825 °C; hot exhaust also dumps extra heat into coolant and oil so their derates stack. Overheat never shuts the engine down. **Mist cool** holds coolant/oil just below derate onset (94 °C / 108 °C) while EGT still applies.
- **Driving physics** — 8-notch throttle (450–1050 rpm) plus hidden **Notch 9 Overspeed** (`9`, 115% per running unit: 1207.5 rpm, 2,587.5 hp, 1,932 kW rating, 285.2 kN TE cap; red OVERSPEED display + gold NOTCH 8 button, 0–8 exits). No hard speed clamp anywhere: speed is unlimited unless the **Speed Limit** breaker is set to **120**, **150** or **180** km/h, where a soft governor starts backing off engine load/rpm/heat 15 km/h below the target (quadratic curve) and settles just under it; the cutaway locker LED mirrors the active limit colour. Also governor lag, constant-power tractive-effort curve, wheel-slip adhesion, sander, wet rail, dynamic brake with changeover delay, Westinghouse 26-L brake pipe, independent brake and brake fade/heat. Reverser R / N / D with LED bar.
- **Diesel tank & merged Drive + Brake column** — the freed left column carries the **Diesel tank** block with a single **DIESEL - LEVEL** header (bar gauge 0–4,000 L with a low-fuel tick at 540 L, live litres + %, gold `-1L` / `+1L` / `Refuel` buttons following the selected MU unit). The amount is shown to two decimals (e.g. `3,600.00 L · 90%`) in the header, in the litres box and on the cutaway tank. The bar doubles as a drag slider with a knurled gold thumb/notch (click or drag to set, snapping in 10 L steps; arrow keys ±10 L, Shift ±100 L, Page ±500 L, Home/End) and the live thumb follows the fuel level; the litres box and -1L/+1L buttons work to 0.01 L. Next are the Reverser and the Battery. The second column merges **Throttle**, **Train brake** and **Independent brake** on one unified compact lever-bar layout (plus the Overspeed display, which swaps in for the throttle bar) with the cab switches (Dyn brake / Sander / Wet rail, or green Autopilot in scenarios) along the bottom. The **Grade - Steepness** lever also tilts the near world — scenery, ground, rails, train, trackside objects, headlight beams and slip sparks — with the current grade (smoothed, ±8°/4.8°), while the sky, hills and screen tints stay level.
- **Manual numeric entry** — every adjustable metric has a small always-visible number box beside its readout: **Diesel level** (0–4,000 L, 0.01 L steps), **Battery voltage** (36–74 V) and **capacity** (0–100 %), **Throttle** notch (0–8), **Train brake** (0–100 %), **Independent brake** (0–100 %), **Grade - Steepness** (−1.5 to +2.5 %), **Zoom** (55–100 %) and **Temperature** (−40 to +40 °C). Tap/click the box, type a number and press Enter or tap away; values are clamped to their min/max (e.g. brake 150 → 100 %, grade 9 → 2.5 %, zoom 10 → 55 %), Esc reverts, and Arrow Up/Down step the value. Boxes respect scenario locks (grade locked in scenarios; throttle/brake boxes disabled while Autopilot is driving).
- **Headlight & battery** — single three-state **Headlight** button in Cab controls cycles **Off → Dim → Bright** (default Off on launch/reset/scenarios). With the engine off and battery on, Dim/Bright drain ~0.02 / 0.04 %/s capacity with a small terminal-voltage sag; the running generator covers it. Lead-acid battery bank (~68 V rest, ~74 V float, capacity gauge, -1V/+1V/Recharge, cold-crank sag and starter chatter) is modelled per unit.
- **Consists, carriers & MU** — Light, Passenger, Coal 10 and Coal 20 consists show coupled carriers behind the loco at the same roof/floor height as the locomotive: 1 passenger coach, 1 coal hopper or 2 coal hoppers (visible coal loads, rotating wheels; solid exterior bodies outside Full Exposure). The whole consist — including 2× CC 206 MU and carriers — is scaled dynamically to fit the visible stage edge-to-edge, and a **Zoom** slider at the bottom-right of the stage defaults to **90%** and sets 55% (furthest zoom-out, centred) up to 100% (edge-to-edge fit), with headlights, sparks and trackside stop/signal anchors following the zoom; Reset returns zoom to 90%. The Zoom pill also has a manual % box. Independent 2× CC 206 MU mode has separate engines, batteries, fuel, breakers, temperatures/derate and audio voices per unit, A/B cab tabs, both-unit strip, dual cutaway bays (both follow the active depth mode) and dual blueprint locos with live A/B data plates.
- **Scenarios & scoring** — five scored runs: **Purwosari Morning Start**, **Argo Express**, **Southern Coal Haul**, **Monsoon Night Freight** and **Babaranjang Double-Header** (2× CC 206 MU). Each has a pre-run briefing, signals/limits, stop accuracy, schedule, fuel and smoothness scoring, a debrief breakdown, saved best grades, and a scenario-only green **Autopilot** rocker in place of Wet rail (player still starts engines/sets breakers; drives throttle, reverser, brakes, DB, sander, limits/signals and station stop; +10 per successful ride shown top-right, 0 on failure; Notch 9 disengages it).
- **Audio** — SD40 (default, long realistic crank) and Cummins (quick-start) samples with per-unit independent voices for MU, seamless crank/idle/rev handoff, starving choke-down, low-voltage chatter, and immediate hot-throttle response: opening throttle during the startup tail cancels the rest of the clip and crossfades ~0.2 s straight into the loop/rev layer. Synthesised Nathan P2 horn, bell, mixer, fallback synth.
- **Interface & phone layout** — 1440×900 exact-fit desktop, clean 800×900 narrow/tablet layout, and a dedicated **≤600 px phone layout** with a larger phone type scale: stage + compact HUD on top, the **Instruments / Drive / Brake / Train / Engine** tabs directly underneath the SVG illustration (sticky at the viewport top while scrolling long panels) grouping the deck per block (Drive = Throttle, Reverser, Diesel tank, Battery; Brake = Train brake, Independent brake, switches; Train = Consist, Grade - Steepness, Adhesion; Engine = engine order, breakers, cab controls), ≥44 px touch targets with full-size unified lever bars and 24 px-tall number boxes, the diesel bar thumb enlarged for dragging, a two-row fixed bottom bar fusing the top actions (Idle / Cruise / Full / ? / Reset / Pause) above the quick controls (Thr −/+, Brk −/+, E-stop), full-width cutaway depth pills and a compact 2-up MU unit strip with the zoom pill lifted clear of it (the number boxes keep the pill narrow on phones). Phone touch handling is scroll-safe: vertical or diagonal swipes scroll the page without toggling switches or moving sliders; controls respond only to deliberate taps, horizontal drags or (for the horn) a short deliberate hold. 10-lamp annunciator strip (Wheel slip, Hot engine, Derate, Brake fade, Low air, Dyn brake, High speed, Overspeed, Fuel, Undervoltage), reverser LED bar, text auto-fit, keymap, contrast and `prefers-reduced-motion`.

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
| `E` | E-stop (emergency brake + dynamic brake; engine stays running) |
| `Shift` + `R` | Reset simulation / retry scenario (also the top-bar **Reset** button next to Pause) |
| `F1` or `?` | Keyboard shortcuts |
| `Esc` | Close keymap, briefing, debrief or audio mix |

On-screen controls: 2×4 **Breakers** panel of bare rocker switches (Batt / Fuel Pump / Gen Field / Eng Run / Glowplugs / Mist Cool / Speed Limit + compact **Fuel pressure** bar gauge), Dyn brake / Sander / Wet rail (green **Autopilot** in scenarios) bare rockers, gold-plated battery **-1V / +1V / Recharge** and diesel tank **-1L / +1L / Refuel** buttons plus the draggable diesel bar and manual number boxes on every adjustable metric, Start/Stop engine, throttle / **OVERSPEED** display + gold **NOTCH 8** button, reverser **R / N / D** with LED bar, train and independent brake levers, consist selector, MU toggle, A/B cab tabs and both-unit strip, **Grade - Steepness** lever, three-state **Headlight** button in Cab controls, horn, bell, sound toggle, **Engine audio (SD40 / Cummins)** selector, audio mixer, top-bar **Reset**, plus Time / Weather / Temp controls in Free run and the Autopilot total + route strip in scenarios. On phones (≤600 px) use the per-block tabs under the illustration and the two-row bottom bar (actions above throttle/brake/E-stop).

## Browser support & storage

Tested in Chromium (Chrome / Edge). The embedded engine samples are Ogg Opus, which decode in Chrome, Edge and Firefox; if a sample cannot be decoded (for example Safari's Web Audio), the game falls back to a synthesized engine sound.

Best scores, the persistent Autopilot total (stored alongside scenario bests as `autopilotTotal` inside `cc206.best.v1`) and audio-mix levels are stored locally in `localStorage` (`cc206.best.v1` and `cc206.audio.v1`). Nothing is sent anywhere — the simulation is fully offline. The `cc206.best.v1` / `cc206.audio.v1` keys are unchanged.

## Repository layout

```
LocomotiveManuela.html   the complete game (single self-contained file)
README.md                project overview and controls
CHANGELOG.md             release history
LICENSE                  MIT
```

## Credits

- Engine audio: big thanks to **Anthony Cini** for ["SD 40 locomotive engine start up"](https://www.youtube.com/watch?v=TxSklJP_-D0) (primary SD40 sample + fuel-pump whine) and **Ryan Hansen** for ["Big Cummins Backup Generator starting up"](https://www.youtube.com/watch?v=kFDi0UnELzE) (alternate quick-start sample) — both embedded in `LocomotiveManuela.html` and selectable under Cab controls.
- Locomotive references linked above; livery and scene are stylised illustrations drawn in SVG.
- Interface design pass follows the unslop checklist by Damir Sokolovsky (CC BY 4.0).
