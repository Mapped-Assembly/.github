# Mapped Assembly

**What would it take to make this here?**

We build open-source tools to design products, simulate production lines and test the agents that control machines. For this heated vest, we use **one stitch pattern** to predict power draw and plan how much thread to buy.

[![A thermal vest beside its fabric layers. A broken thread shuts off one chest heater.](https://raw.githubusercontent.com/Mapped-Assembly/.github/d4b4fe1278273103c1cc9b0e7f30f0fe652a0fb2/profile/media/thermal-vest.webp)](https://isayahc.github.io/projects/thermal-vest.html)

**[Cut a thread in the T–01 heated vest](https://isayahc.github.io/projects/thermal-vest.html).** One panel cools while the other two stay warm. Choose **Layers** and **Isolate heater** to find the break, or download the inserts as STEP files.

## Now make a hundred of them

[![The line cuts fabric, stitches a heating element and tests it. Panels back up when the tester stops.](https://raw.githubusercontent.com/Mapped-Assembly/.github/d4b4fe1278273103c1cc9b0e7f30f0fe652a0fb2/profile/media/heater-line.webp)](https://isayahc.github.io/#manufacturing)

**[Stop the electrical tester](https://isayahc.github.io/#manufacturing).** Two panels queue up. The sewing machine has nowhere to put the next one. Restart the tester and watch the line recover.

[FormaRust](https://github.com/Mapped-Assembly/FormaRust) measures the thread path in the [heater design](https://github.com/isayahc/isayahc.github.io/tree/master/textile/engine). The vest simulation uses that length to calculate resistance. The [production planner](https://github.com/isayahc/isayahc.github.io/blob/master/exhibits/factory/engine/build.rs) uses it to reserve yarn for each panel.

**Could your shop get the same heat from a locally available yarn?** Our goal is for shops with different equipment and suppliers to pass the same performance test. [Help us compare the simulation with a real sample](https://www.linkedin.com/in/isayahc/).

## Can 74 parameters land a rocket?

[![A gust knocks the MA–08 off course. The pilot steers back to the moving ship and settles on four feet. The gold outline misses the pad.](https://raw.githubusercontent.com/Mapped-Assembly/.github/6fb5a0f8f2baf5863fecc840c21dc06f0c22f63b/profile/media/ma08.webp)](https://github.com/Mapped-Assembly/.github/raw/6fb5a0f8f2baf5863fecc840c21dc06f0c22f63b/profile/ma08/MA-08.zip)

A gust pushes the MA–08 off course. The gold outline shows where it goes if it sticks to a calm flight’s commands. The neural pilot reads its sensors **20 times a second** and steers back toward the moving ship.

[**Download the 3D flight lab**](https://github.com/Mapped-Assembly/.github/raw/6fb5a0f8f2baf5863fecc840c21dc06f0c22f63b/profile/ma08/MA-08.zip), unzip it and open **MA-08-3D.html**. Drag to orbit. Switch to **Overhead** and try **Late gust** to see what happens when the pilot has less time to recover.

FormaRust runs the simulation with MuJoCo. A landing counts only if all four feet settle on deck. In [200 gust trials](https://github.com/Mapped-Assembly/.github/tree/3f49330a8ec4f285fb58757d067fd619dbe24c1e/profile/ma08#reproduce-the-test), the pilot landed **136 times**. The fixed plan missed all 200. In calm air the pilot landed 199 times.

## Fly the CAD model

[![The MA–07 mining drone flies between asteroids in Space Miner.](https://raw.githubusercontent.com/isayahc/isayahc.github.io/d388b9e4a41202c8671feec59d2cc9aa4e0f5116/lunar/landscape.webp)](https://isayahc.github.io/#lunar)

[Take the MA–07 apart](https://isayahc.github.io/#build), inspect a thruster, then [take over from autopilot](https://isayahc.github.io/#lunar). FormaRust generates the STEP parts and the shapes you see in flight from the same design.

[Compare AI players](https://isayahc.github.io/#agents) · [Test an AI machine operator](https://github.com/Mapped-Assembly/FormaRust/tree/main/fixtures/e2e) · [Plan for a missed lab delivery](https://github.com/Mapped-Assembly/.github/blob/main/profile/field-lab.md) · [Check a pump replacement](https://github.com/Mapped-Assembly/.github/blob/main/profile/case-studies.md)

## Bring a manufacturing problem

[Propose a public test case](https://github.com/Mapped-Assembly/.github/issues/new?title=Manufacturing%20challenge%20%E2%80%94%20&body=Please%20share%20only%20information%20suitable%20for%20a%20public%20issue.%0A%0A**What%20does%20the%20machine%20need%20to%20do%3F**%0A%0A**What%20part%2C%20material%2C%20tool%2C%20or%20process%20is%20unavailable%3F**%0A%0A**What%20can%20you%20source%20or%20make%20locally%3F**%0A%0A**What%20result%20would%20count%20as%20success%3F**%0AInclude%20units%20and%20any%20measured%20baseline%2C%20if%20available.%0A) with what you need to make, what you have on hand, and how you’ll know it works. To contribute, [change the heater pattern](https://github.com/isayahc/isayahc.github.io/blob/master/textile/engine/src/bin/pads.rs) and check how much thread the line requests.

[FormaRust](https://github.com/Mapped-Assembly/FormaRust) · [OpenForma](https://github.com/Mapped-Assembly/OpenForma) · [OpenCAD](https://github.com/Mapped-Assembly/OpenCAD) · [OpenIndustries](https://github.com/Mapped-Assembly/OpenIndustries) · [NanotechHarness](https://github.com/Mapped-Assembly/NanotechHarness) · [CleanRoomOS](https://github.com/Mapped-Assembly/CleanRoomOS)
