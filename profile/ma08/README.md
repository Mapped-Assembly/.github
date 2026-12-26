# MA–08 · A neural pilot at sea

[![A gust knocks the MA–08 off course. The pilot steers back to the moving ship and settles on four feet. The gold outline misses the pad.](https://raw.githubusercontent.com/Mapped-Assembly/.github/6fb5a0f8f2baf5863fecc840c21dc06f0c22f63b/profile/media/ma08.webp)](https://github.com/Mapped-Assembly/.github/raw/6fb5a0f8f2baf5863fecc840c21dc06f0c22f63b/profile/ma08/MA-08.zip)

[**Download the lab**](https://github.com/Mapped-Assembly/.github/raw/6fb5a0f8f2baf5863fecc840c21dc06f0c22f63b/profile/ma08/MA-08.zip), unzip it and open **MA-08-3D.html** in a current browser. All geometry, physics, network weights and rendering dependencies are embedded.

- Choose **Crosswind** and watch the rocket lean back toward the moving deck.
- Switch to **Overhead** and try **Late gust**. The same 0.75 s disturbance arrives at 4 s instead of 1.8 s.
- Use **Calm** and press an arrow key to choose when and in which direction to disturb the vehicle. The ship’s bow defines the right arrow.
- Drag to orbit, pinch or scroll to zoom, or double-click to reset. Use **+50 ms** to move through the approach one policy interval at a time.
- **Save STEP** exports the 22-body FormaRust assembly. **Save run data** captures the current physics frame, task feedback, inputs and scores.

## What runs each step?

The HTML embeds [FormaRust dev at 81b9eb1](https://github.com/Mapped-Assembly/FormaRust/tree/81b9eb19ac4df438eaa4a9f2f12ea5e466c2e05d). Its CAD workbench evaluates the editable design on load. The 3D renderer consumes the resulting body meshes.

The [FormaRust browser runtime](https://github.com/Mapped-Assembly/FormaRust/blob/81b9eb19ac4df438eaa4a9f2f12ea5e466c2e05d/docs/browser-runtime.md) verifies the machine package and model pin, commands the moving platforms, advances the task and checks physics feedback. A local adapter supplies thrust, lateral gusts, angular damping and engine torque to the free bodies through the external force interface. MuJoCo 4.1.0 integrates position, orientation and velocity and resolves collisions at 120 Hz. The display reads these results.

The adapter in this kit extends the browser host for this experiment. The upstream Rust crates are unmodified. The flight adapter judges landing success separately from the deck motion task. The run file contains both records. The deck task can still be in progress at the end of the landing window.

Three.js 0.180.0 displays the scene using WebGL 2. A software renderer can draw the same triangles when WebGL 2 is unavailable. Append `#software` to the local URL to force this mode.

## A shared 74-parameter policy

An eight-unit network receives six inputs per axis and predicts a nozzle adjustment and thrust command. It runs twice at each 20 Hz decision, once for each horizontal axis. The two evaluations share the same weights. Their steering outputs determine a two-axis nozzle direction, and their thrust commands are averaged.

The inputs are horizontal offset, relative speed, tilt, tilt rate, height and vertical speed. The network was trained by imitation on 24,000 planar states. The same weights are used in 3D without further training. The adapter transforms the commands into forces and moments. The gust timing and direction are hidden from the pilot.

## Reproduce the test

Select **200 flights** and **Run trials**. The experiment uses three independent vehicle and deck pairs in one physics model. Collision masks prevent the copies from interacting. Each trial starts them in the same state.

| Controller | Successful landings |
| --- | ---: |
| Live feedback under a gust | 136 / 200 |
| Fixed calm-flight commands under the same gust | 0 / 200 |
| Live feedback in calm air | 199 / 200 |

The gold outline shows the disturbed vehicle using commands from the simultaneous calm reference. It stops at first contact or deck height to show the miss distance. The fixed plan tests the value of feedback against a single open-loop baseline.

The seeded set uses xorshift32 with seed 0x4d413038. Starting offsets span ±9 m longitudinally and ±7 m transversely. Heights span 36–50 m, with downward speed 10–13 m/s. Each initial horizontal speed is within ±1.5 m/s, each tilt component within ±0.09 rad and each tilt rate within ±0.04 rad/s. The lateral acceleration is 2–5 m/s² for 0.75 s in a random direction, starting 0.6–2.6 s after launch. The example flights and manual interventions are excluded.

All four feet must fit within a 17 m square at contact. First-contact limits are 1 m/s sideways, 2 m/s downward, 5° tilt and 0.16 rad/s rotation. All four feet must then hold deck contact for 36 consecutive steps within 5.5 s while relative speed stays under 0.15 m/s, rotation under 0.06 rad/s and tilt under 2°. The live pilot failed 49 speed checks, seven attitude checks and eight settling checks. These results supersede the planar experiment and use different criteria.

## What is modeled?

The rocket is a six-degree-of-freedom rigid body with fixed mass and inertia, a cylindrical hull collider and four box-shaped contact pads. The engine pivot and pad layout follow the CAD model. The ship uses a flat collision deck on a servo-driven slide. It accelerates toward 2 m/s. Waves, wake, exhaust, painted surfaces and deck equipment are visual details. The experiment omits hydrodynamics, aerodynamic flow, fuel depletion, leg flex and structural damage. It is a simulation example with no hardware validation.

## Rebuild the experiment

Run `python3 build.py` in the extracted kit. It reads the bundled WebAssembly and vendor code from the supplied HTML and rebuilds the model, configuration pins, host adapter and presentation from source. Keep the original HTML in place for this step. The only Python build dependency is the standard library.

For a full upstream build, use the pinned [FormaRust browser instructions](https://github.com/Mapped-Assembly/FormaRust/blob/81b9eb19ac4df438eaa4a9f2f12ea5e466c2e05d/docs/browser-runtime.md). Place the two generated files forma_wasm.js and forma_wasm_bg.wasm in fr alongside integration-state.js. Use the single-threaded distribution of @mujoco/mujoco 4.1.0 for mj/mujoco.js and mj/mujoco.wasm. The two Three.js module builds belong in vendor. Third-party notices are included in the HTML and archive.

For the geometry, copy flight/ma08.rs to crates/forma-core/src/bin/ma08.rs in that FormaRust checkout and run `cargo run -p forma-core --bin ma08 -- ma08-output`. The folder contains STEP, the editable load command and measured geometry. Replace the matching files in flight before rebuilding. The collision proxy shapes target this airframe and must be reviewed for a changed design.

To check the offline build, install Python Playwright and its Chromium browser, then run `python3 verify.py`. You can also set `CHROMIUM` to a compatible executable. The test disconnects the page from the network, checks the FormaRust clock and poses, verifies the two example outcomes and reruns all 200 trials.

The original training script uses NumPy 2.3.5, SciPy 1.17.0 and scikit-learn 1.8.0. To refit, run `OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 python3 flight/train.py` before rebuilding. Numerical optimization can vary by platform. The original weights and per-trial results are included.
