# Mapped Assembly

We build open-source tools to design machines, test them in simulation, and plan the work they do. Will a machine complete a move under load? Can a workspace finish a shift without its next delivery?

## From a design brief to a working simulation

[![Exploded and assembled views of the four-part instrument housing and the rotary inspection angles](https://raw.githubusercontent.com/Mapped-Assembly/.github/main/profile/housing.svg)](https://github.com/Mapped-Assembly/.github/blob/main/profile/case-studies.md#instrument-housing)

1. **Build the housing.** The [brief](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/evidence/guided-constraints/brief.txt) specifies an aluminum base, a steel lid, a brass panel, and a nylon cover. [FormaRust](https://github.com/Mapped-Assembly/FormaRust) on `dev` centers each attachment on its mounting face and exports a [STEP assembly](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/evidence/guided-constraints/assembly.step?raw=true).
2. **Test the design.** FormaRust uses the solid geometry and material densities to calculate mass and inertia. MuJoCo turns the 1.597 kg assembly through a four-move inspection cycle. In this test, adding 0.1 N·m of torque stops the run after the first move.
3. **Take the run offline.** Save the paused simulation as one HTML file, continue in a browser, and bring it back to Rust. In the [verified run](https://github.com/Mapped-Assembly/FormaRust/actions/runs/51887492210/job/160420932484), the resumed and uninterrupted simulations produced identical completion records and final feedback.

[**Reproduce the housing test**](https://github.com/Mapped-Assembly/.github/blob/main/profile/case-studies.md#instrument-housing) · [Build Forma Studio on `dev`](https://github.com/Mapped-Assembly/FormaRust/blob/dev/docs/studio.md#build-the-html-from-dev)

## From one machine to a whole workspace

| [Stock a shelf](https://github.com/Mapped-Assembly/OpenIndustries/tree/main/benchmarks/native-render/so101/json/unpack-to-storefront) | [Run a field lab](https://github.com/Mapped-Assembly/OpenIndustries/tree/main/benchmarks/field-lab) |
| :---: | :---: |
| [![A simulated SO-101 arm lifts a box from an open carton and places it on a shelf](https://raw.githubusercontent.com/Mapped-Assembly/OpenIndustries/main/benchmarks/native-render/so101/json/unpack-to-storefront/unpack-to-storefront.gif)](https://github.com/Mapped-Assembly/OpenIndustries/tree/main/benchmarks/native-render/so101/json/unpack-to-storefront) | [![Orbit around a field lab with workstations, a water tank, and solar panels](https://raw.githubusercontent.com/Mapped-Assembly/OpenIndustries/main/benchmarks/native-render/field-lab-orbit.gif)](https://github.com/Mapped-Assembly/OpenIndustries/tree/main/benchmarks/field-lab) |
| MuJoCo checks that both fingers touch the box and the shelf supports it after release. | A missed delivery cuts the lab’s simulated output from [24 jobs to 12](https://github.com/Mapped-Assembly/OpenIndustries/blob/main/benchmarks/field-lab/expected/results.json) in one shift. |

**How can the lab recover those 12 jobs?** OpenCAD models the pipette motion. OpenIndustries tracks the jobs and resources. In the [field lab case study](https://github.com/Mapped-Assembly/.github/blob/main/profile/case-studies.md#field-lab), extra kits and tips bring output to 18 jobs. Water becomes the next constraint. An extra 2.5 L at the start of the shift restores all 24 jobs without a delivery.

## How do you know a robot succeeded?

[![Three recorded FormaRust runs show the same robot lifting a blue block with different grip controllers](https://raw.githubusercontent.com/Mapped-Assembly/FormaRust/main/evidence/embodied-p5.3-v3/media/reference-5105-comparison.gif)](https://github.com/Mapped-Assembly/FormaRust/blob/main/evidence/embodied-p5.3-v3/report.md)

All three controllers lift the blue block. Only **V1 and V3** pass the hold check. The middle replay freezes at its last recorded pose when V2 triggers a simulation fault. [Compare the measurements across 21 grasp tests](https://github.com/Mapped-Assembly/FormaRust/blob/main/evidence/embodied-p5.3-v3/report.md).

The [three-machine benchmark](https://github.com/Mapped-Assembly/FormaRust/tree/main/fixtures/e2e) changes the controls before the third job. The agent completed all 45 simulated jobs across [nine sessions](https://github.com/Mapped-Assembly/FormaRust/blob/main/fixtures/e2e/results.csv). Native replay verified 248 commands.

## Choose a starting point

| Project | What you can do |
| --- | --- |
| [OpenForma](https://github.com/Mapped-Assembly/OpenForma) | Turn a brief into engineering models, wiring diagrams, a bill of materials, and assembly instructions. |
| [OpenCAD](https://github.com/Mapped-Assembly/OpenCAD) | Build parametric parts in Python. Explore the M90 motor in [3D](https://github.com/Mapped-Assembly/OpenCAD/blob/main/docs/m90/cad/M90.stl), [Python](https://github.com/Mapped-Assembly/OpenCAD/blob/main/docs/m90/cad/motor.py), or [STEP](https://github.com/Mapped-Assembly/OpenCAD/blob/main/docs/m90/cad/M90.step?raw=true). |
| [FormaRust](https://github.com/Mapped-Assembly/FormaRust) | Edit scenes, run MuJoCo natively or [in a browser](https://github.com/Mapped-Assembly/FormaRust/blob/main/docs/browser-runtime.md), and replay agent actions. |
| [OpenIndustries](https://github.com/Mapped-Assembly/OpenIndustries) | Place equipment in a 3D workspace and inspect jobs, inventory, and interruptions. |

## Contribute

Open an issue with a small model, the result you expected, and what happened. We welcome reproducible failures, documentation fixes, and pull requests.

Generated designs and simulations need independent engineering review before real-world use.
