# Cup Holder structural print test

This revision addresses loose extrusions observed on the first full PETG build. The cup prints upright and the clip prints on its crown. Print both pieces of this revision together. The cup and clip now share a longer sloping bearing at the bottom of the dovetail.

The cup has one continuous shell with wider uprights. Each of the two side-window profiles closes to a 0.6 mm crown. The projecting armor ledge is removed. The wood opening is 27.3 mm for a 26.5 mm rail. The bottle opening is 74 mm for a 71 mm bottle. The slide uses 0.12 mm nominal flank clearance. Both side screws have clearance through the clip and meet the round 3.9 mm insert bore in the cup.

![Assembly and side elevation](assembly.png)

![Native section through the revised bearing](bearing-section.png)

## Files and print setup

- [Native Cup Holder assembly](Cup%20Holder.limo) and [native attachment coupon](Attachment%20Coupon.limo).
- [PETG coupon plate](cup-holder-joint-coupon-petg.3mf) — 19.78 g and 1 h 05 min.
- [PETG full plate](cup-holder-petg.3mf) — 96.65 g and 4 h 30 min.
- [PLA full plate](cup-holder-pla.3mf) — 97.35 g and 4 h 22 min 30 s.

These are Bambu Studio 2.9.2.62 estimates for the X2D with a 0.4 mm main nozzle and textured PEI. Each project contains both the editable models and their sliced plate. For this structural trial the two parts use one filament in AMS Convenience Mode, three walls and 15% gyroid. First layer and bridge speed are 25 mm/s. Outer wall speed is 65 mm/s. The volumetric flow limit is 12 mm³/s. Select the material that matches the spool.

Keep the 0.24 mm first layer and 0.18 mm subsequent layers when reproducing this test. That combination changes where a layer crosses the roof of each horizontal bore. Against the preceding layer, the longest unsupported straight interval in a bridge at the cup's insert bore was about 1.6 mm and at the clip's screw holes about 1.5 mm. The coupon reproduces these layer elevations relative to the holes. Changing the heights, rotating the pieces or cutting them at a new elevation calls for a fresh toolpath check. The supplied slices use zero generated support and zero in-print filament changes. The toolpath checks have passed. The revised solids still need a physical print and a load check.

## Test the joint first

[Compare the original and revised toolpaths at the dovetail and insert bore.](toolpaths.png)

Print the attachment coupon in the material you intend to use. With the parts cool, inspect the two insert seats and screw passages for sagging strands. Dry-slide the parts together and check that the cover seats flush with light hand pressure. Fit two M3 × 5 mm inserts, 4.2 mm knurled OD, into the cup from opposite sides, and try both M3 × 16 mm socket screws. The shortened coupon tests the new bearing and the hardware. The original full jaw was tested separately on the wood.

## Check a complete print

Inspect the bases of the window edges and the closing layers at their tops. Look for loops, separated wall lines, or a curled edge in the nozzle path. Check that a little water drains and the bottle lifts out easily. For the first load check, mount the holder low over a protected surface and use the intended filled bottle. Inspect for cracks, sliding, or lasting deflection before using the holder on the bed.
