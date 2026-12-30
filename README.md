# Engine Lab

Three working engine models that run entirely in your browser: the
Lamborghini Aventador SVJ's 6.5-litre L539 V12, the supercharged
Kawasaki Ninja H2R inline-four and the two-stroke Suzuki RG500 Gamma
square-four. Switch between them at the top of the page.

One HTML file. No downloads, no libraries, no 3D model files, no textures
and no sound samples — the geometry, the physics and the exhaust notes are
all computed on the spot. It is built to run on an ordinary phone; no
WebGPU required.

**Live demo:** https://brgomd.github.io/engine-lab/

## The engines

### Lamborghini Aventador SVJ — L539 V12

| | |
| --- | --- |
| Layout | 60° V12, naturally aspirated |
| Bore × stroke | 95.0 mm × 76.4 mm |
| Displacement | 6,498 cc |
| Compression ratio | 11.8:1 |
| Firing order | 1-12-4-9-2-11-6-7-3-10-5-8 (every 60° of crank angle) |
| Idle / limiter | ≈850 rpm / 8,500 rpm fuel cut |
| Factory reference | 720 Nm @ 6,750 rpm · 770 CV @ 8,500 rpm |
| This model | 722 Nm @ 6,750 rpm · 768 CV @ 8,500 rpm |

### Kawasaki Ninja H2R — supercharged inline-four

| | |
| --- | --- |
| Layout | Inline-four, centrifugal supercharger |
| Bore × stroke | 76.0 mm × 55.0 mm |
| Displacement | 998 cc |
| Compression ratio | 8.3:1 |
| Firing order | 1-3-4-2 (every 180° of crank angle) |
| Idle / limiter | ≈1,200 rpm / 14,000 rpm fuel cut |
| Factory reference | 165 Nm @ 12,500 rpm · 310 hp @ 14,000 rpm |
| This model | 164 Nm @ 12,500 rpm · 308 hp @ 14,000 rpm |

The H2R's supercharger is part of the gas model, not a badge: pressure
ratio rises with impeller speed (about 2.4× atmospheric at the limiter,
impeller near 129,000 rpm), charge heating reduces air density, and the
supercharger's drive power — roughly 40 kW at full speed — is drawn from
the crank. Peak cylinder pressure reaches about 114 bar, against the
V12's 78 bar. The factory's 326 hp ram-air figure is not modelled; the
310 hp static figure is the calibration target.

### Suzuki RG500 Gamma — two-stroke square-four

| | |
| --- | --- |
| Layout | Square-four two-stroke, twin counter-rotating crankshafts, rotary disc valves |
| Bore × stroke | 56.0 mm × 50.6 mm |
| Displacement | 498 cc |
| Firing | Every 90° of crank angle (power stroke each revolution) |
| Factory reference | ≈95 PS @ 9,500 rpm |
| This model | 94 hp @ 9,500 rpm |

A real two-stroke cycle, not a reskinned four-stroke: port timing, crankcase
scavenging and expansion-chamber resonance produce the famous narrow
powerband — 31 Nm at 5,000 rpm, 70 Nm at 9,500, falling away by 10,500.
Premix smoke, plug fouling at sustained low rpm and lean-seizure damage are
part of the model.

## What is actually simulated

This is not an animation with numbers pasted on. Every gauge, curve and
sound is driven by the same simulation state, for both engines:

- **Exact slider-crank kinematics** for every cylinder, with correct
  connecting-rod angularity and piston-pin motion, checked by numeric
  self-tests (displacement, piston travel, rod-length invariant).
- **The full 720° four-stroke cycle** per cylinder, phased by the firing
  order, with valve-lift curves and spark advance.
- **Cylinder pressure** from a polytropic model with Wiebe heat release,
  manifold filling lag, rpm-dependent throttle pressure drop and
  heat-transfer loss. On the H2R the manifold is fed by the modelled
  supercharger, so boost, charge temperature and impeller speed are live
  telemetry.
- **Torque integrated from the pressure trace** over each 720° cycle, with
  cycle-mean torque, IMEP and BMEP derived from the simulated work — not
  from a lookup table.
- **Engine behaviour:** starter cranking, governed idle, fuel-cut limiter,
  gears with vehicle load, and temperature-driven cold-start idle. Rev
  response is modelled, not animated: rotating inertia (0.28 kg·m² on the
  V12), an ECU free-rev torque trim in neutral (spark retard, as the real
  car does with no load), and a progressive pedal map — a full-throttle
  free rev from idle to the limiter takes about a second, and lift-off
  falls back under engine braking.

## Things to try

- **Tune Lab** — build your own engine on top of the model: cam timing,
  compression ratio, spark map, fuel octane, header length and flywheel
  inertia, plus supercharger pulley and intercooler on the H2R. Every knob
  has a price. Push compression on low-octane fuel and it knocks — audibly,
  with ECU timing pull and accumulating damage until you repair it. Stock
  tune reproduces the factory calibration exactly; presets (Stock, Stage 1,
  Track) and a live dyno readout against stock show what your build gains.
