## Limits

- **Same machine only.** Textures are imported from files on disk (the image's own file, or a PNG written to the
  temp folder), so Resonite must be able to read Blender's files. The connection is `ws://` only, not `wss://`.
- **The ResoniteLink port changes between sessions.** Read it from the Session dash each time.
- **The first sync after a Blender restart is slower.** Which objects are unchanged is remembered in memory
  only, so the first sync (and, if it creates the root slot, the second) converts everything again. The result
  is the same.
- **Changing one terrain layer regenerates every tile.**
- **The overlay needs a Blender window**, not a background (command-line) Blender.
- **Chunked objects bake their shape keys.** Blendshapes need a single renderer, so objects with Chunk Size > 0
  get their shape keys applied at the current values.
- **Hiding a parent hides its children in Resonite.** In Blender, hiding a parent object leaves its children
  visible; in Resonite an inactive slot deactivates everything under it.
- **Vertex Colours light leaves out texture glow.** A material that glows through its own emission texture (not its
  albedo texture) doesn't glow on objects baked with the Vertex Colours layout: vertex colours can't hold the
  texture's detail, and the glow smeared across faces like a highlight. It still lights what's around it, and the
  bake names those objects. Put them in a light group with a light map layout to keep the glow.
- **No package export.** Save the world in Resonite, or export a package in-game.
- **Brushes work from straight above.** They can't reach overhangs or terrain under other terrain. This rarely
  matters on heightfield terrain.
- **Brushes paint whole faces.** Each terrain face has one material, so a brush edge follows the face grid.

## Troubleshooting

**Sync can't connect.** Check that ResoniteLink is enabled in the Session dash and that **Link** uses the port it
shows now. On Windows, OS tools may list the port as owned by the Windows HTTP service (System) rather than by
Resonite; trust the Session dash.

**Something in-world looks wrong.** Press **Rebuild all**. It re-creates ResoBuild's components on every synced
object and keeps everything you added by hand.

**Textures look blurry in Resonite.** Set the Image Texture node to *Closest* (or press **Pixel-sharp
textures**). Other interpolation modes arrive Bilinear and compressed.

**A brush does nothing.** Check that it is in that layer's brush collection (paint or erase), that it is a mesh
or a curve with a *Bevel Depth*, and that the layer is enabled. Where a later layer's paint brush overlaps it,
the later layer wins. See [[Surface Layers]].

**A scatter layer is empty.** Check its **Collection**: it must have objects and must not contain the terrain or
the scatter layer. See [[Scatter and Assets]].

**Objects I didn't expect show up in-world.** Set **Collection** in the panel to the collection that holds your
world, or exclude the extra collections from the view layer.

**An object is missing in Resonite.** Check that it isn't hidden in Blender: the eye icon, the viewport toggle
and hidden collections now hide its slot too.

**Something I parented in Resonite disappeared.** Deleting an object in Blender deletes its slot, including
anything under it in-world. Keep hand-made content in its own slots.
