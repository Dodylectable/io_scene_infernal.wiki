Nothing exported has been tested in-game yet as of writing this wiki so reports are welcome.

## Where Things Are
| Folder | Files |
| --- | --- |
| `skeletal\` | Characters and animated objects (`.bfm`, `.skb`) |
| `models\` | Static models (`.smb`) |
| `materials\` | Materials (`.mtb`) |
| `art\` | Textures (`.tex`) |
| `animations\` | Animations (`.ani`) |
| `world\` | Levels (`.bst`) and their placements (`.lvl`) |

## Notes
- One game unit is a foot. Imported models are scaled to meters through their root Empty.
- A few models have a material inside instead of a name. It's edited in the same panel and written with the model.
- Many `.ani` files that skeletons list aren't in the game's archives. The importer skips them and tells how many.
- Some skeletal models ship without their skeletons but they still work.
- Levels come with their actors as Empties and the models they use, Cubemaps show their first face.
