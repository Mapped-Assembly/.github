# Mapped Assembly

**What would it take to make this here?**

We build open-source tools to design products, simulate production lines and test how robots respond when work gets interrupted. For this heated vest, we use **one stitch pattern** to predict power draw and plan how much thread to buy.

[![A thermal vest beside its fabric layers. A broken thread shuts off one chest heater.](https://raw.githubusercontent.com/Mapped-Assembly/.github/d4b4fe1278273103c1cc9b0e7f30f0fe652a0fb2/profile/media/thermal-vest.webp)](https://isayahc.github.io/projects/thermal-vest.html)

**[Cut a thread in the T–01 heated vest](https://isayahc.github.io/projects/thermal-vest.html).** One panel cools while the other two stay warm. Choose **Layers** and **Isolate heater** to find the break, or download the inserts as STEP files.

## Now make a hundred of them

[![The line cuts fabric, stitches a heating element and tests it. Panels back up when the tester stops.](https://raw.githubusercontent.com/Mapped-Assembly/.github/d4b4fe1278273103c1cc9b0e7f30f0fe652a0fb2/profile/media/heater-line.webp)](https://isayahc.github.io/#manufacturing)

**[Stop the electrical tester](https://isayahc.github.io/#manufacturing).** Two panels queue up. The sewing machine has nowhere to put the next one. Restart the tester and watch the line recover.

[FormaRust](https://github.com/Mapped-Assembly/FormaRust) measures the thread path in the [heater design](https://github.com/isayahc/isayahc.github.io/tree/master/textile/engine). The vest simulation uses that length to calculate resistance. The [production planner](https://github.com/isayahc/isayahc.github.io/blob/master/exhibits/factory/engine/build.rs) uses it to reserve yarn for each panel.

**Could your shop get the same heat from a locally available yarn?** Our goal is for shops with different equipment and suppliers to pass the same performance test. [Help us compare the simulation with a real sample](https://www.linkedin.com/in/isayahc/).

## Can the robots finish the shelter?

[![Red robots block a lane with two crates. At 300 mm Blue holds. At 395 mm Blue clears the way and three builders unfold and anchor a shelter.](https://raw.githubusercontent.com/Mapped-Assembly/.github/32914d9c116d6ea818e47023d44abde03616b9d8/profile/media/robot-teams.webp)](https://github.com/Mapped-Assembly/.github/blob/32914d9c116d6ea818e47023d44abde03616b9d8/profile/robot-teams.html)

Red pushes two crates into the gold builder’s path, about **360 mm** from Blue. With **300 mm** of sensor range, Blue misses both crates and the build stalls. At **395 mm**, Blue clears the lane. The builders unfold and anchor the shelter, then a jack tests the frame.

In this [FormaRust experiment with embodied agents](https://github.com/Mapped-Assembly/FormaRust/tree/f6f4a1a0580b0371466d05b6222d65c99eb4f354/fixtures/teams#private-team-decisions-p18), Red and Blue each control two robots using the same [decision rules](https://github.com/Mapped-Assembly/FormaRust/blob/f6f4a1a0580b0371466d05b6222d65c99eb4f354/scripts/team_policy.py). Only Blue’s sensor range changes between runs.

[**Get the interactive replay**](https://github.com/Mapped-Assembly/.github/blob/32914d9c116d6ea818e47023d44abde03616b9d8/profile/robot-teams.html) · Choose **Download raw file**, open the HTML and select **Return trip** to see why Blue switches from pushing both crates to moving one at a time.

## Fly the CAD model

[![The MA–07 mining drone flies between asteroids in Space Miner.](https://raw.githubusercontent.com/isayahc/isayahc.github.io/d388b9e4a41202c8671feec59d2cc9aa4e0f5116/lunar/landscape.webp)](https://isayahc.github.io/#lunar)

[Take the MA–07 apart](https://isayahc.github.io/#build), inspect a thruster, then [take over from autopilot](https://isayahc.github.io/#lunar). FormaRust generates the STEP parts and the shapes you see in flight from the same design.

[Compare AI players](https://isayahc.github.io/#agents) · [Test an AI machine operator](https://github.com/Mapped-Assembly/FormaRust/tree/main/fixtures/e2e) · [Plan for a missed lab delivery](https://github.com/Mapped-Assembly/.github/blob/main/profile/field-lab.md) · [Check a pump replacement](https://github.com/Mapped-Assembly/.github/blob/main/profile/case-studies.md)

## Bring a manufacturing problem

[Propose a public test case](https://github.com/Mapped-Assembly/.github/issues/new?title=Manufacturing%20challenge%20%E2%80%94%20&body=Please%20share%20only%20information%20suitable%20for%20a%20public%20issue.%0A%0A**What%20does%20the%20machine%20need%20to%20do%3F**%0A%0A**What%20part%2C%20material%2C%20tool%2C%20or%20process%20is%20unavailable%3F**%0A%0A**What%20can%20you%20source%20or%20make%20locally%3F**%0A%0A**What%20result%20would%20count%20as%20success%3F**%0AInclude%20units%20and%20any%20measured%20baseline%2C%20if%20available.%0A) with what you need to make, what you have on hand, and how you’ll know it works. To contribute, [change the heater pattern](https://github.com/isayahc/isayahc.github.io/blob/master/textile/engine/src/bin/pads.rs) and check how much thread the line requests.

[FormaRust](https://github.com/Mapped-Assembly/FormaRust) · [OpenForma](https://github.com/Mapped-Assembly/OpenForma) · [OpenCAD](https://github.com/Mapped-Assembly/OpenCAD) · [OpenIndustries](https://github.com/Mapped-Assembly/OpenIndustries) · [NanotechHarness](https://github.com/Mapped-Assembly/NanotechHarness) · [CleanRoomOS](https://github.com/Mapped-Assembly/CleanRoomOS)
