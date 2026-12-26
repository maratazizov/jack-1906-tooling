# JACK 1906 Tooling Kit · Quick start

[Русский](quick-start.ru.md) · [Home](../README.md)

Use SolidCraft 0.69.2. Start by saving a working copy and identifying the limits of your fixture.

## Start with the template

1. Copy the complete [`solidcraft/en`](../solidcraft/en) language folder into your working area. Keep its relative structure.
2. Inside the copied tooling folder, make a new working copy of [`Fixture Template.sc`](../solidcraft/en/Tooling/Fixture%20Template.sc); give the copy a task-specific name.
3. Identify one active variant for this design. Treat GP left and GP right as separate variants. Keep the middle/intermediate presser in the review, even if it is not modeled.

## Measure the right thing

- **Sewing field** limits machine travel. Check the dimensions and position of the 60 × 50 mm `Work area` sketch against your machine.
- **Contact footprint** shows where the sole bears on the material. Use the outer contour for a full cutout under the foot.
- **Window** limits access to the fabric inside the clamp. The GSK 20×5 sketch, for instance, has a 20 × 4.5 mm opening. Measure the actual window and allow for clearance before choosing a stitch path.

The `Foot profiles` component contains 13 sketches. GX and the 28 mm loop foot each have separate left and right profiles. Choose just one GP configuration.

## Manual workflow

1. In the copied template, use the existing `Replaceable plate`/`Сменная пластина` component and its `Plate body` sketch as the starting point. Create only geometry that is missing.
2. In the XY sketch, check the projected front edge and axes. Add a projection only when it is absent; close the contour, then make the plate body upward from the table plane.
3. Project the selected foot/presser working contour or window and make the opening as a cut, keeping the clearance decision explicit.
4. Choose the connector blank for the fit you need. Join it to the plate body and keep the tool body. The +0.1 and +0.2 variants provide different amounts of interference.
5. Add and retain an editable fillet on the full-width upper inside step edge where the plate meets the connector wall. Choose its radius from the height change, envelope, and free travel; a radius alone does not prove strength.
6. Rebuild and review every working configuration before saving. Save, close, and reopen the working copy.

## Checks and caveats

- Inspect sections in the middle and at both edges for a smooth tangent transition; verify the fillet’s continuity and measured volume.
- Verify a flat underside, no projection below the steel table, preserved interface geometry, clearance to the upper presser, and free XY and vertical travel.
- Compare interference before and after and reject newly introduced collisions. The author reports that the imported arch defect prevents 30 pairs from being checked. Review these areas separately.
- The `Replaceable plate` can overlap the base platform by 1.47 mm³ due to the tail root radius (0.8 mm) and platform tooth radius (0.7 mm). Treat this as a known interference requiring review, not as clearance.
- Check rebuild after changing controlled dimensions, then restore nominal values. A raised-position view alone does not confirm working travel.

## A safe starter AI prompt

> Read AGENTS.md and inspect my working copy in SolidCraft. I need to sew on a 40 × 20 mm hook-and-loop patch. Locate the sewing field and foot profiles. Suggest clamps and explain what limits the stitch path for each. Ask about the fabric, stack thickness, seam inset, machine and intermediate presser. Do not guess clearances. First give me a plan and a list of measurements I still need. Leave the files unchanged.
