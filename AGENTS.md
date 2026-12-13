# Design — notes for agents

Read `Studio-core/AGENTS.md` (handoff section first) and `Studio-core/README.md` (rules 1–23) before working here. Reply to the user in Arabic, briefly. Ask «أنفّذ أم لا؟» and wait for «نفّذ». Screenshot any UI change before merging; merge only on the user's word.

## Handoff (newest first)

### 2026-12-13: Design 1.2.0 (Claude, Design thread; PR 1, open, holds 1.0.0–1.1.0)
- «حفظ» / «فتح» (user): the work saves itself on the device (IndexedDB) as before; ≡ → «حفظ» (⌘S) writes a backup **`.design`** file, «فتح» (⌘O) reads one. «تصدير / استيراد» are gone. Files stay on the device (user: heavy files, no cloud).
- Saving: Chrome / Edge (File System Access) → first ⌘S asks where, later ⌘S writes over the same file (handle kept for the session only). iPad / iPhone → share sheet with the file named after the document («حفظ في الملفات»; same name in the same folder → iPadOS asks to replace). If the tap's permission runs out while the file is built, a toast offers «حفظ» to share it with a fresh tap. Elsewhere → download.
- Safari has no File System Access (checked 2026-12-13), so a web app cannot write over an opened file on iPad. The only way is a native wrapper (Capacitor: Mac + Xcode + Apple Developer account); the user chose the web way for now.
- Format: `FBSD` + byte 1 + uint32 length + gzipped JSON `{app, ver, doc, imgs:{id:{t,o,n}}}` + the images' raw bytes. Opening a file whose document id exists on the device: if the device copy is newer, the file opens as a separate document «— نسخة»; otherwise it replaces it. Old `.design.json` files still open. The file input has no `accept`, because iPadOS greys out unknown extensions.

### 2026-12-13: Design 1.1.0 (Claude, Design thread; PR 1, open, holds 1.0.0 too)
- Layers (user): one list for the whole document (`D.layers`, bottom first; `D.ly` active; `item.ly`). In the «صفحات» tab under the pages: eye (show / hide), name, item count, lock. Tap = active layer (new items go there; a hidden or locked active layer refuses new items with a toast). Right-click / long press: تسمية · للأعلى · للأسفل · حذف (deletes its items, undoable); double-click renames. «+» adds «طبقة». Item right-click: «نقل إلى طبقة». Hidden layers are not drawn, printed or snapped to; locked ones cannot be chosen. A third panel tab did not fit the 264 px header (tabs were cut), so the layers live in the «صفحات» tab.
- Toolbar (user, for Design and Sketch; Sketch is the account-B thread's): starts at the top, level with the panel (`#fTools{top:var(--sat)+var(--brh)}`), and runs down. If the user wants it for every canvas app, it becomes a core option of `.s-be` / `Studio.vbar`.
- Firebase (user: Design lives on Firebase, not GitHub Pages): `firebase.json` (site `fbs-design`) + `.github/workflows/deploy.yml` as in Studio-core (project `studio-apps-305ad`, secret `FIREBASE_SERVICE_ACCOUNT_STUDIO_APPS`; push to main = live, PR = 7-day preview). Core loaded from `https://fbs-core.web.app/1/…?v=1.21.0` (index.html and sw.js). Needs from the user: the site `fbs-design` in Firebase and the secret in this repo.

### 2026-12-13: Design 1.0.0, first version (Claude, Design thread; PR 1, open)
- Repo created 2026-12-13 (user approved). Hosting: **decision in progress.** The user asked to move to **Firebase Hosting with the repo private** (like Grade), and said Studio-core moves to Firebase too. Until the core's new URL is known, Design loads the core with the relative path `../Studio-core/1/…?v=1.21.0` (works on GitHub Pages, and on Firebase only if Design and the core share one site). When the Firebase site exists: add `firebase.json` + `.github/workflows/deploy.yml` as in the Marks repo (secret `FIREBASE_SERVICE_ACCOUNT`), point the three core URLs in `index.html` and `sw.js` at the core's address. Build must later live on the **same origin** as Design so Design can read its models from IndexedDB.
- Layout: drawing app. One panel on the start side, tabs «صفحات | خصائص», + (صفحة · مستند) and ≡ (طباعة PDF · تصدير · استيراد · الإعدادات). Toolbar vertical at the bottom end (`Studio.vbar`), as in Sketch: select | text, line, rectangle, ellipse, path | image, view | undo, redo | (panel), fit, hide panels. A second press on line / rectangle / ellipse / path opens colour + pen width (`Studio.toolPop`, ISO widths).
- Properties: nothing chosen → page (size, orientation, W/H), «إطار الطباعة» (switch), «النزف» (switch), «الشبكة» (switch: spacing + parts), «الالتقاط» (switch + checkboxes: grid, items, page edges). Items → position (X Y W H, rotation), align (2+ items), text, view, stroke (switch), fill (switch).
- Page edges: drag any edge of the page with the select tool (steps of the grid part, or 1 mm); dragging the left / top edge keeps the items where they are on the paper.
- No core change was needed. No open notes for Design in `notes.json`.

## Data format (IndexedDB `design-v1`, store `docs`, key = doc id)
```
doc  = {v:1, id, name, unit:'mm'|'cm'|'in', layers:[{id,n,show,lock}] (bottom first), ly (active layer), styles:[style], pages:[page], cur, t}
style= {id, n, font, size(pt), lead(pt), track(1/1000 em), wt, align:'start'|'center'|'end'|'justify', color}
page = {id, size:'A3'|…|'custom', w, h (mm), mg:{t,b,l,r}|null, bleed, grid:{on, main(mm), sub(parts)}, items:[item]}
item = {id, ly (layer id), type, x, y, w, h, rot(deg), st:{c, w(mm), d(0|1 dashed)}|null, fill|null}
  rect, ellipse, image (src = id in store `img`, a Blob), view (scale, cam:'persp'|'plan'|'elev', src:null — later {app:'Build', model, cam})
  line, path: pts:[[x,y]…] (+ closed for path), no x/y/w/h
  text: paras:[{t, s:style id, o:{overrides}}], dir:'auto'|'rtl'|'ltr'
```
All lengths in mm. Rendering: `#world` is scaled (1 mm = `Q` = 10 layer px); each item is its own element in paint order (text = HTML, the rest SVG). Export file: `{app:'Design', ver, doc, imgs:{id:dataURL}}`.

## Next (planned)
- next: master pages, image crop, text frames linked across pages, editing a style's definition.
- 1.2: live views from Build (same origin, read the model from IndexedDB, camera + scale, update with the model).
