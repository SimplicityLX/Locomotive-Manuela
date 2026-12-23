# Changelog

All notable changes to Locomotive-Manuela are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.2] - 2026-12-23

### Fixed
- **Fresh-load free-run NaN crash when opening the throttle**: the initial state object `S` was missing the new per-unit derate fields (`tempDerate`, `tempLatch`, `egtDerate`, `pFactor`, `notchMul`) that had been added to `makeUnitState()` and `resetBaseState()`. On a fresh page load in Free run (without a reset or scenario start), `tempDerate` was `undefined`, so the first step with throttle above idle computed `pFactor = NaN`, which propagated into engine HP, power, tractive effort and train speed (NaN wheel transforms, frozen/broken simulation). Added all five fields to the initial state and verified the real UI flow from a cold page load: breakers on, Start engine, slide throttle to Notch 8 — finite power/speed, zero console errors.
- **1.1.2 hotfix release**: v1.1.1 is superseded by v1.1.2; the v1.1.2 Release ships the fixed raw `index.html` asset.

## [1.1.1] - 2026-12-23

### Added
- **Smooth dynamic temperature derate (per unit)**: power ramps linearly from 100% at 95 °C coolant / 110 °C oil down to a 50% floor at 112 °C / 130 °C, while the RPM ceiling slides from the selected notch target toward 600 rpm and caps every notch including 9. Fast onset and slow recovery are smoothed, a small hysteresis hold keeps the derate latched until both coolant and oil cool below 93 °C / 108 °C, and the hard EGT protection at 615 °C (0.72 power factor, clears below 580 °C) is retained. Overheat never shuts the engine down.
- **Hidden 9th Overspeed notch**: press `9` with a running engine and dynamic brake off to unlock Notch 9 — 115% per running unit (1207.5 rpm, 2,587.5 hp, 1,932 kW, 285.2 kN TE cap). The 160 km/h speed clamp is removed entirely in Notch 9, heat builds rapidly into the dynamic derate, and `0`–`8` returns to normal. The throttle section is replaced by a red **OVERSPEED** display plus a gold **NOTCH 8** button; keymap updated. In scenarios Notch 9 disengages Autopilot automatically.
- **Scenario Autopilot**: a green rocker switch replaces Wet rail in scenarios. The player still starts every engine and closes Batt / Fuel Pump / Gen Field / Eng Run; Autopilot then drives throttle, reverser, train brake, DB, sander, speed limits, signals and the station stop, locking driving controls while active and restoring manual control when switched off. Each successful Autopilot ride adds **+10** to a persistent total shown top-right in scenarios (replacing the Free-run Time / Weather / Temp controls); failures add 0. Progress is stored as `autopilotTotal` inside the existing `cc206.best.v1` key, and the debrief reports the ride result.
- **Warning LED symbols**: the annunciator strip is now a 5×2 grid of 10 lamps, adding **High speed**, **Overspeed**, **Fuel** and **Undervoltage** (Overspeed also lights whenever Notch 9 is active).
- **Reverser UI**: buttons relabelled **R / N / D**, with a compact LED bar in the Reverser header showing REVERSE (orange), NEUTRAL (green) and FORWARD (white).
- **2× CC 206 multiple-unit operation** (included in 1.1.1): independent per-unit engines, batteries, fuel tanks, breakers, temperatures/derate and audio voices; A/B cab tabs and a both-unit strip; dual cutaway engines; dual blueprint locos with live A/B data plates; independent 115% output and heat per running unit in Notch 9. MU mode starts both units cold in Scenario 5.

