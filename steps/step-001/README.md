# Step 001 — Configure the project and reference

## Goal

Open Blender 5.2 LTS, verify the original reference, create the eight named collections, configure the orthographic 4K project, and save a safe working file.

## Before you start

- Install Blender 5.2 LTS from [blender.org](https://www.blender.org/download/).
- Allow about 2 GB of free disk space.
- Keep learner work inside this tutorial's ignored `output/` directory.
- Download or clone this public companion before opening Blender.

## What you will do

You will establish the exact units, collection names, camera type, render size, and save path before adding geometry. This makes every later transform easy to compare with your saved learner checkpoints.

## Instructions

1. Clone this public companion repository:

   ```bash
   git clone https://github.com/seolithcomgh/202608-blender-low-poly-coffee-cart-tutorial.git
   cd 202608-blender-low-poly-coffee-cart-tutorial
   ```

2. Open Blender, choose **General**, then confirm **Help → About Blender** begins with `5.2`.
3. Delete the default cube and light. Rename the default camera `Camera_Orthographic`.
4. Create collections named `GROUND`, `CART`, `WHEELS`, `CANOPY`, `PROPS`, `LIGHTS`, `CAMERA`, and `REFERENCE`.
5. Move the camera into `CAMERA`. Add an Empty named `Focus_Cart` there as well.
6. In **Scene Properties → Units**, choose **Metric** and **Meters**.
7. Set the camera to **Orthographic** with Scale `10.0 m`.
8. In **Output Properties**, set `3840 × 2160 px`, `100%`, and `24 fps`. Choose **EEVEE** in Render Properties.
9. Load [`docs/images/reference.png`](../../docs/images/reference.png) as a reference image, name it `Reference_Coffee_Cart`, move it to `REFERENCE`, and disable it for rendering.
10. Save the working file as `output/coffee-cart-working.blend`.

## Checkpoint

- [ ] Eight named collections appear in the Outliner.
- [ ] `Camera_Orthographic` uses Orthographic Scale `10.0 m`.
- [ ] Output is exactly 3840×2160 at 24 fps.
- [ ] The original reference is visible but disabled for rendering.
- [ ] `output/coffee-cart-working.blend` exists.

## If something goes wrong

If Git reports that the destination folder already exists, open that existing copy or choose a different parent folder. If the reference is missing, verify that you opened the repository copy under `docs/images/` rather than moving a separate desktop file.

## Next step

Continue to [step 002](../step-002/README.md) to block out the ground and cart with exact transforms.
