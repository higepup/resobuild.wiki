Every terrain gets a list of **surface layers** in the sidebar: Grass (base), Dirt, Sand, Snow and Rock, each
with a seeded placeholder pixel tile. Each later layer paints its material over the earlier ones on the faces
that match all of its rules.

## Rules

- **Height** range and **Slope** range.
- **Mask:** an attribute range, such as `rb_flow` or `rb_wet` from the generator (see [[Terrain]]), or any
  attribute you paint or name.
- **Breakup:** noise so borders don't follow the mesh grid.

Rules are evaluated in Geometry Nodes, so they follow your sculpting live. Add, remove and reorder layers with
the list buttons.

## Brushes

Brushes let you place a layer by hand where the rules don't reach: a trail, a clearing, a patch of sand. Each
layer has two brush collections:

- **Paint brushes:** any mesh in the collection, seen from straight above, forces the layer on the terrain faces
  under it.
- **Erase brushes:** switch the layer's rules off under them, so the earlier layers show through.

The base layer has paint brushes only; they force the base material. A layer can have brushes and no rules.

To add a brush, place the 3D cursor and press a button in the layer's **Brushes** box. The brush appears just
above the terrain, in an `RB Brushes/<terrain> <layer>` (or `... Erase`) collection that is created on first
use. Brushes show as wireframes. The new brush is selected so you can move it straight away; its sidebar
names the terrain and layer it paints, and **Select Terrain** takes you back to the layer.

- **Circle:** 4 m radius.
- **Plane:** 8 m across.
- **Path:** a Bezier curve with a bevel. It paints a band of its width: 3 m by default; change *Bevel Depth*.
- Any mesh object you move into a brush collection works too.

Brushes are live: move, scale, reshape or delete one and the terrain updates, as with sculpting. They are
separate objects, so they survive regenerating the terrain, tiling and resolution changes. The layer's
**Breakup** also roughens brush edges. Hiding a brush in the viewport doesn't switch it off: delete it, or move
it out of the collection.

**Priority.** Paint wins over every layer's rules, whatever the layer order. Where paint brushes of two layers
overlap, the later layer wins.

**Scatter follows.** Scatter layers filter by surface layer, so they follow brushes: paint grass and the grass
scatter grows there; erase rock and its scatter goes too. See [[Scatter and Assets]].

**Brushes stay in Blender.** The `RB Brushes` collection is disabled for render, and sync skips render-disabled
collections, so brushes are never sent to Resonite.

## Blend Layers

Turn on **Blend Layers** under the surface layer list for soft, ragged borders between layers in Resonite instead
of one-cell steps. It is on for new terrains.

- **Width** (2 m by default): how far a border fades from one layer to the next. Lower keeps small painted
  details crisp; higher gives broad transitions.
- **Transition** (0.05 by default): how sharp the blend is. Small values let each texture's brighter pixels win
  near a border, giving pixel-art edges; larger values give a smoother fade.
- Cliffs and terrace walls blend too: the ground layer on top fades down the wall, and the layer at the foot
  creeps up it, over **Width** (at most half the wall's height, so short terraces still show their rock). The
  ground next to a cliff keeps its own layer.
- Each chunk blends at most 4 layers. If more meet in one chunk, the least-used one is replaced there by its
  nearest neighbour layer.
- Blending uses each layer's texture and colour; Unlit, Cutout and Transparent don't apply to blended faces.
- Rules, brushes and scatter work as before. Material Preview in Blender shows the blend.
- Needs a terrain made with **Add Terrain** (the ResoBuild Terrain modifier).

## Tips

- Use the overlay's *Slope* and *Height* channels to pick thresholds, and *Surface Layers* to check the result
  (see [[Visualisation]]).
- `rb_flow` makes good dirt paths along runoff; `rb_wet` marks lush valley floors.
- [[Water]] moves the Sand layer to the water line for you.
- Trails: a path brush on Dirt. Clearings: a circle brush on Grass, or an erase brush on the layer in the way.
- Fix small spots the rules got wrong with an erase brush instead of tightening the rules for the whole terrain.

## Using your own tiles

Each layer's **Material** can be any material. The quickest way is to open a layer's material (for example
*Terrain Grass*) and load your PNG into its Image Texture node.

- Keep the Image Texture node on **Closest**, so the texture arrives in Resonite Point-filtered and uncompressed.
  The **Pixel-sharp textures** button sets every image in the active object's materials.
- Make the tile width = texel density × the terrain modifier's *Tile Size*. At 16 px/m and 1 m, that's 16 px.
- Keep the shader simple: Principled BSDF for lit, Emission or the **Unlit** toggle for the pure retro look.

[[Art Workflow]] has more on painting tiles.
