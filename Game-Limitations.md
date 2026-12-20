## Model Related
| | BloodRayne | BloodRayne 2 | Aeon Flux | Ghostbusters | The Walking Dead |
| --- | --- | --- | --- | --- | --- |
| Bones | 105 | 120 | 205 | 200 | 200 |
| Parts of a skinned model | 200 | 200 | 200 | 200 | 200 |
| Weights per vertex | 4 | 4 | 4 | 4 | 4 |
| Vertices per mesh piece | 65535 | 65535 | 65535 | 65535 | 65535 |
| Materials of a skinned model | 1 | any | any | any | any |
| Bone name length | 31 | 23 | 23 | 23 | 23 |

The exporters check these and stop with the reason except for the materials of a BloodRayne model where one is used and the report says which.

- UV seams and hard edges split vertices on export so a mesh has more vertices in the game than in Blender.
- **BloodRayne 2**: Pieces that share a material and follow each other are skinned together in a buffer for **10,000 vertices and 10,000 triangles**. Going over it makes the renderer go crazy then crashes eventually so the exporter splits and orders the pieces around it.
- **Ghostbusters and The Walking Dead**: A mesh piece moves with at most **64 bones**. The exporter splits a mesh that needs more.
- **The Walking Dead**: Models can have three levels of detail. The exporter writes one which the game uses at every distance.

### Part Names
Skinned models are made of named **parts** (`part_head`, `part_leg_L`, etc.), and the games look them up by name. A missing part can stop the game so:
- Import the original model first and edit it or pick it as the **Source Model** when exporting;
- Keep the object names. A part whose mesh you deleted is still written without geometry.

## Skeleton Related
- A model and its skeleton have to have the **same bones in the same order**. When you add, remove or rename a bone, Export **both** the `.BFM` and the `.SKB`. The exporter will remind you.
- Other models that use the same skeleton have to be exported again too.
- **Ghostbusters and The Walking Dead** store bones depth first so a new bone moves the ones after it. The exporter takes care of it.
- **The Walking Dead**: Animations already in a skeleton can be replaced but no new ones added to its list yet.

## Material Related
- **Ghostbusters and later** keep materials in `.MTB` files together with their compiled shaders. You can edit one or make a renamed copy but not one from scratch.
- Texture paths in a `.MTB` hold at most **63 characters**.
- Not every material works on a skinned model. The exporter warns about one the game would refuse.

## Texture Related
- Sides of a compressed texture have to be multiples of 4. Use powers of two: Anything else can't have mip maps in Ghostbusters and The Walking Dead and the games' own textures are all powers of two.
- Mip maps: Up to 4096 pixels on the shorter side in Ghostbusters, 8192 in The Walking Dead. More levels than the size allows stop the game. The exporter picks a valid number.
- **Normal maps** have their green channel (Y) running **down** the texture. The importer flips it in the shader nodes and not in the image so keep new normal maps in the game's direction (DirectX style).
