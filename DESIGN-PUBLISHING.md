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
**Print setup.** [Part orientations, material, nozzle, layer height, supports, and color assignments. Identify any slicer-only paint or modifiers.]
**Verification.** [What was sliced, coupon-tested and printed at full size. Give estimates with the printer and profile used.]
**Revision and reuse.** [Release tag, changes since the previous version, chosen license, and any third-party credits.]
```

## Prepare one revision for download

1. Save the native model, neutral STEP export, editable print project and a clear assembled view together, or link the shared native file if two finishes use identical geometry. Include a per-part STL or 3MF when people need to print individual parts without the original slicer.
2. Reopen the STEP in a fresh document. Check units, overall dimensions, the part positions and a critical mating feature. Reopen the print project and check orientation, color assignments and any local overrides. Keep the native model as the editable source.
3. Select the reuse license and clear any third-party artwork before distribution. Inspect the files for local paths, device identifiers and camera images. Record which results came from the slicer and which came from a physical print.
4. Tag the reviewed GitHub commit. Link the variant page and its files at that tag from the release notes. Use the same revision, names and license wherever the files are distributed. Record each live listing URL on the variant page so fixes and fit reports can travel both ways.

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
