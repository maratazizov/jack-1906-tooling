# JACK 1906 Tooling Kit

[Русская версия](README.ru.md) · [Quick start](docs/quick-start.md) · [Illustrated catalog](docs/catalog.md) · [Releases](https://github.com/maratazizov/jack-1906-tooling/releases)

Design a fixture for sewing labels, hook-and-loop patches or webbing on a JACK 1906. Start with a copy of the CAD template, choose a foot or clamp, then build your own lower plate around the existing dovetail.

| Software | Download | Contents |
| --- | --- | --- |
| For SolidCraft | [English](https://github.com/maratazizov/jack-1906-tooling/releases/latest/download/JACK-1906-SolidCraft-EN.zip) · [Русский](https://github.com/maratazizov/jack-1906-tooling/releases/latest/download/JACK-1906-SolidCraft-RU.zip) | Template, assembly, profiles, components and gauges |
| For Autodesk Fusion software | [English](https://github.com/maratazizov/jack-1906-tooling/releases/download/fusion-edu-v0.1.0/JACK-1906-F3D-Education-EN.zip) · [Русский](https://github.com/maratazizov/jack-1906-tooling/releases/download/fusion-edu-v0.1.0/JACK-1906-F3D-Education-RU.zip) | [F3D study kit](https://github.com/maratazizov/jack-1906-tooling/releases/tag/fusion-edu-v0.1.0) with a standalone assembly and 17 individual models |
| For other CAD software | [STEP in English](https://github.com/maratazizov/jack-1906-tooling/releases/latest/download/JACK-1906-STEP.zip) · [STEP in Russian](https://github.com/maratazizov/jack-1906-tooling/releases/latest/download/JACK-1906-STEP-RU.zip) | Reference geometry without feature history |

<img src="images/assembly-hero.png" alt="JACK 1906 clamp assembly with a GS frame above the blue quick-change base" width="720">

*GS clamp, arch and quick-change base. The custom plate you design will fit the front of the blue base.*

## Start a design in SolidCraft

1. Extract the entire archive. Keep the folders together so SolidCraft can resolve the linked parts.
2. Duplicate `Tooling/Fixture Template.sc` inside the same folder and open the copy in SolidCraft 0.69.2. For the Russian package use `Оснастка/Шаблон оснастки.sc`.
3. Show one configuration. Check the `Work area` sketch and choose a sketch under `Foot profiles`. Follow the [manual workflow or the starter AI prompt](docs/quick-start.md).

**Study assembly for Autodesk Fusion software.** Extract the ZIP and open `JACK-1906-Assembly-EN.f3d`. Start with the clamp selection exercise in `00-START.txt` or explore individual components in `Parts`. The assembly contains 36 solids and a 60 × 50 mm work-area sketch. The profile sketches and gauges are available in the SolidCraft kit.

The F3D models were created using the education offering and are shared free of charge to study fixture design. Follow the [applicable Autodesk terms](https://www.autodesk.com/company/terms-of-use/en/offering-types-and-benefits). Commercial use of these F3D files has not been confirmed.

## Inside the kit

| Part | What you can do with it |
| --- | --- |
| [Foot and clamp library](docs/catalog.md) | Compare seven foot configurations, GS and three GP options. Reuse an individual model or one of 13 profile sketches. |
| [Quick-change system](docs/catalog.md#quick-change) | Keep the base on the machine and design a replaceable plate for each operation. I developed this system and have used it in production for over two years. |
| [Calibration gauges](docs/catalog.md#calibration) | Compare the alignment of the upper clamp and lower plate across machines. The models are included for reference. A verified setup procedure is still pending. |

## Machine fit

The template uses the **60 × 50 mm** field and placement of the author's JACK 1906. The intermediate presser helps control material inside a large open clamp. Check its actual envelope and movement on your machine.

[JACK's model table](https://en.chinajack.com/profile/upload/2024/01/26/59a20b62f6ec31990622d4cf939f7f7c.pdf#page=2) lists 60 × 50 mm for JK-T1906GS/GP, 40 × 30 mm for JK-T1900GS/GSK and 40 × 35 mm for JK-T1900GN/GL. Field size alone cannot establish the offset, mounting geometry or available clearance. Adaptation to other JACK models, JUKI LK-1900 machines and derivatives requires measurements.

**Known limits.** Alternative components overlap by design. The arch is an imported solid with a known geometry warning. Some interference checks are incomplete. Review the [fit and clearance notes](docs/quick-start.md) before relying on a design. The files are reference geometry for tooling development and include no finished production fixture.

## Use and redistribution

You can sell the fixtures you design, keep your CAD private or share your designs on your own terms. See the [additional fixture permission](FIXTURE-PERMISSION.md). The design kit itself is distributed under [MIT + NO CLAUDE 1.0](LICENSE).

Independent project by [Marat Azizov](https://github.com/maratazizov). Machine names identify the reference equipment.

The author's permission covers only rights the author can grant and does not override third-party terms.

Autodesk and Autodesk Fusion are trademarks of the Autodesk group of companies. Marat Azizov is not affiliated with Autodesk.
