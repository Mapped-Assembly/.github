# Mapped Assembly

**[FormaRust](https://github.com/Mapped-Assembly/FormaRust) brings CAD, physics and embodied AI into one open-source engine.**

We fit a 22-part rocket, a moving ship, a neural pilot and the physics engine into **one 5.3 MB HTML file**. Open it offline and try to knock the rocket off course.

[![A gust knocks the MA–08 off course. The pilot steers back to the moving ship and settles on four feet. The gold outline misses the pad.](https://raw.githubusercontent.com/Mapped-Assembly/.github/6fb5a0f8f2baf5863fecc840c21dc06f0c22f63b/profile/media/ma08.webp)](https://github.com/Mapped-Assembly/.github/raw/6fb5a0f8f2baf5863fecc840c21dc06f0c22f63b/profile/ma08/MA-08.zip)

[**Download the flight lab**](https://github.com/Mapped-Assembly/.github/raw/6fb5a0f8f2baf5863fecc840c21dc06f0c22f63b/profile/ma08/MA-08.zip) · [See the 200 trials](https://github.com/Mapped-Assembly/.github/tree/3f49330a8ec4f285fb58757d067fd619dbe24c1e/profile/ma08#reproduce-the-test) · [Explore FormaRust](https://github.com/Mapped-Assembly/FormaRust/tree/dev)

The pilot has **74 learned parameters** and adjusts thrust and steering 20 times a second. The gold outline follows a fixed plan through the same gust.

A landing counts only when all four feet settle on deck. The pilot landed **136 times in 200 trials**. The fixed plan landed **zero**. Switch to **Late gust** to see the pilot fail the tilt check.

## The bridge looks level. Then six tonnes roll onto it.

[![With only the far side supported, a rescue truck gets stuck as the near half of a drawbridge tips down. With all four supports in place, the same truck drives across.](https://raw.githubusercontent.com/Mapped-Assembly/.github/d0b3d518e3aaa3e2ed8a121d94eb20b0cd1b8ee9/profile/media/crossing.webp)](https://github.com/Mapped-Assembly/.github/raw/d0b3d518e3aaa3e2ed8a121d94eb20b0cd1b8ee9/profile/crossing/MA-09-Crossing.zip)

Leave the entry supports retracted. **A two-tonne truck gets across. A six-tonne truck gets stuck.** Under the heavier truck, the near half of the bridge drops until the front wheels face a 1.5-metre step.

Engage all four supports and the same six-tonne truck crosses in **11.43 seconds**. FormaRust drives the wheels and checks that all four tires carry weight on the far road. MuJoCo computes the contacts at 240 Hz.

[**Download the crossing lab**](https://github.com/Mapped-Assembly/.github/raw/d0b3d518e3aaa3e2ed8a121d94eb20b0cd1b8ee9/profile/crossing/MA-09-Crossing.zip) · [See all nine test results](https://github.com/Mapped-Assembly/.github/tree/d0b3d518e3aaa3e2ed8a121d94eb20b0cd1b8ee9/profile/crossing#try-the-crossing)

_Both labs run offline. Unzip each download and open the HTML file._

## From one stitch pattern to 1,000 heaters

[![The line cuts fabric, stitches a heating element and tests it. Panels back up when the tester stops.](https://raw.githubusercontent.com/Mapped-Assembly/.github/d4b4fe1278273103c1cc9b0e7f30f0fe652a0fb2/profile/media/heater-line.webp)](https://isayahc.github.io/#manufacturing)

FormaRust measures **853.92 mm** of conductive yarn in [one heated vest insert](https://github.com/isayahc/isayahc.github.io/tree/5574b1ad35245f37922d6993127056e22262d090/textile/engine). The vest simulation uses that length to calculate resistance. The [production planner](https://github.com/isayahc/isayahc.github.io/blob/5574b1ad35245f37922d6993127056e22262d090/exhibits/factory/engine/build.rs) reserves yarn from the same measurement. For 1,000 heaters, that’s **853.92 metres** before waste.

[**Cut the thread**](https://isayahc.github.io/projects/thermal-vest.html) and one panel cools. [**Stop the tester**](https://isayahc.github.io/#manufacturing) and the line backs up.

## Build with FormaRust

In [Forma Studio](https://github.com/Mapped-Assembly/FormaRust/blob/dev/docs/studio.md#standalone-browser-edition), describe a machine to a local model, edit the CAD and run a MuJoCo simulation in your browser. [Change a dimension and rerun the test](https://github.com/Mapped-Assembly/FormaRust/blob/dev/docs/workbench.md#edit-a-generated-machine-and-rerun-it).

Our goal is for two shops with different tools and suppliers to build machines that pass the same performance test. **What would you build locally if you could test it first?**

[Bring us a real manufacturing problem](https://github.com/Mapped-Assembly/.github/issues/new?title=Manufacturing%20challenge%20%E2%80%94%20&body=Please%20share%20only%20information%20suitable%20for%20a%20public%20issue.%0A%0A**What%20does%20the%20machine%20need%20to%20do%3F**%0A%0A**What%20part%2C%20material%2C%20tool%2C%20or%20process%20is%20unavailable%3F**%0A%0A**What%20can%20you%20source%20or%20make%20locally%3F**%0A%0A**What%20result%20would%20count%20as%20success%3F**%0AInclude%20units%20and%20any%20measured%20baseline%2C%20if%20available.%0A) · [Contribute to FormaRust](https://github.com/Mapped-Assembly/FormaRust/issues) · [Browse all projects](https://github.com/orgs/Mapped-Assembly/repositories)