- **Drag** — a full 402 m quarter mile against a deterministic ghost
  (stock, track, your best run, or a friend's build code simulated from
  its tune): burnout, christmas tree, reaction time, splits and trap
  speed. Stock model ETs: V12 10.37 s, H2R 9.65 s, RG500 11.60 s.
- **Challenges** — Dyno King (hit 800 CV / 360 hp inside knock, exhaust
  temperature and damage gates), Fault Diagnosis (a hidden fault you find
  by ear, chart and firing ring while the Fault Lab is locked away), Launch
  & Shift (reaction, clutch launch and scored upshifts), and a Daily
  Challenge seeded by date so everyone gets the same one. Scores produce a
  copyable code friends can paste and verify; personal bests are kept
  locally.
- **Fault Lab** — inject a misfire, an intake leak or spark retard. Each
  fault acts on the gas model, so it shows up everywhere at once. A
  misfire costs the V12 about 8.3% of mean torque; on the four-cylinder
  H2R the same fault costs about 24%. On the H2R an intake leak becomes
  a boost leak. Freeze the healthy curves first with **Freeze A** and watch
  the faulty ones diverge, with Δ torque and Δ IMEP readouts.
- **Pipe acoustics** — exhaust and intake are 1-D wave paths: blowdown
  pulses travel at the temperature-dependent speed of sound, reflect at
  area changes, and the returning wave's arrival against crank angle sets
  scavenging. Header length is physical pipe length, so the tuned rpm
  moves inversely with it, and the exhaust sound is synthesized from the
  computed tailpipe pressure waveform itself.
- **Driving it** — a spring-return throttle pedal (multi-touch, so you can
  shift while holding it), keyboard and gamepad input, upshift ignition
  cut with an exhaust pop, downshift auto-blip matched to the gear ratios,
  a per-engine limiter character, opt-in haptics, and a procedural dyno
  cell with cinematic camera. Tailpipe smoke and flame come from the
  model state — cold, misfire, damage and overrun — not from decoration.
- **Scenarios** — Cold Start, Dyno Pull, Launch Control and Tunnel Pull,
  adapted per engine. Any manual input interrupts a scenario.
- **Listening positions** — Cabin/Rider, Engine Bay, Exhaust and Tunnel,
  each with its own intake/exhaust mix and EQ. The H2R adds supercharger
  whine pitched by impeller speed and a blow-off chirp on throttle lift.
- **View modes** — Solid, Cutaway, X-Ray and Exploded, plus separate
  intake/exhaust visibility. Spark flash, flame growth and exhaust pulses
  follow the combustion model and stay hidden in Solid mode, as they
  should.
- **Instrumentation** — a 720° firing-order ring, live pressure and torque
  curves, click-to-inspect components with live state, cylinder isolation,
  slow motion and crank-angle stepping, cycle-data CSV export and a
  telemetry snapshot.

## Running it locally

Open `index.html` in any modern browser. That is all — there is no build
step, no server and nothing to install. Sound starts after your first
interaction, as browsers require.

## Honesty notes

Published figures — bore, stroke, compression ratio, firing order, peak
torque and power — are used as-is. Values the manufacturers do not
publish, such as connecting-rod length, cylinder spacing, gear ratios and
friction, are labelled in the app's Model panel as assumptions rather
than factory data. The calibration targets above are the model's own
output, reported against the factory references so you can judge the gap
yourself.

Known gaps, stated plainly: the V12's drag trap speed reads about
230 km/h against a published ≈218 km/h (roughly 2 km/h of that is
trap-averaging; forcing 218 through the vehicle parameters pushes the ET
to ≈10.6–10.9 s, so the gap is disclosed rather than tuned away). Score
and build codes carry checksums for comparison between friends; they are
not proof against forgery.

This is an engineering model for study and enjoyment, not factory CAD and
not a tuning tool. It is not affiliated with Automobili Lamborghini,
Kawasaki Heavy Industries or Suzuki Motor Corporation.

## Roadmap

Done so far, in order: tuning with knock and damage, scored challenges,
game feel (pedal, shifts, dyno cell), a third two-stroke engine with a
garage, one-dimensional pipe acoustics, and quarter-mile drag against a
ghost — each stage expert-tested before publication, then a final
adversarial review of the whole project.

Next candidates:

- Further engines on the same core, for side-by-side comparison
- More faults: valve timing, overheating, fuel quality
- A fuller vehicle model, and eventually the car around the V12

## License

[MIT](LICENSE) © 2026 brgomd. Use it, learn from it, build on it — keep
the copyright notice. Engine and model names belong to their respective
manufacturers; this project is not affiliated with them.
