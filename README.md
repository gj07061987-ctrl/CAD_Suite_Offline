CAD Suite Offline v1

CAD Converter · Vector Creator · Drawing to 3D

Three CAD tools in one self-contained HTML file. Runs 100 % offline in Chrome or Edge — no installation, no internet, no uploads.

Designed by George Joseph

Contents
Overview
Requirements
Getting started
Tab 1 – CAD Converter
Tab 2 – Vector Creator
Tab 3 – Drawing to 3D
Typical workflows
Troubleshooting
Limitations
Credits and licences
Overview
Tab	Purpose
CAD Converter	View, measure, section and convert 3D models between 24 input and 15 output format families (STEP, IGES, BREP, STL, OBJ, 3MF, GLB, FBX, DAE, DXF and more).
Vector Creator	Turn images (PNG, JPG, …), SVG, PDF and DXF into clean 2D vector drawings. Exports DWG, DXF and PDF.
Drawing to 3D	Build a 3D solid from a 2D PDF, DXF or DWG drawing (extrude, revolve, or from three views). Exports STL, OBJ, GLB and STEP.

All processing happens locally in your browser. Your files are never uploaded.

Requirements
A current desktop Google Chrome or Microsoft Edge (the suite uses DecompressionStream and blob URLs, which older or other browsers may lack).
No installer, plug-in, internet connection or administrator rights. The STEP/IGES geometry engine and DWG reader are embedded.
Recommended: 8 GB RAM or more for large models and 3200 px image traces.
Getting started
Copy CAD_Suite_Offline_v1.html anywhere (desktop, USB stick, network share).
Double-click it, or right-click → Open with → Chrome / Edge.
Pick a tab at the top. Each tool is decoded the first time you open its tab (a few seconds); after that, switching is instant and each tab keeps its state.

Window controls

Control	Function
Tab buttons	Switch between CAD Converter, Vector Creator and Drawing to 3D.
Open in new window	Opens the current tool in its own browser window (handy for a second monitor).
Reload tool	Restarts the current tool and clears its loaded file and settings. Other tabs are unaffected.

Tip: Try the files in the samples folder: bracket_3views.dxf, bracket_3views.pdf and plate_extrude.dxf.

Tabs do not share files automatically — download a result from one tab and open it in another.

Tab 1 – CAD Converter
Basic workflow
Load a file: drag it into the viewer or use the open-file button. Multiple files can be loaded at once.
Inspect it in the 3D viewer. Model info shows bounding box, triangles, bodies and units.
Choose the output format, source/output units, and optional up-axis, placement and scale.
For STEP/IGES/BREP input, choose a mesh quality (coarse, normal, fine, ultra) before loading or re-loading.
Type an output name and click Convert & download, or Convert ALL → ZIP to batch-convert every loaded file.
Viewer tools and shortcuts
Tool	Key	Description
Fit	F	Zoom to the whole model
Wireframe	W	Toggle wireframe
Bodies	C	Colour each body differently
Rotate X / Y / Z		Rotate in 90° steps (affects the exported result)
Reset		Undo rotations
Up axis		Declare which axis is up in the source file
Perspective / Ortho	P	Switch camera projection
Standard views	0–6	Isometric, front, back, left, right, top, bottom
Measure	M	Click two points to get the distance (in output unit)
Section	S	Cut the model with a plane (axis, position, flip side)
Box	B	Show bounding box
Grid	G	Show / hide ground grid
Background		Change viewer background colour
Screenshot		Save the current view as PNG

Mouse: left-drag rotates, right-drag (or Shift + drag) pans, wheel zooms.

Conversion settings
Setting	Meaning
Source unit	Unit the file was authored in (mm, cm, m, in, ft, µm). STL and OBJ store no units, so set this yourself.
Output unit	Unit of the exported file; geometry is scaled automatically.
Up axis	Keep, convert Y-up → Z-up, or Z-up → Y-up.
Placement	Keep original position, move bounding-box centre to origin, or move bounding-box minimum corner to origin.
Extra scale	Additional uniform factor applied after unit conversion.
Mesh quality	Tessellation density for STEP / IGES / BREP. Higher = smoother curves, larger files, slower loads.
Supported formats

