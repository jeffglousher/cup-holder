# Publishing a CAD design

Keep one GitHub project for a design family. Give finishes that share a fit and mounting interface their own pages and downloads. Put the common dimensions, hardware and assembly instructions in the project README. Give a variant its own fit notes whenever those dimensions change.

## Copy this for a variant page

```markdown
# [Design name] — [finish or revision]

[What it holds or does, what it fits, and why someone would choose this variant.]
![Assembled design showing the mount and the distinguishing feature](assembly.png)

- Edit the [native Limo CAD model](design.limo).
- Remix the [STEP assembly in millimeters](design.step).
- Print from the [editable slicer project](design.3mf).

**Fit and assembly.** [Mating dimensions, clearance, required hardware and assembly order, or a link to shared instructions.]
**Joint reference.** [Identify the stationary part, insertion direction and seating stop. Give a reproducible measurement location and direction for the clearance. Distinguish a modeled stop from a depth the builder sets during installation.]
**Changing the model.** [Name the native CAD version, controlling sketch or parameter, measured input, intended clearance, fixed datum and dependent features. Give one worked edit with the dimension to measure afterward. List verified sizes or label the design fixed-size.]
**Where the finish lives.** [Identify which features are modeled solids, painted faces, material assignments or slicer-only modifiers. Explain how to recover them when replacing an edited part.]
**Print setup.** [Part orientations, material, nozzle, layer height, supports, and color assignments. Identify any slicer-only paint or modifiers.]
**Verification.** [What was sliced, coupon-tested and printed at full size. Give estimates with the printer and profile used.]
**Revision and reuse.** [Release tag, changes since the previous version, chosen license, and any third-party credits.]
```

## Prepare one revision for download

1. Save the native model, neutral STEP export, editable print project and a clear assembled view together, or link the shared native file if two finishes use identical geometry. Include a per-part STL or 3MF when people need to print individual parts without the original slicer.
2. Reopen the STEP in a fresh document. Check units, overall dimensions, the part positions and a critical mating feature. Reopen the print project and check orientation, color assignments and any local overrides. Keep the native model as the editable source.
3. Select the reuse license and clear any third-party artwork before distribution. Inspect the files for local paths, device identifiers and camera images. Record which results came from the slicer and which came from a physical print.
4. Tag the reviewed GitHub commit. Link the variant page and its files at that tag from the release notes. Use the same revision, names and license wherever the files are distributed. Record each live listing URL on the variant page so fixes and fit reports can travel both ways.

## Challenge the model before promising a remix

Choose the checks that exercise the advertised use. Record the source revision, edit, expected measurement and observed result. A fixed-size release can state its measured fit and leave other sizes unverified.

- **Change a driving dimension.** In a disposable copy, edit a supported input at its claimed limit and regenerate. Section the thinnest remaining wall. For a rail-width change, identify the fixed side of the jaw, measure the new gap, and follow the dovetail through insertion to the stop. Check cover seating, insert and screw alignment at the seated position. In a design with copied feature histories, specify which variants need the same edit and compare the mating sections across them.
- **Measure something a successful rebuild can miss.** In the Sunflower model, changing the cavity radius in sketch 5 from 37 to 40.5 mm produced seven bodies and zero reported errors. At model X = −4.18 mm and Z = 49.01 mm, a ray toward +Y crossed the original wall at Y ≈ 36.97 and 40.41 mm. It crossed no wall after the edit. The 81 mm opening is a failed trial. Use the original 74 mm opening for the published design.
- **Recover the intended parts from STEP.** In a fresh document, identify each physical part and any separate inlay solids. Check a section through the joint, the assembly pose and one finish-specific feature against the native source. Several solids may belong to one printed part. If material mapping or assembly grouping must be reconstructed, tell the recipient how to do it.
- **Check shared fit across finishes.** If a finish splits a mating face across several bodies, include them all when measuring the finished part. Identify the fixed and sliding faces, measure flank clearance perpendicular to the flank, and verify the seating stop in section. A positioned assembly shows the seated pose. A claim about free travel also needs an insertion-path check. If STEP export drops part names, give an identification view, a body map or named per-part downloads.
- **Replace one part on the build plate.** Starting with the released editable project, replace the part with the edited geometry. Check which face touches the bed, the material assignment on a distinguishing feature, and the start and end layers of any local override. For Service Markings, inspect the painted side stripes after replacement. For Sunflower, inspect the flower centers, petals and clip trim in filament preview and check the clip's solid-infill band. Record any manual repaint or reassignment.
- **Scope physical evidence to the change.** Identify the revision, material, orientation, layer settings, tested region and observation. A flower-and-arch coupon answers a color question. A joint coupon can support a clearance claim if it reproduces the mating geometry and print orientation. A full holder with the intended bottle on the measured rail is the relevant specimen for a load claim.

When a plate relies on an override, compare two slices that differ only by that setting. Inspect extrusion on the intended object at the affected heights. A slicer can still label a 100% density path “Sparse infill.” For mesh replacement, check every embedded source filename against the released files and document the current source for each part if an older name is retained.

## Copy this for a print-site listing

Use a title someone would search for, such as **Sunflower bed-rail cupholder for a 71 mm bottle**. Lead with the assembled photo, fit and print orientation. Adapt the following to the listing.

> [Design] fits [measured item and mount]. Print [parts and orientation] in [material]. Assembly takes [hardware]. [One observation from a real print, or a clear note about what is still untested.]
>
> Files for revision [tag] include [editable print project], [STEP assembly] and [optional per-part downloads]. The native design and assembly notes are on [GitHub variant page at tag].

For a MakerWorld, Printables or other printing-site release, upload the print-ready files and attach the STEP wherever that site accepts CAD downloads. If a format is unavailable there, link directly to the same tagged GitHub asset. Keep the fit, hardware and print instructions readable on the listing itself.

## Link from the CAD project

Use one entry per design family in the CAD repository’s examples or reference-design index. Link to the design README, where readers can choose the finish. Include the modeling technique that makes the example worth opening. A ready-to-use entry for this family follows.

> [Bed-rail cupholder](https://github.com/jeffglousher/cup-holder) — a two-piece mount with a covered dovetail. The Service Markings and Sunflower finishes illustrate slicer-painted surfaces and modeled multicolor inlays on the same mechanical interface.

On the design side, a single source note gives readers the tool they need: “Open the native assembly in [Limo CAD](https://github.com/limo-cad/Limo-CAD).” The print listing can send readers directly to the design source.
