# Mapped Assembly case studies

[Instrument housing](#instrument-housing) follows a mechanical design through CAD, physics, and offline replay. [Field lab](#field-lab) uses a separate model to ask how equipment and supplies limit a shift.

## Instrument housing

**Can the same design survive a change of runtime, and can the simulation detect a change of load?**

[![Exploded STEP solids, assembled housing and rotary inspection sequence](housing.svg)](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/evidence/guided-constraints/assembly.step)

### Build the assembly

The [brief](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/evidence/guided-constraints/brief.txt) places three attachments on a solid aluminum base. FormaRust records the [design decisions](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/evidence/guided-constraints/source.json) and [face constraints](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/evidence/guided-constraints/frame.json). The [physics exporter](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/crates/forma-service/src/guided/frame/physics.rs) rebuilds the geometry and rejects a part or assembly whose STEP bytes differ from the design record.

| Part | Local dimensions (mm) | Feature | Solid volume (mm³) | Nominal mass (g) |
| --- | --- | --- | ---: | ---: |
| [Aluminum base](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/evidence/guided-constraints/001-base.step) | 100 × 80 × 60 | Solid stock | 480,000 | 1,296.00 |
| [Steel lid](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/evidence/guided-constraints/002-lid.step) | 90 × 70 × 5 | 45 × 35 pocket, 1.25 deep | 29,531.25 | 231.82 |
| [Brass panel](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/evidence/guided-constraints/003-panel.step) | 40 × 50 × 4 | 20 × 25 opening | 6,000 | 51.00 |
| [Nylon cover](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/evidence/guided-constraints/004-cover.step) | 70 × 40 × 6 | 35 × 20 pocket, 1.5 deep | 15,750 | 18.11 |

[Download the assembled STEP file](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/evidence/guided-constraints/assembly.step?raw=true). The drawing projects its four solids. The left view separates the pieces for inspection.

### Turn the geometry into a test

FormaRust uses the remaining material after each cut to build the collision and inertia model. The assumed densities are 2,700, 7,850, 8,500, and 1,150 kg/m³ in table order. An independent OpenCascade integration of the STEP solids gives **1.59693 kg** and **0.00222244 kg·m²** about the vertical axis through the base center. Both match the [recorded simulation run](https://github.com/Mapped-Assembly/FormaRust/actions/runs/51887492210/job/160420932484) to the precision shown.

The ideal spindle targets −60°, 0°, +75°, then 0°, with a 200 ms hold at each target. The [test](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/scripts/html/verify_cad.py) runs an uninterrupted reference and then changes one condition at a time.

| Test | What happened |
| --- | --- |
| Resume offline | Rust paused at tick 1,232 and the native process stopped. Fresh Chromium sessions opened the standalone HTML offline and saved at ticks 1,262 and 1,462. Rust reimported the last file and finished at tick 2,814. All four completion records and final feedback matched the reference. |
| Apply 0.1 N·m during inspection | The loaded run faulted. Only the first move had a completion record. |
| Replace the brass panel with invalid STEP data | The exporter rejected the mismatch before creating the simulation package. |

This test treats all parts as one rigid assembly. It measures simulated motion and state continuity. It cannot establish fastener strength, manufacturing tolerances, or a safe operating torque.

### Reproduce the housing test

Use [FormaRust at the tested revision](https://github.com/Mapped-Assembly/FormaRust/tree/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679) from `dev`. Follow the Linux [build and browser setup](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/.github/workflows/execution.yml) through the Playwright installation, keeping the MuJoCo library directory on `LD_LIBRARY_PATH`. From the checkout root, run the verifier against the committed design files. No new model inference is needed.

```sh
python scripts/html/verify_cad.py target/cad-roundtrip
```

Inspect `cad-roundtrip.json` for the saved ticks, response to torque, and reference results. Open `Rotary-r0.html` in Chromium to continue from the first pause. With the optional OCP bindings installed, add `--step` to check the exported solids independently. To start from a new brief, follow the [guided CAD instructions](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/scripts/html/README.md#generate-physics-from-guided-cad).

## Field lab

**Can a lab complete 24 jobs in an eight-hour shift if the 11 a.m. delivery never arrives?**

[![Camera orbit around the modeled field lab](https://raw.githubusercontent.com/Mapped-Assembly/OpenIndustries/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/native-render/field-lab-orbit.gif)](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/field-lab/README.md)

### Connect equipment to work

1. **Define the equipment.** The [hand-authored Form project](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/field-lab/fixtures/field-lab-pipette.form.json) lists the gantry, carriage, camera, and bill of materials. The [STEP model](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/field-lab/fixtures/field-lab-pipette.step) is available for geometry review.
2. **Check the motion.** The [OpenCAD exporter](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/field-lab/export-motion.py) samples the transfer at 97 positions over 24 seconds. The [recorded checks](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/field-lab/fixtures/pipette-motion.json) pass travel and alignment and detect a deliberately blocked path. Parts of the frame and equipment lack collision coverage, so full clearance remains unchecked.
3. **Run the shift.** OpenIndustries places the machine in the [3D lab](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/field-lab/fixtures/field-lab.oi.json). Its [runtime viewer](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/docs/architecture/field-lab-scene.md) maps job progress to the sampled motion. A paused job holds its pose. The orbit above shows the layout.

### Find the next constraint

The [resource model](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/field-lab/simulate.mjs) admits one job per 15-minute slot. Six jobs arrive every two hours. Each uses two tips, one kit, 0.35 L of water, and 12 Wh. The comparison below keeps the baseline power assumptions fixed. The final two rows are additional runs using the same simulator with different opening stock.

| Scenario | Tips | Kits | Water at start | Jobs finished | Water at close |
| --- | ---: | ---: | ---: | ---: | ---: |
| Scheduled delivery | 24 | 12 | 8 L | 24 | 6 L |
| Missed delivery | 24 | 12 | 8 L | 12 | 2.2 L |
| Missed delivery, extra supplies | 48 | 24 | 8 L | 18 | 0.1 L |
| Missed delivery, extra supplies and water | 48 | 24 | 10.5 L | 24 | 0.5 L |

**Why 10.5 L?** The 24 jobs consume 8.4 L. Housekeeping uses 1.6 L over eight hours. Starting with 10.5 L leaves 0.5 L at closing. The lab finishes with no spare tips or kits, so a second missed delivery would need a separate plan.

### Reproduce the shift comparison

Run this in Bash or WSL with Git and Node.js 22 or newer. The numerical comparison uses only Node built-ins. It checks the [six reference scenarios](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/field-lab/expected/results.json) before testing the two extra stock levels.

```sh
git clone --filter=blob:none --no-checkout https://github.com/Mapped-Assembly/OpenIndustries.git lab-study
cd lab-study
git checkout 3888c0de1d32bbecbdf1601682d0e5403938d673 -- benchmarks/field-lab
node --input-type=module <<'JS'
import assert from 'node:assert/strict'
import {benchmark, simulate} from './benchmarks/field-lab/simulate.mjs'

const {results} = benchmark()
const stocked = {deliveryMinute: null, tips: 48, kits: 24}
const runs = [
  results.find(r => r.id === 'baseline'),
  results.find(r => r.id === 'missed_delivery'),
  {id: 'extra_stock', ...simulate(stocked)},
  {id: 'extra_stock_and_water', ...simulate({...stocked, waterL: 10.5})}
]
assert.deepEqual(runs.map(r => r.processed), [24, 12, 18, 24])
assert.deepEqual(runs.map(r => r.remaining.waterL), [6, 2.2, 0.1, 0.5])
console.table(runs.map(r => ({
  scenario: r.id, jobs: r.processed, waterLeftL: r.remaining.waterL
})))
JS
```

For the separate [3D viewer and durable replay](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/docs/architecture/field-lab-scene.md), use a full checkout. The counts above come from resource accounting. They describe a fictional shift and do not measure liquid handling, analytical quality, or real lab throughput.

[Back to Mapped Assembly](https://github.com/Mapped-Assembly)
