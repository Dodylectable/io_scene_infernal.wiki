## Requirements
- **Blender 4.X or 5.X** (Developed on 4.5 LTS and also tested on 5.0.1).
- The game's files **extracted** from their `.POD` archives. [Infernal_PODTool.py](https://github.com/Dodylectable/Research/blob/main/Python/Infernal_PODTool.py) extracts and packs them.

## Installing
1. Download a release zip.
2. In Blender: **Edit > Preferences > Add-ons**, the drop-down at the top right > **Install from Disk...**, and pick the zip.
3. Tick the add-on (**Terminal Reality Infernal Engine Modding Toolkit**) if it isn't already.

Updating: Remove the old version first (or overwrite its folder in `%APPDATA%\Blender Foundation\Blender\<version>\scripts\addons\io_scene_infernal`), then restart Blender.

## Extracting the Games
- Keep the **folder structure** of the archives. The importers find skeletons, materials, textures and animations through it.
- Extract a game's archives into **one folder**, patches last, so `materials\`, `art\`, `skeletal\`, `models\` and `animations\` sit next to each other.
- For files you keep somewhere else, set the game's folder in the add-on's preferences.

## Where Everything Is
- **File > Import > Terminal Reality's Infernal Engine**: One importer per file format.
- **File > Export > Terminal Reality's Infernal Engine**: One exporter per file format.
- **Material Properties > Terminal Reality's Infernal Engine: Material**: The game data of a material.
- **Image Editor sidebar (N) > Infernal Engine**: Format, mip levels and flags of a texture.
- **Armature (Data) and Bone Properties**: What the game stores per skeleton and bone.
- **Object Menu**: Vertex groups from bone indices to bone names and back.

## Tips
- Pick the **Game** at the top of every importer and exporter first; Options a game doesn't use are hidden.
- **Path fields** (Skeleton, Bind Pose Model, Source Model, Source Skeleton) have an eyedropper: Click it then the file in the same file browser's list. The file you came to import stays picked. Typing or pasting a path works too.
- Every importer takes several files at once.
- Importers print what they read in the **System Console** (Window > Toggle System Console), Handy when something looks wrong.
