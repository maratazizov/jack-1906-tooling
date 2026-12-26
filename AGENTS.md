# JACK 1906 Tooling Kit

## Scope

Use SolidCraft 0.69.2 for the native JACK 1906 templates. All dimensions are in mm. The needle stays fixed in XY while the upper clamp and lower plate travel together. The table is the reference for the flat underside. Keep machine geometry unchanged. Work in a copy and preserve design history and projected references.

## Language entry points

- English: [`solidcraft/en/Tooling/Fixture Template.sc`](solidcraft/en/Tooling/Fixture%20Template.sc)
- Russian: [`solidcraft/ru/Оснастка/Шаблон оснастки.sc`](solidcraft/ru/Оснастка/Шаблон%20оснастки.sc)

## Safe contribution rules

- Keep the language folders self-contained: when starting a language, copy the entire folder, then make a new working copy of the fixture template inside that tooling folder.
- Select exactly one active variant for the current design. GP left/right variants are separate choices; do not silently combine them. Keep the middle/intermediate presser in the review even when it is not modeled.
- Check three separate limits — the sewing field (60 × 50 mm in this template), the actual clamp contact footprint and the available window. Check offsets against the real machine. Ask for the model suffix, material stack, stitch path, seam inset and intermediate presser envelope before proposing clearances.
- Use the existing plate component and sketch. Preserve the dovetail, keep the tool body during Join, and add an editable fillet across the upper inside step. See [the design sequence](docs/quick-start.md). Export only the new fixture when requested. Never include machine references in a manufacturing export.
- Report checks, assumptions, and unresolved geometry explicitly. Never present an interference or an unmodeled presser as validated.

## Validation minimum

Review sections through the middle and both edges; verify the plate underside is flat and has no projection below the table; compare interference before and after; check clearance, XY travel, and press-up/down travel; test parameter rebuild and configuration changes; save and reopen the working copy. The arch defect means some intersection pairs are not counted. The 1.47 mm³ plate/platform interference is a known caveat, not an automatic pass.
