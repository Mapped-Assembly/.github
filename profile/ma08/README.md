# MA–08 landing experiment

[**Download MA-08.zip**](https://github.com/Mapped-Assembly/.github/raw/931e807dce080306b243ede4f0d0ee1a51797337/profile/ma08/MA-08.zip), extract it and open **ma08.html** in a browser. Everything runs locally. Try **Crosswind** and **Late gust** to give the vehicle the same disturbance at 1.8 s and 4.0 s. Choose **Calm**, then use either arrow key to choose your own timing. The simulator pauses at the first contact with deck height.

[![The MA–08 pilot corrects a crosswind and reaches the landing pad while the fixed plan drifts past it.](https://raw.githubusercontent.com/Mapped-Assembly/.github/931e807dce080306b243ede4f0d0ee1a51797337/profile/media/ma08.webp)](https://github.com/Mapped-Assembly/.github/raw/931e807dce080306b243ede4f0d0ee1a51797337/profile/ma08/MA-08.zip)

## What does the pilot do?

The six inputs are position relative to the center of the moving deck, relative horizontal speed, tilt, angular velocity, height and vertical speed. Eight tanh units and two linear outputs produce thrust per unit mass and a nozzle deflection. This gives (6 + 1) × 8 + (8 + 1) × 2 = **74 trained weights and biases**. The controller runs at 20 Hz. It has no information about when or how hard a gust will hit.

A teacher labels 24,000 synthetic states for imitation learning. It uses a linear quadratic regulator for rotation and lateral motion, and a target descent speed that depends on height. Training is offline. Only the learned pilot commands the live vehicle. Both commands are clipped to the simulated actuator limits.

The gold outline shows a second copy using the commands from a simultaneous undisturbed copy of the same flight. Both visible vehicles experience the same gust. They receive the same commands up to the disturbance. That isolates the effect of feedback against one open-loop baseline.

## Reproduce the test

Select **Run 200 trials**. To check the bundled WebAssembly independently, run the following with Node.js from the extracted directory.

```sh
node flight/verify.cjs ma08.html
```

The script checks matching calm trajectories at every tick, matching gust exposure, fixed command provenance and diverging actions after the gust. Two regression examples are excluded from the scores. The 200 other trials use xorshift32 with seed 0x4d413038. Each case has a matched calm control.

| Test condition | Live feedback | Fixed calm commands |
| --- | ---: | ---: |
| Calm air | 200 / 200 | 200 / 200 |
| One lateral gust | 156 / 200 | 0 / 200 |

Each run starts 36–50 m above the deck, up to 10 m off center, with ±1.5 m/s of relative horizontal velocity, 10–13 m/s downward velocity, ±0.1 rad of tilt and ±0.04 rad/s of angular velocity. A lateral acceleration of 2–5 m/s² acts for 0.75 s in a randomly chosen direction, starting between 0.6 and 2.6 s. These results describe this test distribution. Later disturbances can defeat the pilot.

At the first intercept with deck height, the foot span must fit within the 17 m illuminated zone. The thresholds are 1 m/s sideways at the midpoint of the feet, 2 m/s downward at the lowest edge, 5° tilt and 0.16 rad/s rotation. All 44 rejected live approaches exceeded the sideways speed limit. The fixed plan missed the target zone in 199 trials and exceeded the speed limit in one.

## Rebuild the simulator

Install the Rust wasm32-unknown-unknown target. The build uses the standard library, the included weights and geometry. It was tested with rustc 1.101.0 and Python 3. No network is needed once the compiler and target are installed.

```sh
python3 flight/build.py
node flight/verify.cjs ma08.html
```

To refit the model, use Python with NumPy 2.3.5, SciPy 1.17.0 and scikit-learn 1.8.0. Run the following before rebuilding. Numerical optimizer results can vary between systems.

```sh
OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 python3 flight/train.py
```

## Rebuild the geometry

The 22-body concept was made with the [FormaRust workbench](https://github.com/Mapped-Assembly/FormaRust/tree/81b9eb19ac4df438eaa4a9f2f12ea5e466c2e05d/crates/forma-core/src/workbench). Use that revision and copy flight/cad/ma08.rs to crates/forma-core/src/bin/ma08.rs in the FormaRust checkout. From the checkout run the following.

```sh
cargo run -p forma-core --bin ma08 -- ma08-output
```

The output includes an editable workbench load command, a STEP assembly in millimeters and projected silhouettes in meters. Copy ma08.json into flight/cad and rebuild to use the new projections. The integrator uses the engine pivot and outer edge of the landing feet. The visual proportions, trim and pilot training target the supplied vehicle.

## Scope

A custom Rust integrator advances planar motion at 120 Hz in the rest frame of a ship travelling at constant velocity. It models gravity, thrust, torque, angular damping and a lateral disturbance. Mass distribution is assumed. The camera, exhaust, background ocean and vessel are illustrations. No wave motion, post-contact balance, structural loading, drag model or flight hardware is evaluated. A pass means that the simulated first-contact limits were met.
