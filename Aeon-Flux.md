# The Original Xbox version, PlayStation 2 is unsupported.
- Models, skeletons, animations and textures import and export.
- Textures use the Xbox's swizzled palette formats; The importer and exporter convert them.
- Static models need a collision tree which the exporter builds from the meshes in the `<model>_collision` collection.
- 38 early animations (version 2) import and export in the later version the game normally uses.
- Levels import only. Lightmaps aren't loaded; The baked vertex colors are.
