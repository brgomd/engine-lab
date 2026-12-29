# V12 Engine Lab

A working model of the Lamborghini Aventador SVJ's 6.5-litre L539 V12 that
runs entirely in your browser.

One HTML file. No downloads, no libraries, no 3D model files, no textures and
no sound samples — the geometry, the physics and the exhaust note are all
computed on the spot. It is built to run on an ordinary phone; no WebGPU
required.

**Live demo:** https://brgomd.github.io/engine-lab/

## The engine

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

## What is actually simulated

This is not an animation with numbers pasted on. Every gauge, curve and sound
is driven by the same simulation state:

- **Exact slider-crank kinematics** for all twelve cylinders, with correct
  connecting-rod angularity and piston-pin motion, checked by numeric
  self-tests (displacement, piston travel, rod-length invariant).
- **The full 720° four-stroke cycle** per cylinder, phased by the real firing
  order, with valve-lift curves and spark advance.
- **Cylinder pressure** from a polytropic model with Wiebe heat release,
  manifold filling lag, rpm-dependent throttle pressure drop and
  heat-transfer loss. Peak pressure at full load is about 78 bar.
- **Torque integrated from the pressure trace** over each 720° cycle, with
  cycle-mean torque, IMEP and BMEP derived from the simulated work — not
  from a lookup table.
- **Engine behaviour:** starter cranking, governed idle, fuel-cut limiter,
  seven gears with vehicle load, and temperature-driven cold-start idle.

## Things to try

- **Fault Lab** — inject a misfire (cylinder 5 by default), an intake leak
  or spark retard. Each fault acts on the gas model, so it shows up
  everywhere at once: a misfire drops mean torque about 8.5%, roughens the
  idle, kills that cylinder's flame and exhaust pulse, and breaks the firing
  rhythm you hear. Freeze the healthy curves first with **Freeze A** and
  watch the faulty ones diverge, with Δ torque and Δ IMEP readouts.
- **Scenarios** — Cold Start, Dyno Pull, Launch Control (0–100 km/h in about
  2.9 s from the clutch and traction model) and Tunnel Pull. Any manual
  input interrupts a scenario.
- **Listening positions** — Cabin, Engine Bay, Exhaust and Tunnel, each with
  its own intake/exhaust mix, EQ and stereo treatment of the two banks.
- **View modes** — Solid, Cutaway, X-Ray and Exploded, plus separate
  intake/exhaust visibility. Spark flash, flame growth and exhaust pulses
  follow the combustion model and stay hidden in Solid mode, as they should.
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
torque and power — are used as-is. Values Lamborghini does not publish,
such as connecting-rod length, cylinder spacing, gear ratios and friction,
are labelled in the app's Model panel as assumptions rather than factory
data. The calibration targets above are the model's own output, reported
against the factory references so you can judge the gap yourself.

This is an engineering model for study and enjoyment, not factory CAD and
not a tuning tool. It is not affiliated with Automobili Lamborghini.

## Roadmap

- One-dimensional gas dynamics in the intake and exhaust, so pressure waves
  and sound come from pipe lengths rather than approximations
- More faults: valve timing, low compression, overheating, fuel quality
  and knock
- A fuller gearbox and vehicle model
- Further engines on the same core, for side-by-side comparison
