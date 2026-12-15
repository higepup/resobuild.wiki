An **atlas group** puts the textures of several objects together on shared pages when you sync, so Resonite has
fewer textures, fewer materials and fewer draw calls. With **Merge Meshes** on, the objects also arrive as a single
mesh with one renderer.

Nothing in Blender changes: your meshes, UVs, materials and images stay as they are. The atlas only exists in what
**Sync** sends, so you can make, change or delete a group at any time.

## When to use one

- A room, a shelf or a market stall full of small props, each with its own little texture.
- A building kit (walls, trims, windows) where every piece has a texture of its own.

An atlas saves draw calls and materials, not video memory: each texture gets a border of padding, so the pages
take a little more memory than the textures did. It also doesn't help objects that already share one material.

## Making a group

Open the 3D view's sidebar (N) › **ResoBuild** › **Texture Atlases** (closed by default).

1. Select the objects and press **New Group from Selected** (or **+** once a group exists).
2. Press **Check** to see what the atlas will be. Nothing is sent.
3. **Sync**.

| Control | What it does |
|---|---|
| **+** / **−** | New group from the selected objects; delete the group. Its objects get their own textures and materials again at the next sync. |
| **Add** | Puts the selected objects in this group. An object is in one group at most, so it leaves its old one. |
| **Remove** | Takes the selected objects out of this group. |
| **Select** | Selects the group's objects. Hidden ones can't be selected. |
| **N object(s)** | Lists the members. Click a name to select it, **×** to take it out. |
| **Show** | Appears when the active object is in another group, and switches to that group. |

Terrain, scatter, water and collision-only (`*_col`) objects can't join a group; they keep their own materials.

## Settings

| Setting | What it does | Guidance |
|---|---|---|
| **Page Size** | The largest page: 1024, 2048 (the default) or 4096 pixels. What doesn't fit goes on another page. | Textures are **never scaled down**, so pixel art stays exact. A page is only as big as what is on it. A texture larger than the page size stays on its own. |
| **Padding** | Pixels of edge colour around each texture (default 4), so filtering doesn't pull in its neighbours. | Mostly for smooth (Linear) textures. *Closest* atlases use half, since their pixels don't blur. The default keeps the first mipmap levels clean. |
| **Merge Meshes** | Sends the group's objects as one mesh with one renderer: the fewest draw calls. | On by default. Resonite then culls the group as one piece, and its items can't be moved one by one in-world. Best for one area, like a room or a shelf. Turn it off to keep each object as its own slot (still atlased). |
| **Merged Collider** | The whole merged mesh collides, whatever each object's **Collider** setting. | Off by default: then only objects whose Collider is *Mesh* collide. One switch for a room instead of a setting per object. Needs **Merge Meshes**. Objects with a *Box* collider stay apart either way. |
| **Check** | Works out the group's atlas now, as the next sync would. Nothing is sent. | Use it after adding objects or changing settings. |

## The status box

After a **Sync**, **Analyze** (in Diagnostics) or **Check**, the panel shows what the atlas is:

- How many materials share how many atlas materials, and how many textures become how many pages.
- Each page with its size and kind, such as *lit, Closest* or *unlit, Linear, transparent*.
- Video memory before and after, estimated.
- How many objects were merged into one mesh, and whether all of it collides.
- **Left out**, **Not atlased** and **Not merged** lists, each item with the reason.

## What goes in

- **Every material** of the group's objects. A textured material goes in with its own texture at its own size; a
  material without a texture becomes a small swatch of its colour. The same texture used in several materials is
  stored once.
- **One atlas per kind.** Materials that need different settings in Resonite can't share a page, so each kind has
  its own atlas: lit or unlit (Emission, **Unlit**), *Closest* or smooth filtering, and opaque, **Cutout** or
  **Transparent**. A group with all of them has more pages, each still shared.
- **Pages, not downscaling.** When one page is full, the rest goes on another page of the same kind.

## What is left out

These materials keep their own texture and material. The panel lists them under **Left out**:

| Reason | Why |
|---|---|
| **its texture repeats on _object_** | The faces' UVs go outside the 0–1 square, so the texture tiles. An atlas can't tile one texture, so the material stays out for the whole group, even if only one object repeats it. |
| **scrolls** | Scrolling textures move their UVs in Resonite. |
| **its texture is larger than _page size_** | It doesn't fit on a page. Raise **Page Size** or leave it. |
| **its image has no pixels** | The image is empty or missing. |

Objects that can't join (terrain, scatter, water, colliders) are listed under **Not atlased**.

## What isn't merged

With **Merge Meshes** on, these objects are atlased but stay as their own slots, listed under **Not merged**:

| Reason | Why |
|---|---|
| **has shape keys** | Blendshapes need their own renderer. |
| **is split into chunks** | Chunk Size is above 0. Chunks are culled one by one. |
| **has a box collider** | A box collider belongs to one object. |
| **has a light map per material** | Its baked light can't share a mesh. |
| **is baked apart from the others** | One merged mesh has one light map. Objects whose light comes from another bake than most of the group stay apart. |

Hidden objects are left out of the merged mesh and come back when you show them again.

## In Resonite

- Without merging, each object keeps its slot as usual, with the atlas materials on its renderer.
- With merging, the group is one slot called `<group> (merged)` under the build, with one `MeshRenderer` and,
  when something in it collides, a `MeshCollider`. The objects have no slots of their own. Anything parented to
  them goes under the next slot up.
- Turning **Merge Meshes** off brings the objects' slots back; the merged slot is removed.
- An unchanged page isn't sent again. Editing a texture's pixels or a material's colour sends only the new page.
  Moving or editing one merged object sends the whole merged mesh again.

## Baked light

The atlas only happens at sync, and light maps use their own UVs. A bake stays valid with or without an atlas, so
making or deleting a group needs no new bake. With **One Map per Material** each original material keeps its own
baked material: you still get fewer textures, but not fewer materials. The panel says so.

## Limits

- **Mipmaps.** Far away, small mipmap levels can mix neighbouring textures however large the padding. Keep
  textures that must stay clean at a distance out of the group, or use *Closest* filtering.
- **Pages aren't powers of two.** A page is only as big as its contents, in steps of 4 pixels.
- **One piece in-world.** A merged group is culled as one, and its parts can't be grabbed or moved one by one. Put
  grabbable props in a group without **Merge Meshes**, or in none.
