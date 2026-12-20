LUSORIA — TABLETOP SIMULATOR MODELS

18 OBJ files, including legacy assets for existing tables.

UPDATED MODELS
01-Base.obj     Four identical entrances. The 35 x 35 mm body has four 5 mm roads.
04-Castelo.obj  Torre. The old filename keeps existing mesh URLs valid.
11-Estrada.obj  Flat ends. Two 22.5 mm segments span a 45 mm tile.
15-Aldeia.obj   Detailed print model, 18 mm diameter and 13.057 mm high.
                Center the disc where the corners of four tiles meet.

Base and Torre each measure 45 x 45 mm including their four built-in roads.
The tower is 8% narrower and retains its original height and terrace width.
The Base uses the same FreeCAD solid as the print STL. Its curved surfaces
were tessellated for TTS (0.048 mm linear deflection, 0.36 rad angular
deflection). The manifest marks geometry_preserved as False for this asset
because the triangle list differs from the print STL. Torre and Estrada
retain their original STL triangles. Estabulo and Mercado are legacy files.

IMPORT
1. Download the chosen OBJ files and white.png from this folder.
2. In TTS: Objects > Components > Custom > Model (Custom Model).
3. Model/Mesh: choose the appropriate .obj file.
4. Diffuse/Image: choose the supplied white.png. Use Color Tint to select a player colour.
5. Type: Figurine for meeples; Generic for buildings, roads and region markers; Coin for gold.
6. Leave Collider blank to use the automatic box collider. Leave Non-Convex off.
7. When prompted, use Cloud for models and white.png to make them available to other players.
   A Google Drive preview URL is not a direct model URL; download the files before importing.

SCALE AND ORIENTATION
The models use Y as the vertical axis and are centered on their bounding boxes.
Meeples are upright. Dimensions are converted from millimetres by dividing by 25.4,
matching the previous TTS exports. A 45 mm tile is 1.771653543 of these model units;
a road segment spans 22.5 mm (0.885826772 units).
Keep the same object scale on every imported model to preserve their relative sizes.
If the existing board uses another scale, apply the same scale multiplier to all models.

CHECKS
All OBJs have triangular faces, explicit outward normals and a white-texture UV coordinate.
The saved OBJs were read back: closed edges, consistent winding, positive volume,
matching dimensions and triangle connectivity against each export mesh.
All are below 25,000 vertices even when counting each triangle corner separately.
The CSV lists source Drive links, source modification times, sizes and checksums.
The updated OBJs were imported in Blender. Dimensions and triangle counts match.
The files have not been tested inside the Tabletop Simulator application.

Official import reference:
https://kb.tabletopsimulator.com/custom-content/custom-model/
