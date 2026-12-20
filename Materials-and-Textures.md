The game data of a material is in **Material Properties > Terminal Reality's Infernal Engine: Material**. Exporters read it from there.

## BloodRayne 1-2 and Aeon Flux
Materials are stored inside the models: texture names, blend mode and flags. They're written with the model.

## Ghostbusters and The Walking Dead
Materials are files of their own, `materials\<name>.mtb`, that the models name. The panel shows what can be edited:
- **Game Material**: The name the model asks for. Change it to get a new `.MTB` so other models that use the original stay as they are.
- **Blend Mode**: Opaque, Alpha Test or Alpha Blend.
- **Textures**: The path of every slot relative to the game's `art` folder (`char\GB\stantz\ray_diff.tga` loads `art\char\GB\stantz\ray_diff.tex`). The `.tga` is how the game writes it; The file it loads is the `.tex`.
- **Parameters**: Named values for the materials that have them. The game changes many of them while it runs.
- **Reload Textures** builds the shader nodes again from the paths in the panel. **Reset** goes back to what the `.MTB` has.

Swapping the image in a texture's node counts as a change too: the exporter writes that image's path.

### Importing a .MTB
They come in with the model when **Load Textures** is on and the game's folder is found. To load one by hand use **File > Import > Material (.MTB)**. A material with that name in the scene gets filled in so a model imported without its materials shows them afterwards.

### Exporting
- **Material(s) (.MTB)** writes the ones you pick.
- The model exporters write every renamed or edited material to a `materials` folder next to the model (**Export Changed Materials**).
- Editing a material **without renaming it** changes every model that uses it.
- The shaders inside a `.MTB` are compiled, so they can't be changed. To get another look, start from a material that has it.

### What You See in Blender
Diffuse, normal and specular maps, alpha by blend mode, occlusion and self-illumination are set up. Every material has its own shader in the game, so this is the common case:
- Self-illumination the game switches on (The lights of a proton pack) starts at strength 0. Raise **Emission Strength** to see it.
- Walkers in The Walking Dead take their colors from a gradient image. Change the two **Row** values in the node tree to see the other skin and clothes colors.
- The remaining slots (second layers, damage, flow maps, etc.) are in the panel but not wired up.

## Textures (.TEX)
Settings are per image, in the **Image Editor** sidebar (N) > **Infernal Engine**: game, format, mip levels and flags. An imported texture has the original's.
| Format | Use it for |
| --- | --- |
| DXT1 | Color without Alpha (Ghostbusters, The Walking Dead) |
| DXT5 | Color with Alpha |
| B8G8R8A8 | Uncompressed, For gradients and small images |
| R8G8 | Normal maps (Ghostbusters, The Walking Dead) |

BloodRayne and Aeon Flux have their own list with palette formats.
