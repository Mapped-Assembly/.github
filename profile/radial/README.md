# FormaRust radial drive

Open **forma-radial.html** in a desktop browser with WebGL 2 enabled. All CAD generation and physics run locally. The first run starts with one bank.

## Put 96 followers on one motor

Choose **8** under **Banks**, leave the starting condition at **Nominal** and click **Start new run**. One motor turns eight cams. Each cam drives 12 passive spring-loaded followers through contact. Drag to orbit or select **Top** to look down the shaft. **Export STEP** saves 305 solids in their home positions.

## Find the first bad millisecond

1. Set **Run mode** to **Single cycle**.
2. Select **8** banks and **60** RPM.
3. Select **Weak spring** under **Start condition** and click **Start new run**.

Watch the largest gap. At **tick 363**, the first follower separates from its cam by **0.1041 mm**. The limit for this simulation is 0.10 mm. The viewer shows the rejected sample. Tick 362 was the last accepted step. Use **Results JSON** to inspect the unrounded measurement.

The weak spring is present at the start of this test. Injecting a fault partway through a continuous run changes the timing.

## Pause and resume the drive

Start a **Continuous** run with **Nominal** selected. Use **Pause & save**. Open the same HTML again, choose **Open checkpoint**, select the saved JSON and resume.

## How the preview was made

The profile animation shows a nominal single cycle at 60 RPM. A separate renderer uses the 305 mesh instances and recorded body poses from FormaRust’s browser runtime. Each frame shows the measured shaft angle and the number of followers carrying at least 0.1 N. Playback is slowed for readability. The downloaded lab runs the model live using the Studio viewer.

## Source and packaging

[FormaRust Studio at 81b9eb1](https://github.com/Mapped-Assembly/FormaRust/tree/81b9eb19ac4df438eaa4a9f2f12ea5e466c2e05d/bindings/studio/radial) · [Upstream build and experiment notes](https://github.com/Mapped-Assembly/FormaRust/blob/81b9eb19ac4df438eaa4a9f2f12ea5e466c2e05d/docs/studio.md#radial-cam-stress-test)

The Studio radial builder combines the upstream viewer and worker with the FormaRust browser modules and MuJoCo 4.1.0 distributed in the MA-08 flight lab. This edition compresses the three inline assets with gzip and uses the browser’s DecompressionStream loader to restore their bytes before starting the app. The HTML contains the MuJoCo license and third-party notices. The model uses rigid bodies, ideal guides and frictionless contact.