Input

Group	Formats
CAD exchange	STEP / STP / P21, IGES / IGS, BREP / BRP
CAD native (open)	3DM (Rhino), JT
Drafting	DXF (ASCII)
Mesh and 3D printing	STL (binary / ASCII), 3MF, AMF, OBJ, PLY, OFF
Visualisation / DCC	GLB / glTF, FBX (binary 7.0+ and ASCII), DAE (Collada), 3DS, WRL / VRML, USDZ, IV (Open Inventor 2.1)
Simulation / point clouds	VTK / VTP, PCD, XYZ / PTS / ASC
Proprietary	CATIA V5 (CATPart, CGR, CATProduct – tessellated bodies), FANUC ROBOGUIDE CSB

Output

Format	Notes
STEP AP214	Planar faceted B-rep. Watertight meshes become MANIFOLD_SOLID_BREP; others become an OPEN_SHELL surface model.
DXF (R12)	3DFACE and LINE entities, one layer per body.
STL (binary / ASCII)	Geometry only; no units, colours or assemblies.
3MF, AMF	Mesh with units; suitable for 3D-printing slicers.
OBJ + MTL	Delivered as a ZIP containing both files.
PLY (binary / ASCII), OFF	Single merged mesh.
GLB, glTF (embedded)	Metres, Y-up.
USDZ	Metres, Y-up.
VRML 2.0	Text scene.
XYZ	Point list (vertices only).
Tips
Parts that look inside-out or tiny usually have the wrong source unit or up axis.
For smooth cylinders from STEP use fine or ultra; use coarse for huge assemblies.
Tell CAD users that STEP output is faceted before handing it over (see Limitations).
Tab 2 – Vector Creator
Basic workflow
Load an image, SVG, PDF or DXF: drag and drop, use the file button, paste from the clipboard (Ctrl + V), or click Try sample.
Choose a tracing method and tune the options. The result updates live next to the original.
Set the output width and unit (height follows aspect ratio).
Click DWG, DXF or PDF, or Download all three.
Accepted inputs
Type	Details
Raster images	PNG, JPG, GIF, BMP, WebP, AVIF
SVG	Paths, shapes and polylines are converted directly (no tracing).
PDF	Choose the page. Vector content is extracted directly. Enable Trace as image for scanned or text-only PDFs. Ignore white fills / page background removes background rectangles.
DXF	Lines, arcs, circles, polylines and similar entities are re-exported. Unsupported entities are skipped and listed in a note.
Tracing methods
Method	Best for
Outline	Solid black-on-white shapes, logos, silhouettes, stamps (filled outlines).
Centerline	Line drawings, sketches, schematics, scanned drawings (single lines instead of double outlines).
Edges	Photographs and shaded images – traces contours. Edge-strength slider controls sensitivity.
Colour layers	Multi-colour artwork. 2–16 colours, each becomes its own layer; option to skip background colour.
Tracing options
Option	Effect
Threshold (Auto / Invert)	Black/white cut-off. Auto uses Otsu's method. Invert for light lines on dark backgrounds.
Sharpen	Keeps corners crisp instead of rounding them.
Smooth curves	Fits tangent-continuous curves to curved runs for very clean output.
Smoothing (0–4)	Removes pixel noise before tracing. Higher values lose fine detail.
Simplify	Reduces point count. Higher = lighter files, looser fit.
Ignore specks	Discards shapes smaller than the chosen size.
Layer colour	Colour assigned to the output layer (single-colour modes).
Max work size	800, 1200, 1600, 2400 or 3200 px. Larger is sharper but slower and uses more memory.
View modes

Side by side, vector only, original only, and overlay (vector drawn over the original to check fit). Mouse wheel zooms, drag pans, Fit resets. The Layers panel toggles layers; only enabled layers are exported.

