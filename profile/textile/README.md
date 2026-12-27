# T–01 · Heater inserts

Eight inserts leave one roll. The third has a break in its conductor. Can the line catch the faulty panel without throwing away a good one when the tester itself fails?

[Download the lab and source](./T01-Heater.zip), unzip it and open **T01-Heater.html** in a modern browser. The simulation runs offline. The first view starts at T03's feed stroke, 16.05 s into the batch. Select **Start over** to see the empty line.

## Follow T03

Select **Braid** to watch a heated shoe lay a conductor across the fabric. A small red mark magnifies the injected break. Choose **Bond** to see two punches pick up terminals and press them onto the ends of that same trace. Choose **Test**, then select the **Probe tips** camera. Watch both spring tips make contact.

With **Broken braid**, the probes seat but the circuit is open. On **Sort**, the gripper takes T03 to the red tray. The meter can already be testing T04 while T03 moves.

Now select **Raised right probe** and **Run to result**. One probe has no load. The tester withholds the reading and the conveyor stops. Select **Reseat probe** and **Run to result**. Both contacts qualify, the retest yields 7.90 Ω and all eight inserts pass.

## What each operation must prove

| Station | Input and action | Release condition |
| --- | --- | --- |
| 01 · Cut | A powered nip draws 160 mm off a 120 mm web. The hold-down clamps it and the shear separates it. | A distinct 120 × 160 mm blank exists, the roll balance decreases and the knife and clamp retract. |
| 02 · Lay | Register the first end. Pay out coated conductive braid through the pressure shoe along eight passes and seven turns. Trim into the catcher. | The programmed path is complete, the tail is accounted for and the head clears the part. |
| 03 · Bond | Reserve one pre-coated terminal from each magazine. Lift both, move over the two trace ends, lower, press and retract. | Both terminals belong to the insert and the press is clear. |
| 04 · Test | Lower both probes. Check the two normal forces independently, then sample a simulated constant-current meter. | A qualified reading admits a disposition. A missed probe holds the insert for reseating and a new stroke. |
| 05 · Sort | Pick up the measured insert, raise it above the tray walls, traverse, descend to the current stack height and release. | The serial enters one tray. The empty head retracts before the next index. |

The belt advances all occupied positions by one 240 mm pitch together. Each station must clear before the next index. **Stop meter** blocks the next test while active jobs finish. There is no invisible buffer to absorb material indefinitely. **Restart meter** releases the waiting work.

## Test results

| T03 condition | T03 result | Batch result |
| --- | --- | --- |
| No fault | 7.90 Ω | 8 accepted |
| Broken braid | Open circuit | 7 accepted, 1 quarantined |
| High resistance at a tab | 10.66 Ω | 7 accepted, 1 quarantined |
| Right probe raised 4 mm | No reading | 2 accepted, T03 held, line stopped |
| Probe reseated and retested | 7.90 Ω | 8 accepted |

The ordinary batch has 160 completed operations and transfers. Each of the eight inserts has 20 receipts, including four belt transfers. The probe recovery adds a failed stroke and a service operation. **Save run** exports the project, operator inputs, committed ledger, current serial positions, circuit results and raw fixture samples. The project includes planned actions. The snapshot records what has actually completed by the selected time.

### Material accounting

The [vest's chest drawing](https://github.com/isayahc/isayahc.github.io/blob/5574b1ad35245f37922d6993127056e22262d090/textile/engine/src/bin/pads.rs) supplies the flat pattern. The FormaRust CAD kernel unites the two half-traces and derives length from analytic volume divided by the 2.4 × 0.12 mm cross section. Eight straight runs of 82 mm and seven semicircles of radius 9 mm give 853.920337 mm. The STEP export covers the nominal fabric and trace, before terminal attachment.

| Stock | Opening allocation | After eight cuts |
| --- | --- | --- |
| 120 mm web | 1,480 mm | 1,280 mm in inserts, 200 mm retained |
| Coated braid | 6,980 mm | 6,831.363 mm in inserts, 48.637 mm trim, 100 mm retained |
| Bonding terminals | 16 pieces | 16 attached, none left |

Each cut consumes 860 mm. The factory ledger uses whole millimetres and records 854 mm installed plus 6 mm trim per insert. The geometry, electrical model and payout use unrounded length. A quarantined panel keeps its materials. The red gap illustrates a break without removing a second piece of braid.

### Simulation boundaries

- [FormaRust](https://github.com/Mapped-Assembly/FormaRust/tree/81b9eb19ac4df438eaa4a9f2f12ea5e466c2e05d) builds the CAD solids and runs its virtual factory scheduler and lifecycle ledger in the browser. Job dependencies, stock, shared resources and operator commands determine the schedule. The viewer poses the mechanisms from those receipts.
- At startup the FormaRust browser runtime with MuJoCo 4.1.0 integrates two isolated probe strokes at 1 ms intervals against fixed terminals. It reuses the traces for identical fixtures. The tips act as 700 N/m compliant position drives with damping in a gravity-compensated setup. Every 10 ms sample from 800 to 1,700 ms must show 0.80–1.50 N per tip. A seated tip settles near 1.12 N. A missed tip reads 0 N.
- The scenario sets the conductor or contact fault. The illustrative DC model uses 9.2 Ω/m, combined contacts of 0.04 Ω or 2.80 Ω, a 10 mA target and a 2 V limit. Values from 7.40 to 8.50 Ω pass. The acceptance window is specific to this example.
- The line uses kinematic roll feed, indexed belt motion, a heat-bonding applicator, pre-coated tabs and a vacuum gripper. It assumes registration, retention, adhesion and clearance after each prescribed stroke. It does not solve cloth mechanics, adhesion, thermal performance, vacuum pressure, durability or operator safety. This test checks an insert's circuit before garment assembly. It does not certify a wearable heater.

## Reproduce the checks

Keep the supplied HTML alongside the files. The first build extracts missing runtime dependencies from the inline payload. Python 3.11+ and Node 22+ suffice for the first two commands.

```sh
python3 build.py
node verify.mjs
```

The checks replay every inventory revision, validate serial continuity and transfer timing, exercise bad contact, hold and recovery, and require a 1 mm overdraw in an intentionally corrupted blank to return BALANCE.

Optional browser tests use Python Playwright and Chromium. The movie also requires Pillow. Set the environment variable `CHROMIUM` if using a custom executable.

```sh
python3 browser.py
python3 browser.py --gpu
python3 movie.py
```

The README clip samples the same offline lab at selected times and skips waiting periods. Three.js r180 supplies the scene. WebGL 2 and a CPU rasterizer share the geometry. Bundled notices are in **licenses.txt**.
