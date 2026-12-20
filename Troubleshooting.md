Open the **System Console** (Window > Toggle System Console) first. It shows what was read and which file wasn't found.

**The model has no textures**
- The game's files have to be extracted with their folder structure. For files outside of it set the game's folder in the add-on's preferences.
- Ghostbusters and later need both `materials\` and `art\`.

**"(Asset) is a BloodRayne 2 file not Aeon Flux"**
- Pick the game the message names in the **Game** dropdown.

**None of the animations could be read**
- The skeleton only names the files. Extract the game's `animations` folder too.

**The armature has another number of bones than the skeleton**
- Import a skeleton's animations onto the armature of that same skeleton.

**A new animation doesn't show up in the game**
- Except in BloodRayne, An animation is two things: The `.ANI` file and its entry in the `.SKB`. Export both.

**The exporter lists no Actions**
- It lists the ones that animate the bones of the selected armature. Select it first.

**A model shows up broken or crashes the game after adding a bone**
- The `.BFM` and the `.SKB` have to match. Export both from the same armature, and every other model that uses the skeleton.

**A material change doesn't show in the game**
- For Ghostbusters and later, put the `.MTB` in the game's `materials` folder under the name in the panel.
- Check that the `.TEX` of every path exists in `art`.

**Glass or lights look wrong in Blender**
- The shader nodes cover the common case. See [[Materials and Textures]].
