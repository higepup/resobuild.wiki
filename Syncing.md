## The ResoBuild panel

Open the 3D view's sidebar (N) › **ResoBuild**:

| Setting | What it does |
|---|---|
| **Link** | `ws://localhost:<port>`, the port shown in Resonite's Session dash |
| **Collection** | What to send. Empty means the whole scene. |
| **Sync** | Sends what changed since the last sync. |
| **Rebuild all** | Re-creates the components of every synced object. Use it if something in-world looks wrong. |
| **Auto-sync on edit** | Syncs about half a second after you stop editing. It waits while you're in Edit, Sculpt or Paint mode. |

The build appears under a `ResoBuild: <collection>` slot at the world root, with an `Assets` slot holding the
shared textures, materials and meshes.

## What gets sent

- Every object in the collection and its child collections, with modifiers applied, its transform, parent and
  visibility.
- Child collections that are **excluded from the view layer** or **disabled for render** are skipped, with
  everything in them. The generated `RB Assets/<Kind>` collections are like this, so scatter sources never show
  up in-world on their own. Scatter layers still use them.
- Hidden objects arrive as inactive slots. That covers the eye icon, the viewport (monitor) toggle, hiding a
  collection, and *Disable in Renders*. Showing the object again activates the slot. Collision-only (`*_col`)
  objects only follow *Disable in Renders*, so you can hide them while you work and keep their colliders.
- Shape keys arrive as blendshapes (see below).

## What syncing changes

- A moved, renamed or hidden object is a single slot update.
- An edited mesh re-sends only the chunks it touches. A changed texture is re-imported once.
- Material colour or texture changes update the material in place.
- An object deleted in Blender is removed in Resonite, together with anything you parented under its slot
  in-world.
- Objects you haven't changed are not read again, so a resync of an unchanged world is fast. After a Blender
  restart the first sync converts everything once more; the result is the same.

## Connecting to a world you already synced

**Sync** finds what it put in the world before and continues from there; nothing is sent twice.

- It works after restarting Blender or Resonite, when you renamed the build or moved it under another slot, and when
  a single object's slot was parented somewhere else (it goes back under the build, in the same place).
- Save the .blend after syncing: it holds the IDs that link objects to their slots. Without them, objects and
  materials are recognised by name, and objects take the place they have in the world.
- Something you **moved in Resonite** moves in Blender on the next sync. If you moved it in Blender too, Blender's
  place counts.
- Objects that aren't in the Blender file are still removed from the build, so open the right file before you sync.

## Working in Resonite on top

Slots and components you add by hand in Resonite (lights, grabbables, ProtoFlux) are never touched, even by
**Rebuild all**. Add them in their own slots, or on object slots: there ResoBuild only owns `MeshRenderer`,
`SkinnedMeshRenderer`, `MeshCollider`, `BoxCollider` and `LODGroup`.

## Blendshapes

Shape keys become Resonite blendshapes. The object gets a `SkinnedMeshRenderer` whose blend shape weights are
your shape key values:

- Changing a value (by hand, a driver or animation) is a small weight update on the next sync. The mesh is not
  sent again.
- A muted shape key weighs 0.
- The shapes are measured through the object's modifiers, so a mirrored or bevelled mesh deforms the same way
  in Resonite.
- **Chunked** objects (Chunk Size > 0) and collision-only objects get their shape keys baked in at the current
  values instead: a value change then re-sends the mesh. The same happens if a modifier changes the mesh's
  topology when a shape key moves, and for absolute (non-relative) shape keys.

## Per-object settings

Select an object to see these in the sidebar:

| Setting | What it does | Guidance |
|---|---|---|
| **Collider** | None, Mesh or Box. | For complex props, use Box or model a simplified `*_col` object instead. Objects named `*_col` are collision only and never rendered. In a merged atlas group, **Merged Collider** makes the whole group collide instead; see [[Texture Atlases]]. |
| **Chunk Size** | Splits the mesh into squares in Resonite. Resonite can cull chunks out of view, and an edit re-sends only touched chunks. 0 means one mesh. | Terrain: 16 m (the default) for small worlds, 32–64 m for 512 m–1 km. Bigger chunks mean fewer slots and draw calls but coarser culling and bigger re-sends. 0 for props. |
| **LOD Levels** (0–2) | Coarser copies for distance. On a chunked mesh: of each chunk, on a grid of chunk/8 (LOD1) and chunk/4 (LOD2), joined without cracks. On anything else (a prop, or an object a scatter layer places): of the whole object; see [Prop LODs](#prop-lods). Colliders use the coarsest. | 2 on terrains (the default). If the mesh cell is already as coarse as chunk/8, LOD1 saves little: raise Chunk Size or drop a level. |
| **Cull Below** | Hides a chunk, or a prop, smaller than this fraction of the screen height. | Scatter layers: 0.02 by default, 0.06 for grass tufts. Keep 0 on terrain and water. |
| **Pixel-sharp textures** | Sets the object's image textures to *Closest*. | |

### Prop LODs

An object that isn't chunked gets LODs of the whole object. Set them on the object itself; where a scatter layer
places it, its instances use them too.

| Setting | What it does |
|---|---|
| **LOD Levels** (0–2) | How many coarser versions. They take over at 15% and 5% of the screen height. |
| **Detail per Level** | Share of the triangles a generated level keeps: 0.4 (the default) gives LOD1 40% and LOD2 16%. Generated levels are Blender's Decimate (Collapse) on a copy; your mesh isn't changed. |
| **LOD1 Mesh**, **LOD2 Mesh** | Your own mesh for that level instead of a generated one. Its position doesn't matter (model it at the same origin). It isn't synced or scattered on its own. |
| **Cull Below** | Hides the object smaller than this fraction of the screen height. |

Objects with shape keys, baked light or atlased textures are sent without LODs.

## Materials

| Blender | Resonite |
|---|---|
| Principled BSDF | `PBS_Metallic` |
| Emission, or the **Unlit** toggle | `UnlitMaterial` |
| **Transparent** toggle | Alpha blending, opacity from the Principled Alpha value |
| **Cutout** toggle | Alpha clipping |

- One texture per material: the first Image Texture feeding the Base Color (or an Emission colour).
- Image Texture on **Closest** arrives Point-filtered and uncompressed, which keeps pixel art crisp. Any other
  interpolation arrives Bilinear and compressed.
- A saved, unchanged image is imported straight from its file. Unsaved paint is written to a temporary PNG.
- Objects without materials get a shared default material.
