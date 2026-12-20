## BloodRayne
- A skinned model has **one material**.
- Animations are inside the skeleton (`.SKB`) so export the skeleton to change them. There are no `.ANI` files.
- Skeletons don't store which bones mirror each other.
- Rayne already uses all **105 bones** the game has room for so she can't get new ones unless you remove others.

## BloodRayne 2
- Models, skeletons, animations (`.ANI`) and textures import and export.
- Watch the batch limit in [[Game Limitations]]. The exporter handles it but very dense models still cost performance.
- Pieces named `..._cap_...` are stump caps: They show once the part they're named after is cut off.

## Levels
`.BST` levels import with their materials and baked vertex colors. They can't be exported.
