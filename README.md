# STL → SVG · Face Exporter

Select a face of an STL model in your browser and export it as a clean, dimensioned **SVG** or **DXF** — ready for laser cutting, CNC, CAD, or documentation.

**[▶ Live demo](https://jfearnside.github.io/stl-to-svg/)**

It's a single self-contained HTML file. No build step, no install, nothing uploaded — your STL never leaves your machine. Just open the page (or the [live demo](https://jfearnside.github.io/stl-to-svg/)) and drop in a file.

---

## What it does

An STL is just a soup of triangles, so "a face" is interpreted as a **coplanar region**: click one triangle and the whole flat surface is detected automatically, its outline traced, and projected onto its plane as 2D vector geometry.

### Features

- **Click to select a face** — the entire coplanar surface is flood-filled automatically; an adjustable *Face angle* tolerance controls how aggressively near-coplanar triangles merge.
- **Shift-click for multiple faces** — add as many as you like; shift-click a selected face again to remove it.
  - Faces on the **same plane** keep their true relative positions.
  - Faces on **different planes** are packed side-by-side in the export (nesting-style).
- **True circles & arcs** — round holes export as real `<circle>` / arc geometry instead of many-sided polygons, and fillets are fit as genuine arcs. Smaller files, accurate curves, better toolpaths.
- **Whole-model silhouette projection** — project the entire part from Top / Bottom / Front / Back / Left / Right to get its full footprint, holes included (works on curved parts a single flat face can't capture).
- **Live export preview** — see exactly what the SVG will look like as you select.
- **Dimension overlay** — edge lengths, hole diameters (⌀), and arc radii (R) drawn right on the 3D model.
- **SVG and DXF export** — DXF is written as AutoCAD R12 with real `LINE` / `CIRCLE` / `ARC` entities and unit metadata.
- **Units** — declare the STL's *source* units (mm / cm / inch) and pick the *output* units independently.
- **Copy to clipboard**, **face-on camera snap**, and a demo part so you can try it instantly.

---

## Usage

1. Open the [live demo](https://jfearnside.github.io/stl-to-svg/), or download `index.html` and open it in any modern browser.
2. **Drop an STL** onto the window (or use *Open STL*, or *Load demo part*).
3. **Click a flat face** to select it. Shift-click to add more faces.
4. Check the **live preview**, set your **units** and **format**, then **Export** (or **Copy**).

### Tips

| Action | How |
| --- | --- |
| Orbit / zoom / pan | Left-drag / scroll / right-drag |
| Add a face to the selection | **Shift-click** |
| Remove a face | **Shift-click** it again |
| Look straight at the selected face | **⟂ Look at face** |
| Export / Copy / Clear | `E` / `C` / `Esc` |
| Whole-part outline | Use the **Project whole model** buttons |

### The "Face angle" slider

When you click a face, the tool flood-fills outward from that triangle to its
neighbours to find the whole flat surface. A neighbouring triangle is accepted
only if **its normal points within `Face angle` degrees of the clicked
triangle's normal**. The slider sets that tolerance.

- **Low (default 1°)** — strict; only truly co-planar triangles. Keeps the
  selection from bleeding onto an adjacent angled face. Best for clean flat
  faces.
- **Higher (10–30°)** — forgiving; tolerates the small normal "wobble" some
  STL exporters introduce on flat faces, or lets you deliberately grab a face
  *plus* a shallow chamfer beside it.

In short: leave it at 1° for clean CAD exports; nudge it up only if a flat face
on a rough mesh won't fully select in one click.

> **Note:** there is a second, fixed check the slider does *not* control — every
> triangle in a face must also lie on the clicked triangle's **plane**. So even
> at 45° the slider won't select a *curved* surface (like the side of a
> cylinder) as a single face; those triangles leave the plane and are rejected,
> since a curved surface wouldn't flatten cleanly to SVG. For curved parts, use
> the **whole-model silhouette projection** instead.

---

## How it works

1. **Weld** — STL stores each triangle's vertices separately, so vertices are welded by position to recover adjacency.
2. **Flood fill** — from the clicked triangle, walk across shared edges to every connected coplanar triangle.
3. **Trace** — boundary edges (used by exactly one triangle in the region) are chained into closed loops, then projected onto the face's plane.
4. **Fit** — collinear runs collapse to lines, full loops are recognised as circles (least-squares fit), and remaining curves are fit as arcs.
5. **Export** — loops become an SVG path (even-odd fill cuts holes) or DXF entities. Whole-model projections render an orthographic mask and trace its contour with marching squares.

Rendering and STL parsing use [three.js](https://threejs.org/) loaded from a CDN.

---

## Running locally

No build needed — open `index.html` directly. If your browser blocks ES-module imports from `file://`, serve the folder over HTTP:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/
```

---

## License

[MIT](LICENSE)
