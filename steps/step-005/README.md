# Step 005 — Apply materials, light, and render

## Goal

Assign ten shared flat materials, lock the orthographic composition, create the warm morning light setup, save the guided project, and render a 3840×2160 PNG.

## Before you start

- Complete [step 004](../step-004/README.md).
- Confirm `Camera_Orthographic` is active.
- Save before replacing the clay preview.
- Save a new learner checkpoint before changing materials or lighting.

## What you will do

The final palette uses simple Principled BSDF materials rather than downloaded textures. Three broad lights separate the warm key, cool fill, and soft rim so the low-poly shapes remain readable.

## Instructions

1. Create ten shared materials named `MAT_Ground_Sand`, `MAT_Cart_Sage`, `MAT_Wood_Walnut`, `MAT_Canopy_Cream`, `MAT_Terracotta`, `MAT_Charcoal`, `MAT_Metal_Soft`, `MAT_Ceramic_Blue`, `MAT_Leaf_Green`, and `MAT_Pastry_Gold`. Keep Roughness mostly between `0.45` and `0.78`.
2. Assign sage to the cart, walnut to counter/handle/shelf, cream and terracotta to the canopy, charcoal and soft metal to the machine and tires, blue to mugs, green to leaves, and gold to pastries.
3. Set `Camera_Orthographic` to Orthographic Scale `10.0 m`. Position it front-left and above, looking at `Focus_Cart` near the center of the body.
4. Keep the full `Ground_Slab`, handle, canopy, wheels, side shelf, and menu board inside the 16:9 frame with clean margins.
5. Lock all camera Location and Rotation channels.
6. Add an Area light named `Key_Morning_Warm`, Energy `1050 W`, from the front-left and above.
7. Add an Area light named `Fill_Sky_Cool`, Energy `480 W`, from the camera-right side.
8. Add an Area light named `Rim_Cart_Soft`, Energy `650 W`, behind and above the canopy.
9. Save the guided file as `output/low-poly-coffee-cart-guided.blend`, render with `F12`, and save the PNG as `output/low-poly-coffee-cart-guided.png`.
10. Reopen the PNG and confirm it is exactly 3840×2160.

## Checkpoint

- [ ] Ten final shared materials plus `MAT_Clay_Preview` exist.
- [ ] The complete cart and slab fit inside the locked orthographic frame.
- [ ] The three named lights use energies `1050`, `480`, and `650 W`.
- [ ] `output/low-poly-coffee-cart-guided.png` is exactly 3840×2160.
- [ ] The cart remains legible at thumbnail size and 100% zoom.

## If something goes wrong

If the render is too orange, reduce only `Key_Morning_Warm` before changing exposure. If the cart is clipped, restore Camera Scale `10.0 m` and its documented transform rather than moving individual objects.

## Next step

Continue to [step 006](../step-006/README.md) to create a safe palette variation and preserve the presentation files.
