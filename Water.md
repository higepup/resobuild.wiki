With a terrain selected, **Add Water** adds a flat, transparent pixel-water plane over the terrain's footprint at
the chosen level.

- The plane is chunked like the terrain.
- The terrain's *Sand* surface layer moves to the water line, so beaches follow the water.
- The water level is stored on the terrain; [[Scatter and Assets|Populate]] uses it to keep plants above water.

Check the level with the overlay's *Height* channel and contour lines (see [[Visualisation]]).

For rivers, carve a bed with a *Path / River* terrain layer (see [[Terrain]]). There is no separate river
surface.
