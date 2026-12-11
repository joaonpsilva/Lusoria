LUSORIA — TABLETOP SIMULATOR MODELS

17 OBJ models converted from the individual STL files currently in latest/3d_print:
6 buildings, 3 meeples, 1 road segment, region markers 1–6, and 1 gold coin.
Every STL triangle and relative dimension is preserved; no simplification.
Original STL names are retained, including Castelo and Estabulo.

IMPORT
1. Download this folder, or download and extract Lusoria_tts_models.zip.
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
a 38 mm width is 1.496062992. The road arm spans 22.5 mm (0.885826772 units).
Keep the same object scale on every imported model to preserve their relative sizes.
If the existing board uses another scale, apply the same scale multiplier to all models.

CHECKS
All OBJs have triangular faces, explicit outward normals and a white-texture UV coordinate.
The saved OBJs were read back: closed edges, consistent winding, positive volume,
unchanged triangle connectivity and matching source geometry after the inverse transform.
All are below 25,000 vertices even when counting each triangle corner separately.
The CSV lists source Drive links, source modification times, sizes and checksums.
All 17 OBJs were also imported independently in Blender; dimensions and triangle counts match.
The files have not been tested inside the Tabletop Simulator application.

Official import reference:
https://kb.tabletopsimulator.com/custom-content/custom-model/
