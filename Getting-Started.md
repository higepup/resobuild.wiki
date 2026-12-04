## Requirements

- Blender 4.2 or newer (tested on 5.1).
- Resonite running **on the same machine** as Blender: textures are imported from files on disk.

## Install

Follow the [Install section of the README](https://github.com/higepup/resobuild#install): either install the
extension zip from *Edit › Preferences › Get Extensions › ⌄ › Install from Disk…*, or link a clone for
development. Then enable **ResoBuild** in *Preferences › Add-ons*.

## Connect to Resonite

1. In Resonite, open the **Session** dash and enable **ResoniteLink**. Note the port it shows. The port changes
   every session.
2. In Blender, open the 3D view's sidebar (N) and the **ResoBuild** tab.
3. Set **Link** to `ws://localhost:<port>`.

## Your first sync

1. Put what you want in-world in its own collection, for example `World`, and pick it as **Collection** in the
   sidebar. Leaving Collection empty syncs the whole scene.
2. Press **Sync**. The build appears under a `ResoBuild: <collection>` slot at the world root.
3. Move or edit something and press **Sync** again: only the change is sent.

## Your first world

1. **Add Terrain** (sidebar, or *Add › Mesh*) and pick a preset such as *Rolling Hills*. See [[Terrain]].
2. With the terrain selected, **Add Water**, then **Populate** to scatter trees, bushes, rocks and grass.
3. Sync, walk around in Resonite, adjust in Blender, sync again.

The [[Art Workflow]] page describes a full first loop, including painting your own tiles.