### Changed
- **Drive column renamed Throttle**; throttle controls now swap between the normal 0–8 quadrant and the Notch 9 OVERSPEED display + gold NOTCH 8 button. Preset throttle buttons and driving controls are disabled and greyed while Autopilot is active.
- **Scenario top-right HUD**: Free-run Time / Weather / Temp controls are hidden in scenarios (fixed 20 °C); the Autopilot total panel and route strip sit below each other (desktop and narrow layout), with the narrow route strip placed clear of the power pill.
- **Cranking documentation corrected**: cranking progress is kept when Fuel Pump is switched on mid-crank; ignition needs both accumulated crank time and rail fuel pressure (≥300 units / ~3.0 bar). The older 1.1.0 notes claiming a fresh crank attempt were stale.
- **Release packaging**: v1.1.1 publishes the single-file `index.html` directly as a GitHub Release asset (featured download). No `source.zip` is uploaded; GitHub's auto-generated source archives remain available but are not the featured download.
- README, CHANGELOG and `ENGINE-BEHAVIORS.txt` updated for 1.1.1 and the MU/audio work landed after 1.1.0.

### Fixed
- **Per-unit audio isolation and hot-throttle startup handoff** (included in 1.1.1): each MU unit now owns completely separate startup/crank/loop/rev/pump/synth voices (`A.voices.A` / `A.voices.B`), so cranking or stopping one unit cannot hijack the other; restarting with the throttle already open skips the startup idle tail and rises directly into the rev layer.
- **Overheat/derate edge cases**: derate no longer drops to full power instantly while the latch lamp is still on (hold floor), and recovery is smooth without engine shutdown at the 50% power floor.
- **Notch 9 limit behaviour**: exiting Notch 9 above 160 km/h never snaps the speed down; normal notches stop further acceleration above the cap and let drag/brakes bring it back under before clamping again.

## [1.1.0] - 2026-12-23

### Added
- **SD40 engine audio sample** (default): Anthony Cini's *SD 40 locomotive engine start up*, split into its three parts — fuel-pump whine, starter crank, and idle — with a low-volume fuel-pump whine indicator and a long, realistic 12.9 s warm starter crank.
- **Engine audio selector** in Cab controls (under Sound on / Reset): switch between **SD40** and **Cummins** at any time, with different startup behaviour and the choice saved in `cc206.audio.v1`.
- **Warm-engine cold-start adaptation**: cold-start drag now depends on coolant/oil temperature as well as ambient air. A warm engine restarts easily even at -40 °C; a cold-soaked engine keeps the slow crank and higher voltage demand until it cools back toward ambient.
- **Battery reserve for long cranks**: capacity sized for at least two cold-soaked SD40 starts at -40 °C without recharging, with starter chatter and brownout protection still in place.
- **Vertical red-LED industrial rocker switches** for Batt, Fuel Pump, Gen Field, Eng Run, Dyn Brake, Sander and Wet Rail.
- **Gold-plated battery buttons** matching the GE builder-plate gold, with coloured inscriptions: `-1V` red, `+1V` green, `RECHARGE` blue.
- **Capacity gauge and analogue voltage meter**: the battery block now has an AM-radio-style sliding needle over a 36—74 V scale, plus a separate 0—100% capacity bar and percentage readout, since terminal voltage alone does not show remaining charge.
- **Cold-weather capacity limits**: battery state of charge is tracked separately from voltage; below ~50% capacity a cold-soaked engine sags harder and cranks slower, so 20—30% remaining can fail to start in the cold and drop into starter chatter, while a warm engine or a well-charged bank still starts.
- **Seamless fuel-pump whine indicator** from the SD40 recording; it ducks sharply from `0.16` to `0.022` once the engine fires, then returns when the engine is off.

