## Importing
- **Skinned Model (.BFM)** brings its skeleton along. For BloodRayne and Aeon Flux you can pick another `.SKB`; The later games always use the one next to the model.
- **Skeleton (.SKB)** imports a skeleton alone. The file has no bone positions but a model does: It uses the one you pick under **Bind Pose Model** else one that fits from the same folder.
- **Animation (.ANI)** puts one file on the selected armature.
- **Skeleton's Animations (.SKB)** imports what the skeleton lists. A character can list hundreds so use **Name Contains** to get the ones you want.
- **Apply Root Motion** moves the whole skeleton as the game would. Otherwise animations play in place.

Each animation becomes an Action. Mirrored and backwards animations come in the way they look in the game.

## Exporting Animations (.ANI)
Not for BloodRayne, see below.
- Pick the Actions in the list. The ones you **edited since importing** are already ticked.
- If you export anywhere inside an `animations` folder, each one goes to the file it came from. Elsewhere they're written side by side in the folder you picked.
- The armature is played frame by frame so constraints and drivers end up in the file.
- **Bones you didn't touch keep the game's own keys** and an Action you didn't edit is written as it was.
- Root motion and moving attachment points are kept from the original file. Keep the length the same if an animation has them: they aren't retimed.
- Mirrored and backwards entries share a file with the plain one. The exporter turns them back; If you pick two that use the same file the first is written and the report says so.

## Exporting Skeletons (.SKB)
- The **Source Skeleton** is the original `.SKB` (blank = the imported one). States, events, sounds and parameters come from it.
- Picked Actions update their entry in the skeleton's list: Length, Frame Rate and Transition. An Action the list doesn't have is **added** (Not for The Walking Dead).
- **BloodRayne** keeps the keys in the `.SKB` itself so this is how you export its animations.
- For the other games the list only names the `.ANI` files so export those too.

### Values of an Action
They're in the Action's **Custom Properties** and can be changed there:
| Property | Meaning |
| --- | --- |
| `infernal_frame_rate` | Frames Per Second |
| `infernal_transition` | What follows: loop (`-2`), hold the last frame (`-1` in BloodRayne 2 and Aeon Flux, `-3` in Ghostbusters and The Walking Dead), or the number of another animation in the list |

Rename an Action to make it a new animation. A copy keeps the original's keys on every bone you leave alone.

## Adding, Removing and Renaming Bones
1. Edit the armature. New bones go under the bone they belong to.
2. Weight your mesh to them.
3. Export the model **and** the skeleton. Both reports tell what changed.

- Left and right bones are paired by their names (`_L` / `_R`, `left` / `right`) for mirrored animations.
- Existing animations keep working: They find bones by name (BloodRayne by number which the skeleton exporter updates). New bones stay at rest in them.

## Good to Know
- The games scale bones along their own axes, Blender along the bone. An animation that stretches a bone **unevenly and turns it** can't be shown exactly. It only matters if you edit that bone; The ones you don't touch keep their keys.
