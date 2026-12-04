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

## Tips

- Use the overlay's *Slope* and *Height* channels to pick thresholds, and *Surface Layers* to check the result
  (see [[Visualisation]]).
- `rb_flow` makes good dirt paths along runoff; `rb_wet` marks lush valley floors.
- [[Water]] moves the Sand layer to the water line for you.

## Using your own tiles

Each layer's **Material** can be any material. The quickest way is to open a layer's material (for example
*Terrain Grass*) and load your PNG into its Image Texture node.

- Keep the Image Texture node on **Closest**, so the texture arrives in Resonite Point-filtered and uncompressed.
  The **Pixel-sharp textures** button sets every image in the active object's materials.
- Make the tile width = texel density × the terrain modifier's *Tile Size*. At 16 px/m and 1 m, that's 16 px.
- Keep the shader simple: Principled BSDF for lit, Emission or the **Unlit** toggle for the pure retro look.

[[Art Workflow]] has more on painting tiles.
