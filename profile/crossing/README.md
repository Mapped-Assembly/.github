# MA–09 · Port Crossing

Can a drawbridge look closed and still stop a rescue truck? Lower both halves, engage the supports and drive across. Then change one thing.

[Download the lab and source](./MA-09-Crossing.zip), unzip it and open **MA-09-Crossing.html** in a modern browser. It runs offline. Drag to orbit, scroll to zoom or choose the **Supports** camera to look under the deck. Pause and use **+50 ms** to inspect a contact.

## Try the crossing

1. Run **6 t** with **All four**. Watch the tires roll across the two yellow stripes.
2. Keep **6 t** and select **Far side only**. The bridge still closes. Once the truck rolls on, the entry leaf rotates down under the load. The front wheels meet a step.
3. Keep the same supports and select **2 t**. Can the lighter truck climb over the joint?

### Nine simulated runs

Each cell gives the result and the largest sampled height difference at the center joint during the drive, rounded to the nearest millimetre. The display shows the current value. The test samples below are 50 ms apart, with a final sample when the run ends.

| Truck | All four | Far side only | None |
| --- | --- | --- | --- |
| 2 t | Across · 29 mm | Across · 570 mm | Across · 562 mm |
| 4 t | Across · 30 mm | Blocked · 980 mm | Blocked · 889 mm |
| 6 t | Across · 30 mm | Blocked · 1,585 mm | Blocked · 1,340 mm |

A crossing counts when the truck center is at least 12 m past the joint and every tire carries at least 20 N for 120 ms. The drive has a 14-second limit. In the four blocked runs, the truck stopped short of the joint and the task timed out. Total time includes lowering the leaves and setting the supports. The six-tonne truck crossed in 11.43 simulated seconds with all four supports engaged.

## How it works

[FormaRust](https://github.com/Mapped-Assembly/FormaRust/tree/81b9eb19ac4df438eaa4a9f2f12ea5e466c2e05d/bindings/browser) generates the leaf geometry from nine extrusions, commands the joints and checks the measured crossing conditions. Each 8.96 m leaf uses a copy of that CAD assembly. **Save leaf STEP** exports one leaf. **Save run data** exports the current state, observations and action receipts.

MuJoCo 4.1.0 integrates the two balanced rigid leaves, four sliding supports, a free truck chassis and four driven wheels at 240 Hz. The drives have finite torque. The wheel contacts use spherical shapes and the deck, girders, shoes and truck body use boxes. The motor targets follow the same sequence for every truck mass. The engine determines how far the truck travels.

The browser draws the current poses using Three.js with WebGL 2 or a software renderer. The truck skin, lights, guardrails, water and harbor are visual detail. The profile animation uses selected frames of two recorded runs, with time compressed and a pause at each outcome. Opening the HTML starts a fresh simulation.

This is a fictional mechanism with idealized pivots and rigid contacts. It omits structural flex, material failure, vehicle suspension and real bridge interlocks. These outcomes establish no real bridge load rating or safety margin.

## Reproduce the test

Use Python 3.11+ and Node.js 22+ in the extracted folder. Keep the supplied HTML in place for the first build. It contains the compressed vendor modules and both WebAssembly binaries. The builder restores missing dependencies from it locally, generates all nine task packages and rebuilds the HTML.

```sh
python3 build.py
node verify.mjs
```

The verifier writes **results.json**. The keys `closed`, `half` and `open` map to **All four**, **Far side only** and **None**. The field `maxStepM` is the peak sampled tip offset in metres. A `faulted` entry for these blocked configurations is a timeout on the crossing action.

To regenerate the CAD, run the following from the extracted folder. The last check uses the optional Python package `cadquery-ocp` and verifies each exported solid, its volume and the envelope.

```sh
(cd cad && node leaf.mjs ../fr/forma.mjs ../fr/forma.wasm)
python3 cad/verify_step.py
```

To exercise the offline controls or re-record the README footage, install Python Playwright with Chromium and Pillow. You can set the environment variable `CHROMIUM` to a local Chromium executable.

```sh
python3 smoke.py
FRAMES=1 node verify.mjs
python3 movie.py
```

The bundled runtime uses the pinned FormaRust browser bindings with local import paths. The rendering libraries use Three.js r180. See **licenses.txt** for bundled notices.