Output options
Option	Meaning
Width and unit	Real-world size of the drawing: mm, cm, m or inch.
DXF version	R12 (AC1009): maximum compatibility, uses POLYLINE. R2000 (AC1015): uses LWPOLYLINE, smaller files.
DWG	Binary AutoCAD R2000 (AC1015) written by the built-in JavaScript writer.
PDF margin	White border around the drawing on the PDF page.
PDF outlines only	Strokes only (no fills) – good for plotting and laser cutting.
Tips
Start with the highest-quality source you have; output sharpness follows source resolution.
Technical drawing scan: Centerline, Sharpen on, Smoothing 1–2.
Logo: Outline with Smooth curves on and work size 2400–3200.
If the drawing opens at the wrong size in CAD, check width / unit before exporting.
Tab 3 – Drawing to 3D

(Drawing2Model — 2D drawing to 3D solid)

Workflow

1. Open drawing – PDF (vector PDFs only; pick the page), DXF (lines, arcs, circles, ellipses, polylines, splines, blocks) or DWG (read by the bundled LibreDWG engine). The 3D model is built automatically after loading.

2. Units and scale

One drawing unit = 1 mm by default; change it if needed.
Drawing scale 1:n for scaled drawings (e.g. 1:2).
Calibrate from 2 points: click two points and enter their true distance – especially useful for PDFs.

3. Layers and line styles – switch layers on/off (All / None). Ignore dashed lines removes hidden-line and centre-line linetypes that confuse profile detection.

4. Conversion

Mode	How it works
Extrude	Pushes the 2D outline straight up by the thickness. Use Select region or Whole drawing.
Revolve	Spins a half-profile around a centre line (turned parts, shafts, bottles). Detect centre line, Pick on drawing or Region edge; set axis (vertical / horizontal), sweep angle (1–360°) and smoothness (Draft to Ultra).
3 views	Builds the part from front, top and side views (visual hull). Choose first- or third-angle projection, click Auto-detect views (or draw each manually), and mirror side/top views if needed. Read dashed lines (experimental) carves blind holes and pockets.

Options for all modes:

Edges: as drawn, Chamfer or Fillet with a size (profile corners, top/bottom edges, inner corners).
Closed areas: inner loops are holes (default) or Fill everything (silhouette).
Keep main outline only: discards dimensions, arrows and notes.
Join tolerance: gap size still treated as a closed joint.
Click a shaded area in the 2D view to toggle it solid or empty.
2D view: drag = pan, wheel = zoom, double-click = fit.

5. 3D model – Build 3D creates the model (leave Auto update on to rebuild after every change). Export as STL, OBJ, GLB or STEP. The panel shows size, volume, triangle count and geometry-kernel status (manifold-3d).

Export axes and units: X = width, Y = depth, Z = height. STL and OBJ are in mm, Z-up. GLB is in metres, Y-up.

6. Render look – 12 colour swatches or custom hex colour; finishes (car paint, satin, matte, brushed metal, ghost); toggles for edge lines, wireframe, grid, floor shadow and turntable rotation. Save render as PNG stores the current picture.

