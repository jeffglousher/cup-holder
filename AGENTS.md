# Contributing to Cup Holder

## Start here

Read [the fit, hardware and print notes](README.md). Open the native Limo CAD assembly for mechanical work and the editable Bambu Studio plate for paint or slicing. The machine-specific test plate is the record of the first full print dispatch. Preserve that artifact when proposing a change.

## Make one change that can be reviewed

- **Geometry.** Edit named parts, sketches and features in Limo CAD. Keep the cup and clip separately printable. Preserve the coupon-tested jaw, dovetail flanks and flush cover lip unless the change explicitly targets fit. Check the round insert bore, both side-entry screw paths, bottle opening and drain in section. Record changed dimensions in millimeters.
- **Color.** Preserve the painted plate when editing geometry. Re-export changed bodies in matching coordinates and check the painted faces after replacement. Use the Filament color scheme in sliced Preview. Check both the cup and the clip against the four project filament assignments.
- **Print setup.** Slice both parts on one plate in their saved orientations and inspect the first layer, openings, drain and joint in Preview. Confirm three walls, 15% gyroid and supports off for the design profile. Check the emitted G-code configuration after a desktop re-slice, since Studio can substitute process defaults.
- **Structural test plates.** Use the material-specific setup in [the structural print notes](structural-test/README.md). Inspect the first perimeter over each window, the dovetail bearing and each round bore against the preceding layer in the emitted toolpaths. A long line along a narrow horizontal hole can start in air even when Studio issues no warning. Recheck after changing orientation, layer heights or support settings.
- **PETG transitions.** Map all four AMS slots to the main nozzle. For intentional bleed, set the used directed flush pairs to zero and disable the prime tower. Retain the stock load, unretract and wipe routines. In the v1 Studio version, verify the in-print `M620.10 A0` and `A1` commands request `L0`; check for tower extrusion and record the number of swaps. Use each slicer’s actual output for newer versions.

## Submit a contribution

Start a branch from main. In the pull request, describe what changed and why, include a section or assembled view for geometry changes, and report the slicer version, time, mass and filament changes for print changes. Distinguish sliced checks, coupon results and full-print observations. A fit change benefits from a small coupon before a full plate. Keep printer identifiers, credentials, local paths, camera images and proprietary job metadata out of public files.
