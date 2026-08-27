# Step 002 — Block out the cart with precise transforms

## Goal

Build the ground slab, cart body, front trim, countertop, push handle, side shelf, and shelf bracket from measured beveled cubes.

## Before you start

- Complete [step 001](../step-001/README.md).
- Keep `output/coffee-cart-working.blend` open.
- Make `GROUND` or `CART` active before adding each group.
- Save a new learner checkpoint before continuing to the next lesson.

## What you will do

This blockout establishes scale and proportions before detail or color. You will type dimensions in the Item panel, apply Scale, and use one consistent bevel workflow.

## Instructions

1. In `GROUND`, add `Ground_Slab` at Location `0, 0, 0 m` with Dimensions `6.8, 4.6, 0.18 m`.
2. In `CART`, add `Cart_Body` at `0, 0, 0.95 m` with Dimensions `3.8, 1.65, 1.45 m`.
3. Add `Cart_Front_Trim` at `0, -0.86, 1.08 m` with Dimensions `3.92, 0.10, 1.08 m`.
4. Add `Countertop` at `0, 0, 1.78 m` with Dimensions `4.2, 1.95, 0.18 m`.
5. Add `Handle_Arm_L` and `Handle_Arm_R` extending from the cart's left side at Y `-0.58` and `0.58 m`. Give each Dimensions `1.35, 0.12, 0.12 m`.
6. Join their outer ends visually with `Handle_Grip`, a vertical crossbar in the cart's Y direction with Dimensions `0.12, 1.28, 0.12 m`.
7. Add `Side_Shelf` on the right at approximately `2.38, 0, 1.58 m` with Dimensions `1.05, 1.22, 0.12 m`.
8. Add one diagonal or vertical support cube named `Shelf_Bracket` beneath the shelf.
9. Select each new object, use `Ctrl+A → Scale`, then add a Bevel modifier named `Soft low-poly edges`, Width `0.04 m`, Segments `2`.
10. Inspect the orthographic camera view and save.

## Checkpoint

- [ ] `GROUND` contains `Ground_Slab` at `6.8 × 4.6 × 0.18 m`.
- [ ] `CART` contains all eight required blockout objects.
- [ ] The counter overhangs the body evenly.
- [ ] The handle and shelf extend from opposite ends without touching the ground.
- [ ] Bevel widths look consistent after Scale is applied.

## If something goes wrong

If a bevel looks different on one object, apply Scale again and re-enter Width `0.04 m`. If the handle seems crooked, correct its numeric Y location instead of dragging it in perspective view.

## Next step

Continue to [step 003](../step-003/README.md) to create the wheels and striped canopy.
