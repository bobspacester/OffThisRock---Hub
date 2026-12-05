## CAD Export Standards

All engineering massing models in this folder are authored in Fusion 360 and exported under the following conventions for downstream 3D artists and renderers:

* **Units:** Metric (`[meters / millimeters]` — *verify scale on import; full-scale Starship height is ~90 m*).
* **Coordinate System & Origin:** **Z-Up** (native to both Fusion 360 and Blender). The base plane / landing footpads sit at `Z = 0`, centered on `X = 0, Y = 0`. All Starship vehicles remain strictly upright and vertical.
* **Primary Master Format (`.step` / `.zip`):** Exact mathematical B-rep geometry exported as STEP and compressed to `.zip` to stay within repository file-size limits.
* **Blender / Unreal Import Notes:** Blender does not natively import `.step` files. Use a CAD importer add-on (e.g., STEPper) or convert to mesh via FreeCAD so you retain full control over polygon density and topology. Companion `.obj` exports can be provided on request.
* **Model Hygiene:** Construction geometry and scratch bodies are stripped prior to export, and major sub-assemblies use descriptive component names rather than generic `Body` labels.