# Step 003 — Build the wheels and striped canopy

## Goal

Create two readable eight-spoke wheels, four canopy posts, a pitched cream roof, terracotta stripe bands, and an alternating front valance.

## Before you start

- Complete [step 002](../step-002/README.md).
- Make `WHEELS` active for wheel parts and `CANOPY` active for roof parts.
- Save before duplicating repeated objects.
- Save a new learner checkpoint before continuing to the next lesson.

## What you will do

Repeated parts introduce precision without complex modeling. One correctly oriented wheel and one correctly placed stripe become controlled duplicates.

## Instructions

1. Add a 32-sided cylinder named `Wheel_L_Tire` at approximately `-1.18, -0.94, 0.78 m`, Radius `0.78 m`, Depth `0.20 m`, and Rotation X `90°`.
2. Add concentric cylinders named `Wheel_L_Rim` and `Wheel_L_Hub` with radii `0.60 m` and `0.14 m`.
3. Add a narrow cube named `Wheel_L_Spoke_01`, center it on the hub, and set its long dimension to approximately `1.12 m`.
4. Duplicate the spoke seven times. Name the copies through `Wheel_L_Spoke_08` and rotate each around Y in exact `45°` increments.
5. Duplicate the full wheel to X `1.18 m`; rename every part with the `Wheel_R_` prefix.
6. Add `Canopy_Post_01` through `Canopy_Post_04` at the four counter corners. Use Dimensions `0.10, 0.10, 2.0 m` and center them near Z `2.80 m`.
7. Add two cream roof panels named `Canopy_Roof_Cream_L` and `Canopy_Roof_Cream_R`. Each spans the cart length and slopes about `14°` toward the front or back from a ridge near Z `4.02 m`.
8. Create four terracotta bands across X. Split each band at the ridge so the eight sloped halves are named `Canopy_Stripe_01` through `Canopy_Stripe_08`.
9. Along the front roof edge, create ten short cubes named `Canopy_Valance_01` through `Canopy_Valance_10`. Alternate cream and terracotta roles.
10. Apply Scale, use small two-segment bevels, inspect the complete silhouette, and save.

## Checkpoint

- [ ] Both wheels contain tire, rim, hub, and eight evenly spaced spokes.
- [ ] Wheel axles point along Y and both tires touch the ground visually.
- [ ] Four posts support the pitched roof without leaning.
- [ ] Eight roof stripe halves meet at the ridge.
- [ ] Ten valance blocks alternate cleanly across the front edge.

## If something goes wrong

If a wheel lies flat, set Rotation X to `90°`. If spokes rotate around the wrong point, move the spoke origin to the wheel center before duplicating. If a stripe flickers, lift it a few millimeters above the cream roof panel.

## Next step

Continue to [step 004](../step-004/README.md) to add the service props and blank menu board.
