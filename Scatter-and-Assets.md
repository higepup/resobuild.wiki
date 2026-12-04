## Populate

**Populate** (with a terrain selected) is the quick start. It generates low-poly pines, round trees, bushes,
rocks and grass tufts and adds one scatter layer for each, on suitable surface layers and slopes. Add
[[Water]] first: Populate keeps plants above the water level it finds. Running it again replaces its layers.

## Scatter layers

With a terrain selected, **Add Scatter Layer** creates a scatter object that places objects from a collection
over the terrain. Each scatter layer is its own object, so you can stack several (forest, rocks, grass tufts) on
one terrain. Select a layer to tune it:

- **Collection:** the objects to place.
- **Density** (per m²), **Min Distance** (Poisson spacing) and **Seed**.
- **On surface layers** (for example trees on grass only), **Height** range, **Max Slope** and an optional
  attribute **Mask**. Surface layer brushes count too: paint grass and the grass scatter follows; erase rock and
  its scatter goes (see [[Surface Layers]]).
- **Clustering** into groups, **Scale** range, **Random Rotation**, **Align to Ground** and **Sink**.
- **Sync As:**
  - *Merged:* one chunked mesh, chunked with the terrain (at least 32 m). Fastest in Resonite; use it for plants
    and rocks.
  - *Instances:* one slot per object, all sharing one mesh. Use it only for things you'll make interactive in
    Resonite.

### Picking the source collection

A scatter layer can't use a collection that contains the terrain or the layer itself (Blender would refuse it as
a dependency cycle). So **Add Scatter Layer** uses the active collection only when it has objects and doesn't
hold the terrain. Otherwise it uses a generated `RB Assets` collection if there is one, and tells you. The
layer's **Collection** picker only offers usable collections.

## Procedural assets

**Add Procedural Assets** generates seeded variants of pines, round trees, bushes, rocks, grass tufts and stumps
into `RB Assets/<Kind>` collections. They are low-poly, flat shaded, with 16 px/m UVs and generated 32 px palette
tiles, standing at z = 0.

The `RB Assets` collections are excluded from the view layer, so they are never synced as objects of their own;
scatter layers that use them still work.

## Your own props

1. Model them at your texel density (see [[Art Workflow]]) with the origin at the base.
2. Put them in a collection outside the synced one, or excluded from the view layer.
3. Select the terrain, **Add Scatter Layer**, and set the layer's **Collection**.
