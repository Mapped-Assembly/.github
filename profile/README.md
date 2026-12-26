# Mapped Assembly

We build open-source tools for machine design, physics simulation, and embodied AI.

[**FormaRust**](https://github.com/Mapped-Assembly/FormaRust) is our shared Rust runtime. It manages scene edits and runs MuJoCo simulations natively and [in the browser via WebAssembly](https://github.com/Mapped-Assembly/FormaRust/blob/main/docs/browser-runtime.md).

[![Exploded view of OpenCAD’s M90 brushless motor showing the shaft, rotor, windings, and housing](https://raw.githubusercontent.com/Mapped-Assembly/OpenCAD/main/docs/m90/assets/M90.webp)](https://github.com/Mapped-Assembly/OpenCAD/blob/main/docs/m90/cad/M90.stl)

**[View the M90 in 3D](https://github.com/Mapped-Assembly/OpenCAD/blob/main/docs/m90/cad/M90.stl)** · [Python source](https://github.com/Mapped-Assembly/OpenCAD/blob/main/docs/m90/cad/motor.py) · [STEP file](https://github.com/Mapped-Assembly/OpenCAD/blob/main/docs/m90/cad/M90.step?raw=true)

## Try an experiment

- **Design a part offline.** [Build Forma Studio from `dev`](https://github.com/Mapped-Assembly/FormaRust/blob/dev/docs/studio.md#build-the-html-from-dev). Open the standalone HTML file, change the bore of a V pulley in the part library, and export it as STEP. No AI model is required.
- **Test a robot’s grip.** In the [SO-101 simulation](https://github.com/Mapped-Assembly/OpenIndustries/tree/main/benchmarks/native-render/so101), a scripted controller picks up a can and sets it in a tray. With contact disabled on both finger pads, the simulation reports a failed grasp at 3.5 seconds.
- **Test how an agent adapts.** The [three-machine benchmark](https://github.com/Mapped-Assembly/FormaRust/tree/main/fixtures/e2e) remaps the controls before the third job. The agent completed all 45 simulated jobs across [nine sessions](https://github.com/Mapped-Assembly/FormaRust/blob/main/fixtures/e2e/results.csv). Native replay verified 248 commands.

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
