After reading the [[Game Limitations]] page you should be informed on what to expect when modding those games. Here's a quick list of what you have to do:

1. **Import the original model** you're replacing. It brings everything the game needs along: Part names, Skeleton, Attachment points, Material data and the model's scale.
2. Do your work in Blender. Put your meshes under the same armature, weighted to its bones and name them after the parts they replace.
3. Set up the **materials** . Exporters read the values in the Material properties; The shader nodes are only there for the look in Blender.
4. Remove what you don't want to export or select what you do and tick **Selected Only**.
5. Export with **File > Export > Terminal Reality's Infernal Engine** with the game picked at the top.
6. Put the file in the game's folder structure, pack it, and test it in-game. Keep a backup of the original.

## Skinned Models (.BFM)
- The **Source Model** is the original `.BFM`. Blank means the one the armature was imported from. Its part table, skeleton name and material data are kept.
- Don't overwrite your only copy of the original since the next export needs it again.
- A mesh's weights are cut to the four heaviest and normalized.
- Vertices without weights are painted to the root bone. The report tells how many there are.

## Static Models (.SMB)
- Meshes in a `<model>_collision` collection are written as collision. For Aeon Flux and later the exporter builds the collision tree, which the games need.
- Object animation (doors, breakable pieces, etc.) is written with **Export Animation**: one frame per scene frame.
- Empties are the model's locators.

## Size and Orientation
Imported models stand up under an Empty named `<model>_Root`, and their mesh data stays in the game's own units. Move, turn and scale that Empty as you like: the exporter works relative to it. For a Ghostbusters or Walking Dead model you made from scratch, tick **Scene in Meters** when your scene is in meters.

## What to Export
| You changed | Export |
| --- | --- |
| Meshes, weights, attachment points | `.BFM` or `.SMB` |
| Bones | `.BFM` **and** `.SKB` |
| An animation | `.ANI` (BloodRayne: `.SKB`); also `.SKB` when its length, speed or name changed |
| Material paths or values | `.MTB` or the model with **Export Changed Materials** (BloodRayne and Aeon Flux: the model) |
| A texture | `.TEX` |
