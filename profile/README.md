# Mapped Assembly

We build open-source tools for turning engineering drawings into 3D models and running physics simulations in a browser.

## Can a replacement pump close the clamp in five seconds?

[![Exploded view of the PR4 radial piston pump with the three piston assemblies around the orange eccentric, the mounting flange and the keyed shaft](https://raw.githubusercontent.com/Mapped-Assembly/.github/main/profile/pr4-exploded.webp)](https://github.com/Mapped-Assembly/.github/blob/main/profile/case-studies.md)

Two Bosch Rexroth PR4 pumps share a [mounting drawing](https://www.pressoil.it/share/download/050054400-1548673128bosch-rexroth-pr4-1-pump-pompa-ra11260.pdf#page=6). The smaller one displaces **37% less oil per turn**. At 1,450 rpm, the same 100 cm³ clamp stroke takes **6.57 seconds instead of 4.14**, even with zero losses.

[![Ideal clamp motion over five seconds. The 1.00 cm³ pump closes the clamp in 4.14 seconds. The 0.63 cm³ pump needs 6.57 seconds and stops short.](https://raw.githubusercontent.com/Mapped-Assembly/.github/main/profile/clamp.svg)](https://github.com/Mapped-Assembly/.github/blob/main/profile/case-studies.md)

**[Download the interactive comparison](https://github.com/Mapped-Assembly/.github/raw/refs/heads/main/profile/compare.html)** · [See the calculations](https://github.com/Mapped-Assembly/.github/blob/main/profile/case-studies.md) · [Build the pump in Forma Studio](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/docs/pr4.md#reproduce)

Open the downloaded HTML offline and change the stroke volume from 100 to 75 cm³. Watch the smaller pump just make the deadline under ideal conditions.

### How we tested it

We rebuilt the 0.63 cm³ pump from the catalog drawing in [FormaRust](https://github.com/Mapped-Assembly/FormaRust). The shaft drives an off-center ring that pushes three pistons in turn. [The recorded run](https://github.com/Mapped-Assembly/FormaRust/blob/ae36bb7121b896c8619bb5bb7685e7aa9f1c5679/evidence/studio/pr4.json) tracks their motion over 1,447 full revolutions. The browser and native builds exported identical STEP files.

The clamp is an example calculation using catalog displacement. Actual closing time depends on pressure, leakage, and valve behavior.

[OpenForma](https://github.com/Mapped-Assembly/OpenForma) &nbsp; / &nbsp; [OpenCAD](https://github.com/Mapped-Assembly/OpenCAD) &nbsp; / &nbsp; [FormaRust](https://github.com/Mapped-Assembly/FormaRust) &nbsp; / &nbsp; [OpenIndustries](https://github.com/Mapped-Assembly/OpenIndustries)
