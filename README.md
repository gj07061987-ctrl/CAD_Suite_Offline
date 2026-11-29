# CAD Suite Offline v1
**Offline CAD Conversion, 2D Vectorization & 2D-to-3D Modeling Suite**

**Designed by George Joseph**

## 1. Product Overview

CAD Suite Offline v1 is a self-contained, browser-based CAD utility suite that combines three tools in a single HTML application:

1. **CAD Converter** – Import, inspect, measure, transform and convert supported 3D CAD and mesh formats.
2. **Vector Creator** – Convert raster images, SVG, PDF and DXF files into editable 2D vector geometry.
3. **Drawing to 3D** – Generate 3D models from 2D engineering drawings using extrusion, revolution or three-view reconstruction.

The application is designed to operate entirely offline in desktop Google Chrome or Microsoft Edge. All processing is performed locally in the browser without uploading files, installing software or requiring an internet connection.

## 2. System Requirements

- Desktop Google Chrome or Microsoft Edge (current version).
- No installation, administrator privileges or internet connection required.
- Recommended RAM: 8 GB or more for complex models and high-resolution vector tracing.
- The application is distributed as a single HTML file with embedded libraries and processing engines.

## 3. Application Modules

### Module 1 – CAD Converter

Import, visualize, measure, orient, scale and convert supported 3D CAD, mesh, visualization and point-cloud formats.

**Supported input formats include:**
STEP, STP, IGES, IGS, BREP, BRP, 3DM, JT, STL, 3MF, AMF, OBJ, PLY, OFF, GLB, glTF, FBX, DAE, 3DS, WRL, VRML, USDZ, IV, VTK, VTP, PCD, XYZ, PTS, ASC, CATIA V5 tessellated formats and FANUC ROBOGUIDE CSB.

**Supported output formats include:**
STEP AP214, DXF, STL, 3MF, AMF, OBJ, PLY, OFF, GLB, glTF, USDZ, VRML and XYZ.

**Features:**
- 3D model visualization.
- Bounding-box, triangle and body information.
- Distance measurement.
- Wireframe and body visualization.
- Standard orthographic and isometric views.
- Perspective and orthographic projection.
- 90-degree rotation around X, Y and Z axes.
- Up-axis conversion between Y-up and Z-up.
- Unit conversion and additional scaling.
- Model repositioning relative to the origin.
- Section-plane visualization.
- Bounding-box display.
- Screenshot export.
- Adjustable mesh tessellation quality.
- Batch conversion with ZIP output.

### Module 2 – Vector Creator

Convert images and 2D documents into editable vector geometry suitable for CAD applications, plotting, laser cutting and other vector-based workflows.

**Supported inputs:**
PNG, JPG, JPEG, GIF, BMP, WebP, AVIF, SVG, PDF and DXF.

**Supported outputs:**
DWG, DXF and PDF.

**Tracing modes:**
- Outline tracing for silhouettes, logos and filled shapes.
- Centerline tracing for technical drawings and line-based sketches.
- Edge tracing for photographs and shaded images.
- Colour-layer tracing for multi-colour artwork.

**Features:**
- Live vector preview.
- Adjustable threshold and inversion.
- Image sharpening.
- Noise reduction and smoothing.
- Curve smoothing.
- Geometry simplification.
- Small-fragment removal.
- Adjustable image-processing resolution.
- Layer management and visibility controls.
- Drawing-width scaling with unit selection.
- DXF version selection.
- PDF margin and outline-only options.
- Export to DWG, DXF and PDF.

### Module 3 – Drawing to 3D

Generate 3D models from supported 2D engineering drawings.

**Supported inputs:**
PDF (vector-based), DXF and DWG.

**3D reconstruction methods:**

- **Extrude:** Generate a solid by extending a closed 2D profile along a specified direction and thickness.
- **Revolve:** Generate rotational geometry by revolving a profile around a defined axis.
- **Three-view reconstruction:** Approximate a 3D model from front, top and side drawing views using silhouette-based reconstruction.

**Features:**
- Automatic drawing processing.
- PDF page selection.
- Drawing-unit and scale configuration.
- Two-point dimensional calibration.
- Layer visibility controls.
- Hidden-line and centerline filtering.
- Region selection.
- Profile detection.
- Join-tolerance adjustment.
- Chamfer and fillet options.
- Revolve-axis selection and sweep-angle configuration.
- First-angle and third-angle projection support.
- Automatic and manual view selection.
- Solid-region toggling.
- 3D model visualization.
- Model dimensions, volume and triangle statistics.
- Export to STL, OBJ, GLB and STEP.
- Render appearance controls and PNG image export.

## 4. Typical Workflows

| Workflow | Procedure |
|---|---|
| Image to CAD drawing | Load image → Trace → Set scale → Export DXF/DWG |
| Logo to laser-cut geometry | Load image → Outline → Smooth → Export DXF/PDF |
| PDF drawing to 3D model | Load PDF → Calibrate → Select profile → Extrude → Export STL |
| Shaft or turned component | Load DXF/DWG → Select revolve profile → Define axis → Export |
| Three-view drawing to 3D | Load drawing → Detect views → Configure projection → Reconstruct → Export |
| STEP to 3D-printing format | Load STEP → Set tessellation quality → Export STL/3MF |
| Mesh to STEP | Load mesh → Convert to STEP AP214 |
| Model inspection | Load model → Measure → Inspect bounding box and orientation |
| 3D model to other formats | Export from Drawing to 3D → Open in CAD Converter → Convert |
| DWG to vector geometry | Convert DWG to DXF in an external CAD program → Open in Vector Creator |

## 5. Offline Operation and Privacy

CAD Suite Offline v1 operates locally within the browser.

- No file uploads or cloud processing.
- No internet connection required during operation.
- No user accounts or registration.
- No installation or administrator permissions.
- No external server dependency during normal operation.

User files remain on the local computer during processing.

## 6. Technical Limitations

CAD Suite Offline v1 is intended for CAD inspection, format conversion, vectorization and rapid geometry generation. It is not a replacement for a full parametric CAD system.

- Imported CAD geometry may be converted into triangle meshes.
- STEP exports may contain faceted geometry rather than native analytical surfaces.
- Generated models do not contain parametric feature histories or design constraints.
- Vector tracing is an approximation of the source image.
- Three-view reconstruction is silhouette-based and may not reproduce internal geometry accurately.
- Large or complex files may exceed browser memory limits.
- Supported formats may have limitations regarding entities, textures, assemblies or metadata.
- Generated geometry should be verified in a professional CAD system before manufacturing or dimensional inspection.

## 7. Distribution

The application is distributed as a single offline HTML file:

**CAD_Suite_Offline_v1.html**

Users can launch the application by opening the file in Google Chrome or Microsoft Edge.

No installer or external software package is required.

## 8. Embedded Libraries

The application integrates embedded open-source components, including:

- three.js – 3D visualization.
- OpenCascade-based geometry processing – STEP/IGES-related functionality.
- manifold-3d – mesh processing and solid operations.
- LibreDWG – DWG reading functionality.
- PDF.js – PDF processing.

Each embedded component is subject to its respective license.

---

**CAD Suite Offline v1**  
*Three CAD tools. One offline application.*

Designed by George Joseph.
