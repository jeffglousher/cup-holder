# Four-color PETG Cup Holder

The [Bambu Studio plate](cup-holder-four-color-petg.3mf) contains both painted parts and the X2D toolpaths. The cup prints upright and the clip prints crown-down. The [editable Limo CAD assembly](../Cup%20Holder.limo) defines the geometry. The color boundaries subdivide existing exterior faces.

![Assembled cup holder showing the black sole and clip crown, brown wear marks and yellow screw and cheek markings](assembled.png)

## Color placement

The filament order from the saved AMS setup is black, dark brown, yellow and dark green PETG. The dark green covers the shell and clip. The following heights are the nozzle Z values of the actual exterior perimeters, measured from the plate. Bambu Studio's **Filament** preview shows the assignments.

- **Black, 0.24–1.14 mm.** The cup sole and clip crown share six layers. They wind up at opposite ends of the mounted assembly.
- **Dark brown, 5.10–6.36 mm.** Short wear marks run along the cup shoe under the side windows and along the rail clip bridge. Both parts receive brown on the same eight layers.
- **Yellow, 12.30–13.20 mm.** The cup gets a pair of dashes near each front cheek. Small marks beside the clip screw pick out its access point. Both parts receive yellow on the same six layers.

![Cup upright and rail clip crown-down with their four colors assigned](plate-layout.png)

## Surface quality and tool changes

The project uses 0.24 mm on the first layer, then 0.18 mm, three walls and 15% gyroid sparse infill. Outer walls are set to 50 mm/s, top surfaces to 40 mm/s and bridges to 25 mm/s. Supports are off.

All four filaments use the main nozzle in Convenience Mode. The project restricts the printable extruder mask for each filament to 1. After re-slicing, check that the emitted filament map still reads `1,1,1,1`. Convenience Mode assigned two colors to the auxiliary nozzle in a trial without that restriction.

The color-flush matrix is zero. The stock load, wipe and startup sequences are retained. A short 18 mm prime tower prepares the nozzle after each change. Some color bleed is expected. The physical finish and loaded-bottle retention still need a print test.

Studio 2.9.2.62 estimates **4 h 56 min and 91.25 g** for this plate. The tower adds **1.90 g and 8 min 05 s** against a matched slice with the tower disabled. All 15 in-print changes finish by layer 73 and request zero chute flush. Each deposits at least 25 mm³ on the tower and 17 mm³ inside the clip before reaching a visible perimeter.

The clip has two local bands of solid fill at print Z 4.56–5.10 mm and 6.54–7.08 mm. Those six layers provide a foundation for a 39 mm internal line that crossed empty space in the first four-color slice. The cup retains 15% gyroid throughout its sparse regions. The corrected clip's longest wall run below the prior-layer overlap threshold is 1.76 mm at the screw bore. The remaining short unsupported runs at painted interfaces in the cup are internal and reached approximately 2.4 mm in the contact check.