Tips
Clean, closed profiles give the best result. Remove title blocks by selecting a region.
Chamfer / fillet size must be smaller than half of the thinnest wall.
If a DWG does not load, save it as DXF and open that.
Check the first dimension of the result against the drawing (stats panel) and recalibrate if wrong.
Typical workflows
Goal	Steps
Photo / scan → CAD drawing	Vector Creator → load image → Centerline or Outline → set width in mm → DWG or DXF
Logo → laser-cut file	Vector Creator → Outline, Smooth curves on → DXF (R12) or PDF with outlines only
PDF drawing → 3D-printable part	Drawing to 3D → open PDF → calibrate scale → select region → Extrude → export STL
Turned-part drawing → solid	Drawing to 3D → open DXF/DWG → Revolve → Detect centre line → export STEP
Three-view drawing → 3D	Drawing to 3D → 3 views → choose projection → Auto-detect views → export STL / STEP
STEP → STL / 3MF for printing	CAD Converter → load STEP → set mesh quality → choose STL or 3MF → Convert
Any mesh → STEP for a CAD program	CAD Converter → load mesh → STEP AP214 → Convert (result is faceted)
Check a 3D model's size	CAD Converter → load → Measure tool and Model info
Drawing to 3D result → other format	Export STL / OBJ / GLB from Drawing to 3D, then open in CAD Converter for 3MF, PLY, USDZ, etc.
DWG → vector tools	Binary DWG can't be read by Vector Creator or CAD Converter. Open it in Drawing to 3D, or save as DXF in your CAD application first.
Troubleshooting
Problem	Solution
Tab blank or error on first open	Use current Chrome or Edge. Press Reload tool. Save the file to disk rather than opening from a restricted web location.
Page slow to open	The file is ~14 MB and each tool is decoded on first use. This is normal.
Model appears tiny or huge	Set the correct source unit (STL, OBJ etc. carry no units).
Model lies on its side	Use the up-axis option (Y→Z or Z→Y) or rotate X / Y / Z.
Curved STEP surfaces look faceted	Raise mesh quality to fine or ultra and reload.
File fails to open ("unsupported", "no geometry")	Check the format list. Native SolidWorks, NX, Creo, Inventor, Parasolid and ACIS files must be exported as STEP from their own software first.
Browser tab crashes on a very large file	Reduce STEP mesh quality, close other tabs, convert in parts, or use a 64-bit browser with more RAM.
Vector Creator: DWG not accepted as input	Save as DXF in your CAD program (or with the free ODA File Converter).
Vector Creator: trace too noisy	Increase Smoothing, Ignore specks and Simplify, or adjust the threshold.
Vector Creator: lines doubled	Use Centerline instead of Outline.
Vector Creator: text missing from SVG	SVG <text> is skipped. Convert text to paths in an SVG editor first.
Vector Creator: PDF gives nothing	The PDF probably holds only text or a scan. Enable Trace as image.
Drawing to 3D: nothing is built	Profile not closed. Increase Join tolerance, turn on Keep main outline only, or select a region.
Drawing to 3D: wrong size	Check unit and drawing scale, or use Calibrate from 2 points.
Drawing to 3D: fillet / chamfer fails	Reduce the size below half of the thinnest wall.
Drawing to 3D: 3-view model not exact	Mirror side/top view, switch first/third angle, or use Extrude/Revolve instead.
Limitations

CAD Suite is a convenience tool for viewing, converting and quick modelling. It is not a replacement for a full CAD system. Always check dimensions in the receiving program.

Suite-wide
Browser: current Chrome and Edge only; others may fail due to the compression API and memory limits.
Memory: everything runs in one browser tab. Very large files (hundreds of MB, millions of triangles) can freeze or crash it. All three tools share the same memory budget.
File size / load time: the single file is ~14 MB; each tool is decompressed on first use.
No file hand-over between tabs: download from one tab, then open in another.
No session saving: closing or reloading the page (or Reload tool) discards loaded files and settings.
No updates, no cloud: fully offline — no auto-update, sharing or licence service.
Geometry only: no PMI, GD&T, dimensions, annotations, material libraries, feature trees or constraints.
Accuracy: conversions pass through floating-point meshes; tolerances are approximate and not certified for manufacturing or inspection.
CAD Converter
Mesh-based: every input becomes a triangle mesh. STEP, IGES and BREP are tessellated on import, so curved surfaces (NURBS, cylinders, spheres) become flat triangles. Exports are not parametric and have no feature history.
STEP output: planar faceted B-rep (AP214) — no true cylinders, cones or NURBS. Only watertight meshes become solids; open or non-manifold meshes become an OPEN_SHELL surface model. Large triangle counts produce large STEP files. Colours, product structure and names are not guaranteed to be kept.
Cannot be read: DWG, SolidWorks (SLDPRT / SLDASM), Siemens NX (PRT), Creo / Pro-E, Inventor (IPT / IAM), Solid Edge, Parasolid (X_T / X_B), ACIS (SAT / SAB). Export STEP from the original software (or DXF for DWG drawings).
CATIA V5: tessellated bodies only; exact B-rep is not available.
JT: big-endian files not supported; tessellated LOD data is read.
FANUC CSB: geometry only.
Format	Limitation
STL	No units, colours or assembly structure.
OBJ	No units. Materials exported as separate MTL (ZIP output).
PLY, OFF, XYZ	All bodies merged into one object. XYZ keeps vertices only.
GLB / glTF / USDZ	Always metres and Y-up (converted for you).
USDZ input	ASCII USD only; Crate-encoded (.usdc / binary .usd) not supported.
FBX	Layered/PSD textures skipped. Animation, skinning and rigs not exported.
DXF input	ASCII only. A 2D drawing loads as lines, not a solid.
DXF output	R12 3DFACE / LINE only — no solids, surfaces or true arcs.
3DM (Rhino)	Not every object type is converted; embedded textures ignored.
Point clouds (PCD, XYZ, PTS)	Shown as points; cannot be meshed into surfaces.

