## Sync

- **Live sync:** one button sends a Blender collection into your open Resonite world: meshes (with modifiers
  applied), transforms, parenting, visibility, materials, textures and colliders. See [[Syncing]].
- **Incremental:** later syncs send only what changed, and skip re-reading objects you haven't touched, so a
  resync of an unchanged 1 km world takes a fraction of a second. Moving an object is a single update, and an
  edited mesh or texture is re-imported once. Deleted objects are removed. Optional **auto-sync** while you edit.
- **Safe with in-world edits:** slots and components you add by hand in Resonite (grabbables, lights, ProtoFlux)
  are left alone, even through a full rebuild.
- **Visibility:** hiding an object or collection in Blender (eye icon, viewport toggle, render toggle) hides it
  in Resonite. Collections excluded from the view layer or disabled for render (such as the generated
  `RB Assets` sources) are not sent as objects of their own.
- **Blendshapes:** shape keys arrive as Resonite blendshapes; changing a value only updates its weight.
- **Shared assets:** meshes, materials and textures are imported once and reused.

## Look

- **Pixel-art friendly:** textures set to *Closest* in Blender arrive Point-filtered and uncompressed. Flat
  shading, UV seams and per-face materials come through exactly.
- **Materials:** Principled BSDF becomes `PBS_Metallic`; Emission (or the *Unlit* toggle) becomes `UnlitMaterial`;
  *Transparent* gives alpha blending (opacity from the Principled Alpha value); *Cutout* gives alpha clipping.

## Scale and performance

- **Texture atlases:** atlas groups put their objects' textures on shared pages at sync, and can merge them
  into one mesh with one renderer and one collider, for fewer textures, materials and draw calls. Nothing in
  Blender changes. See [[Texture Atlases]].
- **Colliders:** per object, a mesh or box collider. Objects named `*_col` are collision only.
- **Chunking:** big meshes split into chunks in Resonite, so it can cull them. Edits re-send only the chunks they
  touch.
- **LODs and culling:** chunks get coarser distance versions (crack-free) and an `LODGroup`; colliders use the
  coarse mesh; scatter chunks hide when tiny on screen. Built for worlds of 1 km and more.

## World building

- **Terrain generator:** layered noises, hydraulic and thermal erosion, terraces, roads and rivers along curves,
  presets (plateaus, hills, mountains, island, canyon), tiled generation with no size limit, resizing that keeps your sculpting; flat shading,
  pixel-consistent UVs on slopes and cliffs. Every parameter stays live in Blender, and your sculpting is kept
  when you regenerate. See [[Terrain]].
- **Surface layers:** rule-based grass, dirt, sand, snow and rock by height, slope and masks, evaluated live in
  Geometry Nodes. See [[Surface Layers]].
- **Blended borders:** optional height-blended transitions between surface layers in Resonite: ragged,
  pixel-like edges instead of grid steps. See [[Surface Layers]].
- **Brushes:** paint or erase any surface layer by hand with circle, plane or path brushes (meshes and beveled
  curves seen from above). They stay live, survive regenerating the terrain, and are never synced.
- **Water:** a chunked pixel-water plane at any level; the beach follows the water line. See [[Water]].
- **Scatter layers:** place trees, rocks or any collection over a terrain by surface layer, height, slope and
  masks, with Poisson spacing, clustering and random scale and rotation. See [[Scatter and Assets]].
- **Procedural assets and Populate:** seeded low-poly pixel-art pines, trees, bushes, rocks, grass tufts and
  stumps; one click scatters a starter ecosystem over a terrain.

## Visualisation

- Per-layer thumbnails (saved with the .blend), a step-by-step preview of the layer stack, and a terrain overlay
  shader (height, slope, flow, sediment, wetness, curvature, layer output/mask, surface layers, chunks) with
  contour lines. See [[Visualisation]].
