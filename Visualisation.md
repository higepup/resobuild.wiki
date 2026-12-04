Visualisation is Blender-only. It never changes the mesh or its materials, so nothing of it reaches Resonite.

## Layer thumbnails

After **Generate**, every terrain layer in the list gets a thumbnail of the terrain after it. The selected layer
also shows:

- **Output:** what the layer added (red) or removed (blue): the noise itself, or where erosion carved and
  deposited.
- **Mask:** if the layer has one.
- **Result:** the terrain after the layer.

Thumbnails are saved with the .blend and survive renaming the terrain, so they come back when you reopen the
file without generating again. After a reopen, the layer channels of the overlay use a slightly coarser saved
copy until the next Generate.

## Preview Up To Layer

Generates only down to the selected layer. Click through the list to watch the terrain build up. Turn it off
before syncing.

## Terrain overlay

**Terrain Overlay** colours the terrain in the 3D view, in any shading mode, by a channel. It targets the active
object or a terrain you choose.

| Channel | Useful for |
|---|---|
| Height | Setting water and snow levels (with contour lines) |
| Slope | Choosing rock and scatter slope limits |
| Flow, Sediment, Wetness | Seeing where dirt paths, rivers and lush plants belong |
| Curvature | Ridges and hollows |
| Layer Output / Mask / Result | What the selected terrain layer does |
| Surface Layers | Checking which material lands where |
| Resonite Chunks | The chunks the object syncs as. An object with Chunk Size 0 shows as one chunk. |

Options: contour lines, opacity, an automatic or fixed range, and a colour-bar legend.

The overlay needs a Blender window with a GPU; it is not drawn in background (command-line) mode.
