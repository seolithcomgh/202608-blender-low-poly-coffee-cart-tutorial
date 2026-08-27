# Troubleshooting — Tutorial 006

## The cart looks stretched or the bevel widths differ

Select the affected object, press `Ctrl+A`, and choose **Scale** before judging dimensions or bevel width. Enter the documented dimensions numerically in the Item panel instead of dragging by eye.

## A wheel lies flat on the ground

Blender cylinders begin with their axis on Z. Rotate the wheel `90°` on X so its axle points along Y, then apply Rotation before duplicating spokes.

## The spoke pattern is uneven

Place the spoke origin at the wheel center, duplicate it, and rotate each copy by exactly `45°` around Y. If the origin moved, return to your most recent saved learner checkpoint rather than compensating with random rotations.

## The canopy stripes float or disappear

Keep each stripe slightly above its cream roof panel and match the panel's rotation. A gap of a few millimeters prevents z-fighting without creating a visible floating layer.

## The final render is clipped

Confirm `Camera_Orthographic` uses Orthographic Scale `10.0 m`. If the complete slab does not fit, reset the documented camera transform before moving individual cart parts.

## A learner file is missing

This public companion is the complete written lesson. Keep learner files in `output/`, use only the repository's documented reference and instructions, and do not download unofficial project files.