Viewer: measurements are taken on the mesh (not exact for curved features). The section tool is a visual cut only — no cross-section drawing or capped cut. No texture-mapping editor, assembly tree or material editing.

Vector Creator
Raster tracing is an approximation; blurry, low-resolution or heavily compressed images give wobbly lines.
Images are analysed at a maximum of 3200 px on the long side.
Photographs cannot be turned into meaningful engineering drawings (Edges mode gives contours only).
Text: raster text is traced as shapes; SVG <text> is skipped; PDF text is not vectorised unless Trace as image is used.
DXF input: unsupported entities are skipped (and reported). Splines are approximated by their control polygon; blocks, hatches and dimensions are not fully reproduced.
DWG input is not supported (use DXF, or the Drawing to 3D tab).
DWG output is AutoCAD R2000 (AC1015) with LINE and LWPOLYLINE entities on named layers, written by a built-in writer and tested only to the extent possible without AutoCAD. If a CAD program reports an error, use DXF instead.
Output content: geometry only — no dimensions, text, hatches, line types, blocks or line weights. Colours are reduced to the nearest AutoCAD colour index.
PDF output: a single page sized to the drawing plus margin; no multi-page or paper-size layout.
Scale: sized by the width you enter; not calibrated to original dimensions unless you know them.
Curves are exported as many short straight segments, not true arcs or splines.
Colour layers: max 16 colours; gradients and anti-aliasing can cause stray fragments.
Drawing to 3D
Not parametric: plain solid mesh without feature history, dimensions or constraints. STEP export is planar-faceted.
PDF input: vector PDFs only. For scans, trace them in Vector Creator, export DXF, then open the DXF here. Text is not converted.
DWG input relies on LibreDWG; some versions or entity types may fail or be skipped — save as DXF in that case.
DXF input: lines, arcs, circles, ellipses, polylines, splines and blocks. Hatches, text, dimensions and 3D entities are ignored.
Closed, clean profiles are required. Gaps, overlapping duplicates or open outlines produce missing or wrong geometry.
Extrude makes a constant-thickness prism; stepped heights need several builds.
Revolve needs a correct centre line, with the profile on one side of it.
3 views uses a visual hull (intersection of three silhouettes): it cannot represent internal features, undercuts or pockets not visible in the silhouettes, and may add extra material. Dashed-line reading is experimental. Views must use the correct projection (first / third angle).
Chamfer / fillet sizes must stay below half of the thinnest wall.
Heavy drawings (e.g. a DWG with over 10,000 curves) work but are slower.
Wrong units give wrongly sized models (default 1 drawing unit = 1 mm).
Render look is for presentation only and is not saved in STL/OBJ/STEP exports.
Not included
No CAM / toolpath generation, nesting, G-code, FEA or photo-quality rendering.
No drawing editing (draw, trim, dimension) and no 3D modelling operations beyond the conversions described.
No batch automation or command line (apart from Convert ALL → ZIP in the converter).
No installer, user accounts or licence management.
Credits and licences

CAD Suite Offline v1 — Designed by George Joseph.

It bundles open-source components, all embedded for offline use, under their respective licences, including:

three.js
OpenCascade-based STEP/IGES reading
manifold-3d
LibreDWG
pdf.js
