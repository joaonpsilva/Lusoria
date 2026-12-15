LUSÓRIA — TABLETOP SIMULATOR BOX
Artwork: the 10 original sRGB faces in Drive/latest/Lusoria-Caixa-Faces.

QUICKEST IMPORT: CLOSED BOX
1. Extract this ZIP into a permanent local folder.
2. In Tabletop Simulator: Objects > Components > Custom > Model.
   (The 2.0 beta may call this Custom Object.) Place the placeholder.
3. Model/Mesh: choose Lusoria_Box_Closed.obj.
4. Diffuse/Image: choose Lusoria_Box_Texture.jpg.
5. Leave Normal/Bump and Collider empty. Non-Convex: OFF.
6. Type: Generic for a decorative box, or Bag to store pieces.
7. Material: Cardboard. Tint: white. Use a low specular intensity.
8. Choose Cloud when prompted to upload the files, so other players can
   see the model and texture. A private Google Drive viewer URL is not
   a directly usable TTS asset URL.
9. Import, adjust the size if necessary, then save the object/game.

OPEN BASE + REMOVABLE LID
Import two separate Custom Models using this table:

Part | Model/Mesh | Diffuse/Image | Collider
Base | Lusoria_Box_Base.obj | Lusoria_Box_Texture.jpg | Lusoria_Box_Base_Collider.obj
Lid  | Lusoria_Box_Lid.obj  | Lusoria_Box_Texture.jpg | Lusoria_Box_Lid_Collider.obj

For both: Material Cardboard, tint white, Non-Convex OFF.
The colliders consist of five separate convex panels, preserving the
hollow interior while allowing each model to move.
Use Generic for the lid. Set the base to Bag for TTS storage, or Generic
for a physical tray with visible contents.

IMPORTANT: TTS Bag storage makes stored objects disappear into its inventory.
It does not visibly arrange components inside the box. Bag mode also does
not depend on the lid: moving the lid does not enable/disable storage.
The lid is a separate movable object; there is no opening animation or script.

DIMENSIONS / ASSEMBLY
Base: 299 x 299 x 72 mm. Lid: 304 x 304 x 72 mm.
Y is vertical; origins are centred. 1 model unit = 25.4 mm (one inch).
The scale is based on the physical box dimensions. Resize both pieces
uniformly by the same amount to suit your table; do not scale axes separately.
To assemble: give both models the same X/Z position and rotation.
The lid centre sits 1.8 mm (=0.07087 model units at scale 1) above the base
centre. In the closed position, its lower rim is slightly above the base floor.
The lid overlaps most of the base walls as a real full-depth lid does.
The closed model is a simplified solid alternative with a 72 mm height.

FILES
3 triangulated display meshes, 2 compound collision meshes, one 4096 px
RGB texture atlas, a shared MTL for ordinary 3D viewers, a preview image,
and this guide. TTS uses the Diffuse/Image field rather than the MTL file.
Lusoria_Box_Preview.blend is an optional Blender scene with the texture packed.

VALIDATION
Mesh normals, UV bounds, triangle counts, dimensional clearance checked.
Preview rendered from the actual mesh and texture. TTS itself has not been
run here, so import/physics need a final check inside your game.
