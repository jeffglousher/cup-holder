# Cup Holder

A two-piece PETG holder for a 71 mm kids’ Hydro Flask and a 26.5 mm wooden bed rail. A covered dovetail joins the open-sided cradle to the clip. The bottle sits in a sloped drain pan, and the scalloped rim leaves room to grip it. **v1.0.0 is the first complete test version.** The rail fit and covered dovetail were checked with a printed coupon. Full-assembly fit and load testing are pending.

## Choose a finish

Both finishes use the same 74 mm bottle opening, 27.3 mm rail jaw and covered dovetail. Choose a finish to get its native CAD, STEP geometry, assembled view and Bambu Studio plate.

- [Service Markings](level-rim/service-markings/README.md) has a dark green shell, black foot, brown stripes and small yellow markings. The Studio plate carries the surface colors.
- [Sunflower](level-rim/sunflower/garland/matched-clip/README.md) wraps yellow petals and brown flower centers around the green shell. The clip picks up the black and yellow on layers where the housing already uses them.

![Front and rear of the assembled dark-green and black cradle with small brown and yellow service marks](assembly.png)

The [structural print candidate](structural-test/README.md) revises the open shell and the dovetail bearing. It includes one-color PETG and PLA plates and a compact attachment coupon.

The [pointed window variant](pointed-pattern/README.md) uses the same mount with a staggered pattern cut through the cup walls.

The [armored shell](armored-shell/README.md) adds a visor brow, forked side ribs and a split ridge that aligns across the mounted joint.

The [open-front bottle cradle](bottle-cradle/README.md) lowers the hand opening and uses two deep side cheeks to hold the bottle. It includes measured grip and retention sections and the single-filament PETG and PLA plates.

The [higher-front cradle](retained-cradle/README.md) wraps farther around the bottle. Its front wall is 45.5 mm high, with a 42.9 mm opening measured 60 mm above the pan.

The [level-rim cradle](level-rim/README.md) keeps that front opening and provides one horizontal top face around three quarters of the bottle. Its X2D plate uses the Standard process with 15% gyroid.

## First test version (v1.0.0)

- **Print or adjust the colors.** Open [the editable Bambu Studio plate](cup-holder.3mf). Both parts fit on one plate, cup upright and clip crown-down. The project uses a 0.4 mm main nozzle, 0.20 mm layers, three walls, 15% gyroid, and supports off.
- **Reproduce the first test job.** The [X2D machine-specific sliced plate](cup-holder-x2d-test.gcode.3mf) contains the toolpaths sent to the printer. The desktop re-slice used 15% grid and estimated 6 h 56 min and 85.70 g. Choose the editable project to slice for a different machine or to use gyroid.
- **Edit the geometry.** Open [the native assembly](cup-holder.limo) in Limo CAD. The four-color surface markings live in the Bambu Studio project.

The filament order is black, dark brown, yellow and dark green PETG. Black forms the frame and clip, green the collar, and the two accent colors pick out service marks. Color bleed is intentional. All 241 in-print changes in the first test job request zero color flush. Startup priming and normal wiping still run.

## Fit and assembly

The cup opening is 74 mm. The jaw opening is 27.3 mm. The floor slopes toward a 6.5 mm drain. The slide has 0.12 mm nominal flank clearance.

1. Fit two M3 × 5 mm heat-set inserts with 4.2 mm knurled outside diameter into the cup’s round 3.9 mm through-bore, one from each side. The bore is straight through. Set insertion depth during assembly. The nominal target for the outer end of each insert is 2.4 mm below the angled flank, measured along the bore centerline. Verify the depth and screw engagement with your hardware on a coupon.
2. Slide the dovetail together until the cover lip sits flush. From each outside face of the clip, fit an M3 × 16 mm socket-head screw through the head recess and shank clearance into the corresponding insert.
3. Seat the clip over the rail. Check the seating, bottle removal and drainage before leaving a filled bottle in place.

The native assemblies are editable in [Limo CAD](https://github.com/limo-cad/Limo-CAD). The project was developed with AI assistance in T3 Code.

Contributors can use the [design publishing template](DESIGN-PUBLISHING.md) and the [agent guide](AGENTS.md).
