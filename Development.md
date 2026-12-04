Developer documentation lives in the repository, next to the code, so it changes together with it:

- [docs/ARCHITECTURE.md](https://github.com/higepup/resobuild/blob/main/docs/ARCHITECTURE.md): data flow,
  module map, coordinate conventions, the sync model (slot tags, content addressing, batching, chunks and LODs,
  change tracking), the terrain pipeline, visualisation, key decisions, performance and known limits.
- [docs/DEVELOPMENT.md](https://github.com/higepup/resobuild/blob/main/docs/DEVELOPMENT.md): code layout,
  development setup, and every test script with what it needs and how to run it.

## Quick reference

Link a clone into Blender for development:

```powershell
tools\install_dev.ps1 -BlenderVersion 5.1      # Windows
```
```sh
tools/install_dev.sh 5.1                       # Linux / macOS
```

Run a test in background Blender:

```sh
blender -b --factory-startup --python tools/<script>.py -- [arguments]
```

Build the extension zip:

```sh
mkdir dist
blender --command extension build --source-dir resobuild --output-dir dist
```
