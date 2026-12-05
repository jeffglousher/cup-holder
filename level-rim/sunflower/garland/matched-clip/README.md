# Sunflower bed-rail cupholder

![Assembled dark green cupholder with sunflower petals beside the front arch, brown flower centers, and yellow trim on the rail clip](assembly.png)

This finish fits the same 71 mm bottle and 26.5 mm wooden bed rail as Service Markings. The yellow flowers continue around the cradle. The separate clip prints crown-down beside the upright cup, sharing dark and yellow layers with the housing.

- **Edit the design.** The [native Limo CAD assembly](Sunflower-Matched-Clip.limo) includes the flower geometry and clip trim.
- **Remix in another CAD tool.** The [STEP assembly](Sunflower-Matched-Clip.step) contains the solids in their assembled positions, in millimeters.
- **Print the pair.** Open the [Bambu Studio project](Sunflower-Matched-Clip.3mf), check the four filament assignments and slice for your printer. The saved X2D setup uses black, brown, yellow and dark green PETG, a 0.4 mm nozzle, 0.20 mm layers and 15% gyroid. The clip has a local solid-infill range from 6.20 to 7.00 mm.

The matched-clip slice estimates **20 h 17 min, 376 g total and 535 filament changes**. A printed section of the flower and arch was used to assess the colors. Full-assembly fit and load testing are pending.

## Editing the fit or finish

The published geometry is for the dimensions above. In Limo CAD 0.3.0-rc.3, sketch 5 drives the bottle cavity and sketch 2 defines the outer shell independently. Increasing the cavity alone can cut through the side. After a resize, section the sidewall and the arch, then check that the inlays stay within the revised wall. The rail jaw is in sketch 11. Hold the mount-side face fixed when widening the jaw and check the dovetail, screw passages and cover at full insertion. Other bottle and rail sizes are unverified.

The STEP contains the cradle, clip and their inlay solids. Use the two-object Studio project as the reference for print grouping, filament assignments, crown-down clip orientation and the local infill band. Those settings need a fresh check after replacing either mesh.

For part identity, the native assembly groups bodies 1, 201, 202 and 203 under **Cup cradle**, and bodies 5, 301 and 302 under **Bed-rail clip**. The STEP uses generic product names and splits some inlays into disconnected solids. Group the flowers and foot with the cradle, and the crown, trim and hook tips with the clip. Include the tips when measuring the finished jaw. The native assembly stores the seated pose without a sliding-joint constraint.

The saved Studio project refers to an earlier `Sunflower-Garland.limo` for the cradle. The matched-clip native file linked above contains the cradle and clip together. Use its geometry when preparing replacement meshes. The two-wall print setup and filament assignments come from the Studio project.

The clip infill band was checked against a second slice with the height range removed. At print Z = 6.60 mm the clip used 29.06 mm of filament in paths labeled sparse infill, up from 5.34 mm, with aligned passes across the band. This verifies a toolpath change. Its effect on printed strength has not been measured.

See the [mounting dimensions, insert and screw sizes, and assembly instructions](../../../../README.md#fit-and-assembly) or open the [Service Markings finish](../../../service-markings/README.md).
