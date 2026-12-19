# Design — notes for agents

Read `Studio-core/AGENTS.md` (handoff section first) and `Studio-core/README.md` (rules 1–23) before working here. Reply to the user in Arabic, briefly. Ask «أنفّذ أم لا؟» and wait for «نفّذ». Screenshot any UI change before merging; merge only on the user's word.

## Handoff (newest first)

### 2026-12-19: Design 1.6.4 (assistant C, queue C7; core 1.45.0; PR only, not merged)
- Alignment only (rules 19, 64–66): core 1.37.0 → 1.45.0 in `index.html` + `sw.js` (layer search and text/icon roles need 1.42+; no API Design uses changed breaking between 1.37 and 1.45 — verified against the core changelog and locally). `APP_VER` and the `sw.js` cache name raised together to 1.6.4.
- Menus counted on main: no native `<select>` and no local menu — 13 `.s-sel` fields through `Studio.select` (unit, page size, style, font, weight, stroke width, dash, end marks ×2, dimension unit/decimals/scale, view scale) and 9 dark menus through `Studio.pop` (documents, page, layer, to-layer, item, canvas, dimension tool, stroke caps/corners, ≡). The `.s-sel` icon is now `chevrons-up-down` (rule 19).
- Text/icon roles (64/65): the only local sizes were already roles (`.nt` `--f`, `.lb` `--fs`); the layer eye/lock icon was a local 16 px, now `var(--ic)`. Canvas text sizes (pt) are document content, untouched.
- Layers: core search field above the layer list (`Studio.srch`, ranking `Studio.find`, marking `Studio.hl`, «لا نتيجة لهذا البحث»); typing redraws only the rows. No other search added.
- `Studio.confirm` for every delete: document (was a local toast question), page, layer and selected items (menu, ⌫, command-line erase) — what is deleted and Undo are unchanged. Path-node deletion and optional-section removal stay as editing steps (undoable, re-addable).
- No new tools or features, no data-format change. Tested locally offline with made-up data (search ranking/highlight/clear, confirm cancel/accept + undo for page/layer/item/document, `.s-sel` menu, save/open a fake `.design` file, reopen). Screenshots kept outside the repo with the PR.

### 2026-12-15: Design 1.6.3 (assistant C, user «نفّذ» 17:09 Gaza; core 1.37.0)
- Workspace tabs «مصمم | معماري» beside «100%» (`Studio.wsCtl`); the Settings row is gone.
- «معماري»: command line beside them. `V.cmd` = {n, pts, hover}; names in `CMDS`: L, REC, C, PL, T, DIM, M, CO, RO, E. Points: click (snapped) or typed x,y · @dx,dy · d<a (0 right, 90 up) · d (towards the pointer), in the document unit. REC takes w,h, C the radius, RO the angle (CCW, about the selection centre). Empty Enter / Space ends PL (C closes) or repeats the last command; Esc cancels. One shape per command (rule 41).
- Number pad switch in core Settings; text typed on the page pans above the iPad keyboard (`Studio.keepVisible.hook`), back after.
- Images: project files `design/1.6.3/`. Next: adopt core 1.29–1.33 (confirm, inline rename + drag for pages / layers, «خصائص…», unified field), then 1.7.0 (crossing selection, handles on rotated items).

