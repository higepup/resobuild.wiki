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
- Objects disabled for render arrive as inactive slots.

## What syncing changes

- A moved, renamed or hidden object is a single slot update.
- An edited mesh re-sends only the chunks it touches. A changed texture is re-imported once.
- Material colour or texture changes update the material in place.
- An object deleted in Blender is removed in Resonite, together with anything you parented under its slot
  in-world.
- Objects you haven't changed are not read again, so a resync of an unchanged world is fast. After a Blender
  restart the first sync converts everything once more; the result is the same.

## Working in Resonite on top

Slots and components you add by hand in Resonite (lights, grabbables, ProtoFlux) are never touched, even by
**Rebuild all**. Add them in their own slots, or on object slots: there ResoBuild only owns `MeshRenderer`,
`MeshCollider`, `BoxCollider` and `LODGroup`.

## Per-object settings

Select an object to see these in the sidebar:

| Setting | What it does | Guidance |
|---|---|---|
| **Collider** | None, Mesh or Box. | For complex props, use Box or model a simplified `*_col` object instead. Objects named `*_col` are collision only and never rendered. |
| **Chunk Size** | Splits the mesh into squares in Resonite. Resonite can cull chunks out of view, and an edit re-sends only touched chunks. 0 means one mesh. | Terrain: 16 m (the default) for small worlds, 32–64 m for 512 m–1 km. Bigger chunks mean fewer slots and draw calls but coarser culling and bigger re-sends. 0 for props. |
| **LOD Levels** (0–2) | Coarser copies of each chunk for distance: a grid of chunk/8 (LOD1) and chunk/4 (LOD2), joined without cracks. Colliders use the coarsest. | 2 on terrains (the default). If the mesh cell is already as coarse as chunk/8, LOD1 saves little: raise Chunk Size or drop a level. |
| **Cull Below** | Hides a chunk smaller than this fraction of the screen height. | Scatter layers: 0.02 by default, 0.06 for grass tufts. Keep 0 on terrain and water. |
| **Pixel-sharp textures** | Sets the object's image textures to *Closest*. | |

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
