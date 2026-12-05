## Add a terrain

**Add Terrain** (sidebar, or *Add › Mesh*), then adjust the redo panel right away:

| Setting | Use |
|---|---|
| **Preset** | *Terraced Plateaus*, *Rolling Hills*, *Eroded Mountains*, *Island*, *Canyon Lands*, or modifier noise only |
| **Size**, **Cell** | Footprint and mesh grid spacing. 1 m cells suit a 64–256 m area; use 2 m for a 1 km world. |
| **Chunk Size** | How the terrain is split in Resonite (see [[Syncing]]). |
| **Pixels per Tile**, **Tile Size** | Resolution and repeat of the placeholder tiles; sets your texel density. |
| **Seed** | A different terrain from the same preset. |

## Terrain layers

Each preset is a list of **terrain layers** in the sidebar, evaluated top to bottom.

- **Shapes:** Noise (fBm), Ridged, Billow, Cells, Island Falloff, Heightmap Image, Offset. Each has a height, a
  blend mode (add / max / min / multiply / replace) and opacity. The noises also have feature size, domain warp
  and seed, and all but Cells have detail.
- **Operators:** Terrace (with wandering strata), Smooth, Clamp, **Hydraulic Erosion** (rain carves channels
  and leaves sediment), **Thermal Erosion** (slopes settle to a talus angle).
- **Splines:** *Path / River* flattens or carves along a curve object (roads, river beds); *Ridge* raises one.
- **Masks:** limit any layer to a height band, a slope band or patchy noise.

Add, remove and reorder layers with the list buttons.

## Generate

Press **Generate**, or turn on **Auto Generate** for small terrains. **Resolution** (default 0.5 m) is the
simulation cell; coarser is faster while you explore.

Generation writes the heights and these masks onto the terrain, for [[Surface Layers]] and
[[scatter layers|Scatter and Assets]] to use:

| Attribute | Meaning |
|---|---|
| `rb_flow` | Where water runs |
| `rb_deposit` | Sediment left by erosion |
| `rb_wet` | Wetness |
| `rb_curv` | Curvature |

Generation is skipped when nothing in the stack has changed.

## Tiling

Terrains bigger than **Tile Size** (256 m by default) are generated in overlapping tiles that are blended
together, so there is no size limit. Both settings are in the stack panel's **Tiling** box:

- **Tile Size:** core size of one tile. Bigger tiles are fewer but each takes longer.
- **Tile Overlap:** margin shared with neighbouring tiles (default 64 m). Erosion needs a wider overlap to match
  an untiled result closely; generators match exactly.

## Sculpting

The terrain is sculptable. Generated heights are added on top of the base mesh, so regenerating keeps your
sculpting.

## Resize

**Resize Terrain** (stack panel) makes the terrain bigger or smaller around its centre. Set **Width**, **Depth**
and **Cell**; the dialog shows how many faces that makes.

- Your sculpting stays where it is, unstretched. New ground starts flat, then the layers regenerate over the
  whole new area.
- **Cell** starts at the current grid spacing. Keep it to keep the mesh detail, or raise it for a big world
  (1 km at 1 m is a million faces; 2 m is a quarter of that).
- The terrain's water is resized with it, at the same level. Surface layers, brushes and scatter follow by
  themselves.
- Layers that depend on the terrain size change shape: *Island Falloff* measures its radius as a fraction of the
  size, and erosion runs over the new area, so the old part can shift a little.
- Don't scale the object instead: that stretches the terrain, its features and its textures.

## Roads and rivers

Draw a curve object, add a *Path / River* layer and pick the curve. Give it a *Depth* and *Carve Only* for a river
bed. A *Ridge* layer raises a bank or dyke. There is no separate river surface: use [[Water]] for the water.

## The terrain modifier

The *ResoBuild Terrain* modifier does the final shaping. Adjust it in the modifier panel:

| Input | Effect |
|---|---|
| **Terrace Step** | Snaps heights to tiers; steps taller than the grid cell make rock walls (0 = smooth) |
| **Tile Size** | Metres per texture repeat; pixels per metre = texture width / Tile Size |
| **Height / Noise Scale / Detail / Seed** | Extra modifier noise (presets set Height to 0) |

UVs are projected per face, so pixels stay one size on slopes and walls. Faces are flat shaded.

Changes here are live: the terrain updates straight away, with no need to press **Generate**.

Note that the modifier's *Tile Size* (texture repeat) and the stack's *Tile Size* (generation tiles) are
different settings. Changing the stack's one needs a **Generate** (or **Auto Generate**), like any other stack
setting.

## Big worlds

For worlds of 1 km and more, a 2 m mesh cell, 1 m simulation resolution and 64 m chunks have been tested end to
end.
