# Its formats are later versions of Ghostbusters' and the folders are the same (see [[Ghostbusters: The Video Game (Remastered)]]). Nothing exported has been tested in-game yet as of writing this wiki so reports are welcome.

## Notes
- **Walkers** have no color in their diffuse map: It picks colors from a gradient image, one row for skin and one for clothes. See [[Materials and Textures]].
- Models have up to three levels of detail. The most detailed one is imported and the only one exported.
- Several models store hair, lashes and cloth as two-sided triangles.
- A skeleton's animations are small trees of nodes. Entries that exist can be updated; New ones can't be added yet. To add an animation replace one you don't need.
- The exporter needs the game's own skeleton as the **Source Skeleton**.
- Levels come with their placed meshes and terrain, and the actors of the `.lvlb` file.
- The scale is treated as Ghostbusters' (feet).
