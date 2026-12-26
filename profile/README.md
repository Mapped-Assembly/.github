# Mapped Assembly

We build open-source tools for machine design, physics simulation, and embodied AI.

[**FormaRust**](https://github.com/Mapped-Assembly/FormaRust) is our shared Rust runtime. It manages scene edits and runs MuJoCo simulations natively and [in the browser via WebAssembly](https://github.com/Mapped-Assembly/FormaRust/blob/main/docs/browser-runtime.md).

| [Stock a shelf](https://github.com/Mapped-Assembly/OpenIndustries/tree/main/benchmarks/native-render/so101/json/unpack-to-storefront) | [Run a field lab](https://github.com/Mapped-Assembly/OpenIndustries/tree/main/benchmarks/field-lab) |
| :---: | :---: |
| [![A simulated SO-101 arm lifts a box from an open carton and places it on a shelf](https://raw.githubusercontent.com/Mapped-Assembly/OpenIndustries/main/benchmarks/native-render/so101/json/unpack-to-storefront/unpack-to-storefront.gif)](https://github.com/Mapped-Assembly/OpenIndustries/tree/main/benchmarks/native-render/so101/json/unpack-to-storefront) | [![Orbit around a field lab with workstations, a water tank, and solar panels](https://raw.githubusercontent.com/Mapped-Assembly/OpenIndustries/main/benchmarks/native-render/field-lab-orbit.gif)](https://github.com/Mapped-Assembly/OpenIndustries/tree/main/benchmarks/field-lab) |
| MuJoCo checks that both fingers touch the box and the shelf supports it after release. | A missed delivery cuts the lab’s simulated output from [24 jobs to 12](https://github.com/Mapped-Assembly/OpenIndustries/blob/main/benchmarks/field-lab/expected/results.json) in one shift. |

## Which grip holds?

[![Three recorded FormaRust runs show the same robot lifting a blue block with different grip controllers](https://raw.githubusercontent.com/Mapped-Assembly/FormaRust/main/evidence/embodied-p5.3-v3/media/reference-5105-comparison.gif)](https://github.com/Mapped-Assembly/FormaRust/blob/main/evidence/embodied-p5.3-v3/report.md)

All three controllers lift the blue block. Only **V1 and V3** pass the hold check. The middle replay freezes at its last recorded pose when V2 triggers a simulation fault. [Compare the measurements across 21 grasp tests](https://github.com/Mapped-Assembly/FormaRust/blob/main/evidence/embodied-p5.3-v3/report.md).

## Try an experiment

- **Design a part offline.** [Build Forma Studio from `dev`](https://github.com/Mapped-Assembly/FormaRust/blob/dev/docs/studio.md#build-the-html-from-dev). Open the standalone HTML file, change the bore of a V pulley in the part library, and export it as STEP. No AI model is required.
- **Test how an agent adapts.** The [three-machine benchmark](https://github.com/Mapped-Assembly/FormaRust/tree/main/fixtures/e2e) remaps the controls before the third job. The agent completed all 45 simulated jobs across [nine sessions](https://github.com/Mapped-Assembly/FormaRust/blob/main/fixtures/e2e/results.csv). Native replay verified 248 commands.
- **Inspect a motor assembly.** [View the M90 in 3D](https://github.com/Mapped-Assembly/OpenCAD/blob/main/docs/m90/cad/M90.stl) · [Python source](https://github.com/Mapped-Assembly/OpenCAD/blob/main/docs/m90/cad/motor.py) · [STEP file](https://github.com/Mapped-Assembly/OpenCAD/blob/main/docs/m90/cad/M90.step?raw=true)

## Repositories

| Project | What you can do |
| --- | --- |
| [FormaRust](https://github.com/Mapped-Assembly/FormaRust) | Check joint limits and contact during motion. On `dev`, [resume a paused simulation offline](https://github.com/Mapped-Assembly/FormaRust/blob/dev/scripts/html/README.md#resume-a-native-dwell-offline-166). |
| [OpenForma](https://github.com/Mapped-Assembly/OpenForma) | Turn a design brief into CAD, wiring diagrams, a bill of materials, and assembly instructions. |
| [OpenCAD](https://github.com/Mapped-Assembly/OpenCAD) | Write parametric models in Python and export parts and assemblies. |
| [OpenIndustries](https://github.com/Mapped-Assembly/OpenIndustries) | Lay out a workshop in 3D and inspect machine motion in the browser. |

## Contribute

A failed export or a robot grasp that looks wrong makes a useful test case. Open an issue in the relevant repository with a minimal example, the expected result, and what happened. Documentation fixes and focused pull requests are welcome.

Generated designs and simulations need independent engineering review before real-world use.