### Changed
- **Fuel Pump on mid-crank starts a fresh ignition crank attempt**: dry-cranking progress no longer counts, and the engine must still crank through its temperature/voltage-dependent target before catching. The matching starter audio restarts in sync.
- **Crank loops rebuilt** on both samples: loop slices sit later in the steady cranking region, are longer (4.1–4.4 s on SD40, ~0.9–1.0 s on Cummins), play through a shuffled bag so all slices run before repeating, and overlap with a 60 ms equal-power crossfade (no gap or pause).
- **RPM start ramp**: catching the engine now ramps quickly and continuously from cranking speed through a short flare to idle, with the tachometer needle following, overshooting slightly and settling instead of jumping.
- **Cranking RPM stays bounded** (around 210–310 rpm warm) during long cranks instead of climbing indefinitely.
- **Continuous +1V additions while cranking** now speed the integrated crank progress smoothly, with a 1.5 V brownout-recovery hysteresis so repeated clicks do not flicker between chatter and cranking.
- **Rev-scaled battery charging**: engine charging is much slower than before — roughly `0.11%/s` at idle, `0.38%/s` at Notch 4 and `0.60%/s` at Notch 8 — and the capacity header switches to **Charging** while topping up.
- **Battery block relocated**: the battery section moved to the Drive column under the Reverser, swapping places with the Dyn brake / Sander / Wet rail switches in the Brake column to ease deck crowding.
- **Clearer battery feedback**: low-capacity cold cranking is distinguished from flat voltage in alerts and toasts, and `Recharge` restores both 68 V and 100% capacity.
- README expanded with current features, controls, scenario list, audio sample table, credits for both audio uploaders, and changelog link.

### Fixed
- **Crash / `NotSupportedError` after long cranking**: switching Fuel Pump on after prolonged no-fuel cranking could schedule the catch-only idle handoff before the startup fade-in ramp finished. The handoff curve now starts after the fade ends.
- **Premature catch on voltage addition**: catch timing now uses integrated crank-rate progress, so adding voltage speeds the crank rather than instantly triggering ignition.
- **Crank-loop pauses and early restarts**: eliminated the audible 20 ms slice gap, moved loops away from the start of the starter section, and lengthened the loop cycle.
- **Battery buttons**: fixed styles being overridden by the generic `.rbtn` rule (which squashed the buttons and clipped Recharge text) and replaced them with properly sized gold-plated controls.
- **Fuel-pump whine volume**: reduced and ducked once the engine runs, preventing the pump indicator from overpowering the engine idle.

## [1.0.0] - 2026-12-22

### Added
- Initial 1.0 release of the single-file CC 206 (GE CM20EMP) control-room simulator: Exterior, Engine cutaway and Blueprint views; Java landscape with Overcast/rain/time-of-day variants; five scored scenarios including Babaranjang 2× CC 206 MU.
- Manual cab setup with **Batt / Fuel Pump / Gen Field / Eng Run** breakers, 64 V / 74 V DC battery bank with resting/float/sag states, `-1V`/`+1V`/`Recharge` controls and low-voltage starter chatter.
- Ambient temperature slider (-40 °C to +40 °C) driving cold cranking and every engine thermodynamic metric (coolant, oil, EGT, boost, oil pressure, fuel burn, power/TE, thermal derate, fuel pressure), with illustration tint.
- GE 7FDL-8 cutaway with updated firing order `1R-1L-2R-2L-4R-4L-3R-3L`, GE GT601 generator / rectifier / DC bus / GE 761 motors, 123.6 kN/unit dynamic brake, Westinghouse 26-L brake physics, independent brake, brake fade, air reservoir limits and latched thermal derate.
- Fuel starvation choke-down, live fuel-rail pressure, responsive 1440×900 / 800×900 layout, text auto-fit, seamless embedded engine audio handoff, effects mixer, horn/bell and fallback synth.
- Round 3 P0/P1 audit fixes: Blueprint `.bp-box` wireframes, sleeper scroll direction, brake balance/adhesion, reservoir-capped release, thermal latch, keymap/briefing keyboard handling, contrast/readability and HUD overlap fixes.

[1.1.2]: https://github.com/SimplicityLX/Locomotive-Manuela/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/SimplicityLX/Locomotive-Manuela/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/SimplicityLX/Locomotive-Manuela/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/SimplicityLX/Locomotive-Manuela/releases/tag/v1.0.0
