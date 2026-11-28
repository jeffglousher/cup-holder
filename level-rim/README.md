# Cup Holder with a level rim

The [native Limo CAD assembly](Cup%20Holder.limo) has a continuous horizontal top face around 270.7° of the 74 mm opening. The front access notch retains its 45.5 mm lip height and 42.9 mm opening at 60 mm above the pan. The upper face continues into the dovetail cover.

![Height profile of the previous scalloped rim and the revised level rim around the bottle](rim-height.png)

The [final layer toolpaths](top-paths.png) show the level rim at print Z 85.60 mm. Gold represents top-surface extrusion. Green represents perimeter and gap fill. These colors identify toolpath types.

## Print profile

The four-color plate uses Bambu Studio's **0.20 mm Standard** profile for the X2D 0.4 mm nozzle and Generic PETG. The sparse infill is **15% gyroid**. Stock settings include two walls, five top layers, the prime tower and ordinary color flushing. Ironing is off. The horizontal rim provides a continuous surface for a future ironing test.

[Open the sliced Bambu Studio project](cup-holder-stock-petg.3mf). The cup uses all four AMS colors. The clip prints in dark green. Assigning a second color to the clip introduced a 39 mm unsupported internal wall in the stock slice. The single-color clip passed that check and preserves the tested fit geometry. The plate has no local solid-fill overrides.

![Painted cup and solid green rail clip assembled](assembled.png)

Studio estimates **3 h 30 min and 84.45 g**, with 21 main-nozzle filament changes. Stock color changes flush to the chute and prime on the tower. These estimates and checks describe the sliced toolpaths. The physical surface finish, bottle retention and load still need a print test.