### 2026-12-15: Design 1.6.2 (assistant C, user «نفّذ» 14:20 Gaza; PR stacked on PR 3, core 1.36.0)
- The 4 selection edge numbers are blue pills (core `Studio.edgeNums` `onEdge`): start value moves the selection, end value moves only that edge (resize). One 4 px gap for numbers and pills.
- Selection box: 4 corner grips only; each whole edge resizes its side (`Studio.boxEdge`: 32 pen / mouse, 44 finger, none under 24 px so the drag moves), resize cursor on hover (`edgeHandle` in index.html).
- Core `?v=1.36.0` (was 1.28.0; 1.29.0 confirm / edit box / save not yet adopted in Design's own code: next step). Images: project files `design/1.6.2/`.
- Merged with core 1.36.0 and PR 3 (user «ادمج» 2026-12-15 15:44 Gaza). Next: adopt core 1.29–1.33 (Studio.confirm, inline rename + drag / drop for pages and layers, «خصائص…» in ⋮, unified field), then 1.7.0 (CAD command line, crossing selection, handles on rotated items).

### 2026-12-15: HANDOFF TO ASSISTANT C (user moved Design, Build, Animate to C; Claude, Design thread, account B)
- State: live = 1.3.0 (fbs-design.web.app). **Design PR 3 open** (branch `claude/project-thread-f38mci`) = 1.3.1 → 1.6.1 (one-shot tools, line types + end marks, dimensions + callouts, core 1.27.1 adoption, item menu by long press / tap on chosen item, core 1.28.0 file names + save window). Waits for the user's merge OK; screenshots were shown in the B thread.
- Proposed, NOT approved yet (user has not said «نفّذ»):
  1. Editable selection ruler numbers (user request): the 4 blue numbers at the page edges (x0, x1 top; y0, y1 side) become blue pills like the «W × H» size pill; click → type (numpad/expressions). Start number moves the selection (keeps size); end number moves only that edge (resize). One spacing rule: every pill sits 4 px from what it belongs to (size pill ↔ shape edge, top pill ↔ blue range line, side pill ↔ side range line); plain ruler numbers on top and side use the same line/column as the pills. Core work: Studio-core branch `claude/project-thread-f38mci`, commit 73a2680 «WIP core 1.28.4» on top of 1.28.3 (`Studio.edgeNums` option `onEdge(side,value)`, side = 'x0'|'x1'|'y0'|'y1'). Design hook (not committed), add to the edgeNums call in renderOv after `onSize`:
     `onEdge:(sd,v)=>{if(sd==='x0')fieldSet('x',String(v));else if(sd==='y0')fieldSet('y',String(v));else if(sd==='x1'&&v*u>b0.x)fieldSet('w',String(v-b0.x/u));else if(sd==='y1'&&v*u>b0.y)fieldSet('h',String(v-b0.y/u))},`
     Then Design 1.6.2: APP_VER, sw V, core `?v=1.28.4`. Tested in Playwright (4 pills, x0=100 moves, x1=250 → w 150, y1 «150+10» → h 100, no errors).
  2. Remove the middle (edge) grips (user's idea): draw only 4 corner grips (Figma); the whole edge stays draggable to resize one side (hit 32 pen/mouse, 44 finger, resize cursor); shapes < 24 px on screen: edges not draggable (drag = move). Update core README rule 42 for all apps.
- Then: roadmap 1.7–1.10 (proposed in B thread, not approved): 1.7 boolean ops, clip/image crop, freehand Pencil; 1.8 document swatches + effects (shadow, blur, blend); 1.9 text on path + text wrap; 1.10 SVG/PNG export + symbols; later CAD command line + crossing selection, resize handles on rotated items, «وسم» tags from Build views (format in Build AGENTS.md: `ops[].tag`, `tagM`, `pts` world mm z up; camera `scenes[i].cam={pos,tgt,persp,fov}`).

### 2026-12-15: Design 1.6.1 (Claude, Design thread, account B; Design PR 3 now holds 1.3.1 → 1.6.1, PR 4's commits included)
- Delete and the item menu (user): mouse = right-click menu or ⌫ / Delete; finger and Pencil = long press, or a tap on an item already chosen, opens the same menu (a chosen text opens for typing instead). No trash button in the panel, no scratch-to-delete, no drag-to-bin.
- Core 1.28.0: file names by `Studio.fileName` («المستند - تصميم - 15-12.design»); «حفظ» on iPad opens `Studio.saveFile` («الملف جاهز» · حفظ · مشاركة); Chrome / Edge keep writing over the same file (⌘S). sw.js core URLs fixed (were 1.22.0).

### 2026-12-15: Design 1.6.0 = core 1.27.1 adopted (Claude, thread «ارتقاء بواجهة Studio وتجربة الاستخدام», account B; Design PR 4, stacked on PR 3)
- User said «نفذ» to the plan (adopt core 1.22 → 1.27). Rules: Studio-core README 29–44. Before/after images: project files `design/ux-1.6.0/`.
- Panel (rules 31, 32): top row = panel button, tabs, ⋮ only (no +). «صفحات» tab: document row (name, double-click renames in place; ↕ opens the documents menu: the documents, new, duplicate, delete); + in the «الصفحات» and «الطبقات» title rows; layer rename in place (`Studio.treeRename`). The document settings sheet is gone; the unit is in Properties under «المستند» with nothing chosen. Panel hugs its content (no full-height rule).
- Properties: two field columns + the 32 side column. Field labels are icons with the word in the tooltip (W move-horizontal, H move-vertical, rotate-cw, margins arrow-*-to-line, bleed square-dashed, grid ruler / grid-3x3, text a-large-small / line-height / letter-spacing, blur droplet). Side column: orientation beside W/H of the page, ratio lock (link-2 / unlink-2, `UI.lockR`) beside W/H of items, ⚙ beside stroke width (caps and corners menu). Optional sections: − / + (fill, stroke, blur), eye (print frame, grid), magnet (snap); no switches.
- Item head = name only. New «ترتيب» section: align ×6 (one item aligns to the page), distribute centres / equal gaps h·v (3+ items), flip h·v (points, curve handles, rotation, gradient angle and dimension offsets mirror; text and pictures keep their reading), front / back. The item menu (right click, long press) = copy, paste, duplicate, to layer, delete; empty canvas menu = paste, select all, grid, snap, fit.
- Fill / stroke = `Studio.paintRow` (one row) + `Studio.paintPop`; the local gradient editor is gone. While the pop-up is open, `Studio.gradHandle` draws the direction on the shape (no angle field). A plain paint may now be `{c, a}` when its opacity is below 100% (see Data).
- Canvas: grips from `Studio.hnd` (rule 42: box 8, node, ctl circle, dimension handle = key diamond), hit radius `Studio.H.hitNow()`, resize cursors, rotate zone 16 px outside a corner of one shape (Shift = 15°), hover outline. `Studio.edgeNums` replaces the numbered edges (always on, document unit, chosen range in blue, size pill: tap → type W × H). `Studio.zoomCtl` (− 100% +) in the bottom start corner; the toolbar lost «ملاءمة» and «إخفاء الواجهة».
- Mouse and fingers through `Studio.pan({wheel:true})`: wheel pans, ⌘/Ctrl + wheel or pinch zooms at the cursor, middle / right drag and Space + drag pan, middle double-click fits; one finger pans, a tap chooses, a long press opens the menu (fingers no longer draw or move items: pen and mouse do). Two / three finger tap = undo / redo.
- Keys in `Studio.cmd`: tool letters V T L R E P I W D N (off in the «معماري» workspace, `init({cad:true})`), G grid, S snap; ⌘ keys listed (Design's own handler still runs them, with ⌘ or Ctrl); zoom ⌘+ ⌘− ⇧0 ⇧1 ⇧2 from zoomCtl. F and ⌘0 / ⌘1 are gone (⇧1 fit, ⇧0 100%).
- Local until core has them: three Lucide icons (arrow-up/down/left-to-line) put into STUDIO_ICONS in index.html.
- Not yet: CAD command line and crossing selection (Design 1.7.0), resize handles on rotated items, guides.
- Core note for A: the registry matches ⌘ only; Ctrl on Windows / Linux does not run ⌘ entries (kOf gives ⌃). Design keeps its own ⌘/Ctrl handler for that reason.

### 2026-12-14: Design 1.4.0 + 1.5.0 (Claude, Design thread, account B; Design PR 3, with 1.3.1)
- 1.4.0 line types (user): «النمط» solid · dashed · dotted · centre · hidden (`st.d` 0–4) and «المقياس» `st.ds` (mm, the pattern's length, apart from the width; old items: 10 × width). Round / square caps are taken off the dash and given to the gap.
- 1.4.0 start / end marks for lines, open paths, dimensions and callouts: `st.s0`, `st.s1` = none · arrow (closed) · open · dot · circle · tick, size `st.es` (mm, apart from the width). SVG <marker> with markerUnits userSpaceOnUse.
- 1.5.0 annotation: toolbar «أبعاد» (D) opens a list: horizontal, vertical, aligned, angle, radius, diameter (`UI.dimK`); «تعليق» (N) = leader + text. Dimensions measure at the scale of the Build view under them (or a chosen 1:n), unit mm/cm/m/in, decimals, text size, own text. Diamond handle moves the dimension line. Data in the Data section.
- Core stays 1.22.0 here; core 1.23–1.25 (shared stroke / gradient / bez, Studio.pan, history, panel, dock) still to adopt. Asked A (issue 61, via Animate) for line types and marks in strokeRow with the same values.
- Next: the user asked (2026-12-14) to balance Design toward Illustrator / Affinity Designer features; roadmap proposed in the thread. «وسم» (tags from Build: ops[].tag, tagM, pts) comes with the .build view link.

### 2026-12-14: Design 1.3.1 (Claude, Design thread, account B; Design PR 3)
- User rule (2026-12-14, all Studio apps): a tool does one job, then stops. After a line, rectangle, ellipse, path, text or view is made, the tool goes back to «تحديد» with the new item chosen; to draw another, pick the tool again (or its key). Asked A in issue 61 to add the rule to Studio-core README.
- So the next shape's settings change only in Properties with nothing chosen and a drawing tool on (editing a drawn shape no longer passes to the next one).

### 2026-12-14: Design 1.3.0 (Claude, Design thread, account B; Design PR 2)
- From A's notes in Studio-core issue 61 (user said «نفّذ», «لديزاين بالأول»).
- Tools have no colours any more (toolDot / toolPop removed). «التعبئة» and «الخط» live in Properties, as in Illustrator: they edit the chosen items; with nothing chosen and a drawing tool on (line, rect, ellipse, path) they edit the next shape's settings (`UI.def = {st, fill}` in `design-ui`).
- Stroke: paint, width, «متصل · متقطع · منقط», caps (butt / round / square), joins (miter / round / bevel). Old items without cap/join draw round.
- Paint = colour or gradient `{type:'linear'|'radial', angle, stops:[{o,c,a}]}`; local gradient editor (bar: press to add, drag a stop, drag it down off the bar or the bin to remove; position, opacity, angle). SVG gradients in userSpaceOnUse from the item's box; images use the first stop for their outline.
- «البلور» (switch): amount + «عدسة». Normal = feGaussianBlur / CSS blur(); lens = average of 25 offsets on a disc + a light Gaussian (bokeh), for text and images through an SVG filter beside the item.
- Bézier paths: `cv` beside `pts` (see Data). Path tool: click = sharp point, drag = smooth point. Chosen path: press a point to show its handles, drag a handle (⌥ breaks smoothness), double-click a point = smooth ↔ sharp, double-click the path = new point (curve split, shape kept), ⌫ deletes the chosen point.
- Core 1.22.0 with `data:{ls:['design-','studio-'], idb:['design-v1']}` → «البيانات» export / import in Settings; saves stop during `Studio.importing`.
- Asked A in issue 61 for the shared pieces (Studio.gradient, strokeRow incl. arrow caps and corner rounding, Bézier geometry, align/position fields). Design's local versions use the same value shapes; swap them when the core has them.
- Next: the user's notes on 1.3.0; then the view frame reads a `.build` file (after Build 1.0.0).

### 2026-12-13: Design 1.2.0 (Claude, Design thread; PR 1, merged 2026-12-13, live)
- «حفظ» / «فتح» (user): the work saves itself on the device (IndexedDB) as before; ≡ → «حفظ» (⌘S) writes a backup **`.design`** file, «فتح» (⌘O) reads one. «تصدير / استيراد» are gone. Files stay on the device (user: heavy files, no cloud).
- Saving: Chrome / Edge (File System Access) → first ⌘S asks where, later ⌘S writes over the same file (handle kept for the session only). iPad / iPhone → share sheet with the file named after the document («حفظ في الملفات»; same name in the same folder → iPadOS asks to replace). If the tap's permission runs out while the file is built, a toast offers «حفظ» to share it with a fresh tap. Elsewhere → download.
- Safari has no File System Access (checked 2026-12-13), so a web app cannot write over an opened file on iPad. The only way is a native wrapper (Capacitor: Mac + Xcode + Apple Developer account); the user chose the web way for now.
- Format: `FBSD` + byte 1 + uint32 length + gzipped JSON `{app, ver, doc, imgs:{id:{t,o,n}}}` + the images' raw bytes. Opening a file whose document id exists on the device: if the device copy is newer, the file opens as a separate document «— نسخة»; otherwise it replaces it. Old `.design.json` files still open. The file input has no `accept`, because iPadOS greys out unknown extensions.

### 2026-12-13: Design 1.1.0 (Claude, Design thread; in PR 1, merged)
- Layers (user): one list for the whole document (`D.layers`, bottom first; `D.ly` active; `item.ly`). In the «صفحات» tab under the pages: eye (show / hide), name, item count, lock. Tap = active layer (new items go there; a hidden or locked active layer refuses new items with a toast). Right-click / long press: تسمية · للأعلى · للأسفل · حذف (deletes its items, undoable); double-click renames. «+» adds «طبقة». Item right-click: «نقل إلى طبقة». Hidden layers are not drawn, printed or snapped to; locked ones cannot be chosen. A third panel tab did not fit the 264 px header (tabs were cut), so the layers live in the «صفحات» tab.
- Toolbar (user, for Design and Sketch; Sketch is the account-B thread's): starts at the top, level with the panel (`#fTools{top:var(--sat)+var(--brh)}`), and runs down. If the user wants it for every canvas app, it becomes a core option of `.s-be` / `Studio.vbar`.
- Firebase (user: Design lives on Firebase, not GitHub Pages): `firebase.json` (site `fbs-design`) + `.github/workflows/deploy.yml` as in Studio-core (project `studio-apps-305ad`, secret `FIREBASE_SERVICE_ACCOUNT_STUDIO_APPS`; push to main = live, PR = 7-day preview). Core loaded from `https://fbs-core.web.app/1/…?v=1.21.0` (index.html and sw.js). Needs from the user: the site `fbs-design` in Firebase and the secret in this repo.

### 2026-12-13: Design 1.0.0, first version (Claude, Design thread; in PR 1, merged)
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
item = {id, ly (layer id), type, x, y, w, h, rot(deg), st:{c:paint, w(mm), d(0 solid|1 dashed|2 dotted), cap, join}|null, fill:paint|null, blur?:{r(mm), lens}}
  paint = '#rrggbb' | {c:'#rrggbb', a 0–1} (1.6.0: a colour below 100% opacity) | {type:'linear'|'radial', angle(°, 0 = right, counter-clockwise), stops:[{o 0–1, c, a 0–1}]}
  rect, ellipse, image (src = id in store `img`, a Blob), view (scale, cam:'persp'|'plan'|'elev', src:null — later {app:'Build', model, cam})
  line, path: pts:[[x,y]…] (+ closed for path), no x/y/w/h; path may have cv:[null | {i:[dx,dy]|null, o:[dx,dy]|null, s:smooth}] beside pts (handle offsets from the node)
  text: paras:[{t, s:style id, o:{overrides}}], dir:'auto'|'rtl'|'ltr'
  dim: k 'h'|'v'|'al'|'ang'|'rad'|'dia', pts (h/v/al [a,b]; ang [vertex,a,b]; rad/dia [centre, point on circle]), off (mm; ang = arc radius), fs pt, du, dp, sc (0 = view under it), tx
  note: pts [tip, knee], t (text with \n), fs
  st also: d 0–4 (solid, dashed, dotted, centre, hidden), ds pattern length mm, s0/s1 marks, es mark size mm
```
All lengths in mm. Rendering: `#world` is scaled (1 mm = `Q` = 10 layer px); each item is its own element in paint order (text = HTML, the rest SVG). Export file: `{app:'Design', ver, doc, imgs:{id:dataURL}}`.

## Next (planned)
- next: master pages, image crop, text frames linked across pages, editing a style's definition.
- Views from Build by FILE (user decision 2026-12-13): the view frame picks a `.build` file + scene, stores the rendered view, «تحديث» re-reads the file.
