# Design

Studio's page-layout app (InDesign / LayOut spirit, mouse first). Part of the Studio apps; built on [Studio Core](https://github.com/fahedbaker-design/Studio-core) 1.45.0. Read `Studio-core/AGENTS.md` and `Studio-core/README.md` first, then `AGENTS.md` here.

## What it does (1.6.4)
- **Documents and pages:** several documents on the device; each has pages with a size (A0–A5, Letter, Tabloid or custom), portrait or landscape, resized by dragging the page edges, a print frame (margins) and bleed.
- **Grid per page:** main spacing + parts (subdivisions). Small numbers outside the page's top and start edges in the document unit (mm, cm, in), the chosen range in blue and a size pill under it (tap to type W × H).
- **Precise drawing:** line, rectangle, ellipse, path; X, Y, W, H and rotation fields (arithmetic allowed: `297/2`); snapping to the grid, page edges and print frame, and other items' corners, centres and end points; Shift for 45° / square / circle / straight moves; arrow keys nudge by the grid step; ⌥-drag copies.
- **Fill and stroke in Properties** (tools carry no colours): one row each; the pop-up gives colour or gradient (linear / radial, stops with opacity), and the gradient's direction is a handle on the shape; stroke width, solid / dashed / dotted, caps and corners; blur (normal or lens).
- **Bézier paths:** click for a sharp point, drag for a smooth one; edit handles, double-click a point to switch smooth / sharp, double-click the path to add a point, ⌫ deletes one.
- **Line types and marks:** solid, dashed, dotted, centre, hidden, with a pattern scale apart from the width; start and end marks (closed or open arrow, dot, circle, tick) with their own size.
- **Annotation:** dimensions (horizontal, vertical, aligned, angle, radius, diameter) at the scale of the Build view under them; callouts (leader + text).
- **Text:** frames with paragraphs; per paragraph: style, font, size (pt), leading, tracking, weight, colour, alignment; frame direction auto / Arabic / English; named paragraph styles saved in the document. A red square marks text that overflows its frame.
- **Images**, and **view frames** (placeholder for views of a Build model: camera + scale).
- **Layers** for the whole document: show / hide, lock, order, rename, move items between layers; a core search field (`Studio.srch`/`find`/`hl`, rule 66) filters the layer list. Every delete (document, page, layer, items) asks with `Studio.confirm` (1.6.4).
- «ترتيب»: align (one item to the page), distribute, equal gaps, flip, front / back. Rotate by dragging just outside a corner (Shift: 15°); ratio lock beside W / H.
- **View:** zoom control (− 100% +) at the bottom corner; wheel pans, ⌘ / Ctrl + wheel or pinch zooms, Space or middle / right drag pans; fingers move the view, a tap chooses, a long press opens the menu. Workspace «مصمم | معماري» in Settings (Architect turns off single-letter tool keys).
- Undo / redo (also two / three finger tap), copy / paste / duplicate; «حفظ» (⌘S) writes a backup `.design` file (compressed, images inside) and «فتح» (⌘O) opens one; the work also saves itself on the device; print to PDF at the real page size.

## Files
- `index.html` — the whole app.
- `sw.js` — offline cache (bump `V` with `APP_VER`).
- `firebase.json`, `.github/workflows/deploy.yml` — Firebase Hosting, site `fbs-design` (push to main = live). Studio Core comes from `https://fbs-core.web.app/1/`.
- `manifest.webmanifest`, icons — the letter **D** from `Studio-core/1/brand/letters/`.

## Data
IndexedDB `design-v1` (`docs`, `img`), preferences in localStorage `design-ui`. Nothing is sent anywhere. Format in `AGENTS.md`.
