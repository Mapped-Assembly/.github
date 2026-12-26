# Checking a hydraulic pump replacement

A fixture needs 100 cm³ of oil to move its clamp into position before the next operation. The drive turns at 1,450 rpm and the move has five seconds. **Can a smaller-displacement pump keep up?**

This is a worked example with a real pump family and an assumed clamp duty. It covers the approach stroke. A separate analysis would be needed for clamping force and pressure buildup.

[![Exploded illustration of the PR4 reconstruction](pr4-exploded.webp)](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/crates/forma-core/src/guided/cad/radial/pump.rs)

## Check the mounting interfaces

The [Bosch Rexroth PR4 series 1X catalog](https://www.pressoil.it/share/download/050054400-1548673128bosch-rexroth-pr4-1-pump-pompa-ra11260.pdf#page=6) gives a common installation drawing for the single-pressure-port configuration. We used the keyed-shaft version of the [0.63 cm³/rev pump, R900345609](https://buyrexroth.com/product/R900345609), as the CAD reference.

[FormaRust’s model](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/crates/forma-core/src/guided/cad/radial/pump.rs) reproduces the nominal 50 mm pilot, 14 mm shaft, and 63 mm mounting bolt circle. The illustration separates the components for visibility. The internal geometry is approximate. The model omits galleries, check valves, threads, and fit tolerances. Matching these three dimensions alone cannot establish interchangeability.

## Follow one turn of the shaft

The orange eccentric rotates off the shaft centerline. Its outer ring pushes each piston outward in turn. Springs keep the three shoes against the ring as it rotates away. The [Forma Studio experiment](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/docs/pr4.md) drives just the shaft in MuJoCo and sums the outward piston travel multiplied by piston area.

The [recorded offline run](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/evidence/studio/pr4.json) measured **0.630509 cm³ per revolution** over 1,447 complete turns after excluding the start and end turns. The throw was calibrated to the catalog displacement, so this checks the mechanism and the integration method. The browser and native STEP files matched byte for byte. The geometry test checked 40 solids at the home pose and sampled the rotation at 30° intervals.

[Build and inspect the model](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/docs/pr4.md#reproduce) on the tested FormaRust development revision. Switch between the housing, cutaway, and drive views, or export the assembled STEP.

## Check the deadline

![The two ideal clamp strokes stop at the five-second mark](clamp.svg)

The clamp comparison uses [catalog displacements](https://www.pressoil.it/share/download/050054400-1548673128bosch-rexroth-pr4-1-pump-pompa-ra11260.pdf#page=4) for both sizes. Only the 0.63 model went through the mechanical simulation. For a constant-speed drive feeding one cylinder, ideal stroke time in seconds is **60 × volume ÷ (displacement × rpm)**.

| Pump displacement | Ideal flow | Time for 100 cm³ | Position at 5 seconds |
| --- | ---: | ---: | ---: |
| 1.00 cm³/rev | 1.450 L/min | 4.14 s | At the stop |
| 0.63 cm³/rev | 0.9135 L/min | 6.57 s | 76.1% of travel |

The smaller pump falls **23.875 cm³ short**. The larger one clears this timing screen, but its pressure rating differs. Neither the mount check nor the ideal flow calculation qualifies a replacement for service.

## Change the job

[Download the standalone comparison](https://github.com/Mapped-Assembly/.github/raw/refs/heads/main/profile/compare.html) and open it in a browser. Leave the speed and deadline unchanged, then reduce the volume to 75 cm³. The smaller pump now needs 4.93 seconds. That leaves about 0.07 seconds of ideal margin, which even small losses could consume.

The cross-section shows the smaller pump in slow motion. The cylinders show ideal travel against the clock. The calculator runs locally and uses no network services or model weights.

[Back to Mapped Assembly](https://github.com/Mapped-Assembly)
