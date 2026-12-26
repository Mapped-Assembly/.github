# Mapped Assembly

**You can download a design. You can’t download the factory that made it.**

One discontinued part can stop a production line. A shop across town might be able to build a substitute. How do you find out before spending weeks on tooling and prototypes?

Mapped Assembly builds open-source engineering software to help people make and repair machines with the tools, materials, and skills available locally.

Our goal is to start with the job and work backward from the forces, motion, and precision it requires. Two shops with different equipment and budgets should be able to **pass the same performance test with different bills of materials.**

## From a single part to a full shift

[![Exploded view of the PR4 radial piston pump with the three piston assemblies around the orange eccentric, the mounting flange and the keyed shaft](https://raw.githubusercontent.com/Mapped-Assembly/.github/main/profile/pr4-exploded.webp)](https://github.com/Mapped-Assembly/.github/blob/main/profile/case-studies.md)

**Can a replacement pump keep up?** Two pumps share a mounting pattern. In our example, a [hydraulic clamp](https://github.com/Mapped-Assembly/.github/blob/main/profile/case-studies.md) has five seconds to close. At 1,450 rpm, one pump needs **4.14 seconds**. The smaller one needs **6.57 seconds** even with zero losses. We can rule it out before placing an order.

We rebuilt the smaller pump from the manufacturer’s drawing and [simulated all three pistons in FormaRust](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/docs/pr4.md#reproduce). The times come from catalog displacement and an assumed clamp stroke. [Download the comparison and change the stroke](https://github.com/Mapped-Assembly/.github/raw/refs/heads/main/profile/compare.html).

**Can an AI operator recover when a control changes?** In [nine runs across three simulated machines](https://github.com/Mapped-Assembly/FormaRust/tree/main/fixtures/e2e), we reassigned a control without warning before the third job. The agent finished **45 of 45 jobs** on those layouts. We verified all 248 commands by replaying them.

**What happens if the 11 a.m. delivery never arrives?** Our [OpenIndustries field lab simulation](https://github.com/Mapped-Assembly/.github/blob/main/profile/field-lab.md) finishes **12 of 24 jobs**. Extra kits and tips get it to 18, when water becomes the bottleneck. Add 2.5 liters to that stock and the lab finishes all 24.

## Why this work is open

If one shop discovers why a substitute fails, the next shop should be able to learn from it. Open models let a machinist challenge a tolerance, a researcher replace an assumption with a measurement, and a developer turn that finding into a repeatable test.

That knowledge can guide investment, too. If several shops can make a part but none can verify its tolerances, a shared inspection lab could let them fill orders they currently turn away.

## Work with us

- **Shops and labs** — [Propose a public test case](https://github.com/Mapped-Assembly/.github/issues/new?title=Manufacturing%20challenge%20%E2%80%94%20&body=Please%20share%20only%20information%20suitable%20for%20a%20public%20issue.%0A%0A**What%20does%20the%20machine%20need%20to%20do%3F**%0A%0A**What%20part%2C%20material%2C%20tool%2C%20or%20process%20is%20unavailable%3F**%0A%0A**What%20can%20you%20source%20or%20make%20locally%3F**%0A%0A**What%20result%20would%20count%20as%20success%3F**%0AInclude%20units%20and%20any%20measured%20baseline%2C%20if%20available.%0A). Tell us what’s unavailable, what you have on hand, and what a substitute must do.
- **Partners** — [Talk with Isayah](https://www.linkedin.com/in/isayahc/) about testing a prediction against real equipment. [Could a better bearing help a machine make its next batch of bearings more precisely?](https://github.com/Mapped-Assembly/FormaRust/issues/235)
- **Contributors** — [Document a recycling machine](https://github.com/Mapped-Assembly/FormaRust/issues/200) or [help design a robotic repair test](https://github.com/Mapped-Assembly/FormaRust/issues/247).

[OpenForma](https://github.com/Mapped-Assembly/OpenForma) · [OpenCAD](https://github.com/Mapped-Assembly/OpenCAD) · [FormaRust](https://github.com/Mapped-Assembly/FormaRust) · [OpenIndustries](https://github.com/Mapped-Assembly/OpenIndustries)
