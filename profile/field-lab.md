# Keeping a field lab running through a missed delivery

**Can a lab complete 24 jobs in an eight-hour shift if the 11 a.m. delivery never arrives?**

[![Camera orbit around the modeled field lab](https://raw.githubusercontent.com/Mapped-Assembly/OpenIndustries/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/native-render/field-lab-orbit.gif)](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/field-lab/README.md)

## Connect equipment to work

1. **Define the equipment.** The [hand-authored Form project](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/field-lab/fixtures/field-lab-pipette.form.json) lists the gantry, carriage, camera, and bill of materials. The [STEP model](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/field-lab/fixtures/field-lab-pipette.step) is available for geometry review.
2. **Check the motion.** The [OpenCAD exporter](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/field-lab/export-motion.py) samples the transfer at 97 positions over 24 seconds. The [recorded checks](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/field-lab/fixtures/pipette-motion.json) pass travel and alignment and detect a deliberately blocked path. Parts of the frame and equipment lack collision coverage, so full clearance remains unchecked.
3. **Run the shift.** OpenIndustries places the machine in the [3D lab](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/field-lab/fixtures/field-lab.oi.json). Its [runtime viewer](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/docs/architecture/field-lab-scene.md) maps job progress to the sampled motion. A paused job holds its pose. The orbit above shows the layout.

## Find the next constraint

The [resource model](https://github.com/Mapped-Assembly/OpenIndustries/blob/3888c0de1d32bbecbdf1601682d0e5403938d673/benchmarks/field-lab/simulate.mjs) admits one job per 15-minute slot. Six jobs arrive every two hours. Each uses two tips, one kit, 0.35 L of water, and 12 Wh. The comparison below keeps the baseline power assumptions fixed. The first two rows reproduce the reference cases. The other two use the same simulator with extra supplies and no delivery.

| Scenario | Tips | Kits | Water at start | Jobs finished | Water at close |
| --- | ---: | ---: | ---: | ---: | ---: |
| Scheduled delivery | 24 | 12 | 8 L | 24 | 6 L |
| Missed delivery | 24 | 12 | 8 L | 12 | 2.2 L |
| Missed delivery, extra supplies | 48 | 24 | 8 L | 18 | 0.1 L |
| Missed delivery, extra supplies and water | 48 | 24 | 10.5 L | 24 | 0.5 L |

**Why start with 10.5 L?** The 24 jobs consume 8.4 L. Housekeeping uses 1.6 L over eight hours. Starting with 10.5 L leaves 0.5 L at closing. Those extra 2.5 L restore the last six jobs when the kits and tips are already in place. The lab finishes with no spare tips or kits, so a second missed delivery would need a separate plan.

## Reproduce the shift comparison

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
