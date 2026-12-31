# PixelGrid / Bisecta bug notes

## Cursor disappears over canvas (Wand/Select) — 2026-12-31

### Symptom
- Mouse cursor became invisible as soon as it entered the canvas area.
- On Wand/Select, crosshair appeared only on click (pointerdown), then disappeared immediately.
- It looked like an "invisible layer" over the canvas, but DOM inspection showed the top element was `#view` (canvas) with `pointer-events:auto`.

### Actual cause
- `#view` has CSS `cursor: none` by default.
- Cursor visibility depends on JS overriding `view.style.cursor` in `pointermove` / `updateCanvasCursor()`.
- The `pointermove` branch for `tool==='wand' || tool==='select'` was missing in the real file (patch was assumed applied but was not present), so pointermove fell through to `view.style.cursor = 'none'`.

### How to debug quickly
1. Open in browser and evaluate:
   - `getComputedStyle(view).cursor`
   - `view.style.cursor`
   - `tool`, `panning`, `spaceDown`, `panMode`, `drawing`, `altDown`, `restrictArea?.editing`
2. Dispatch a `pointermove` over the canvas and check cursor again.
3. Inspect top element:
   - `document.elementFromPoint(x,y)` over canvas center
4. Check the actual `pointermove` code in `index.html` (not just remembered patches).

### Fix
- In `pointermove`, when over canvas and tool is `wand` or `select`, set `view.style.cursor = 'crosshair'`.
- Keep `updateCanvasCursor()` consistent with the same rule.
- Also force crosshair in `setTool()` / wand `pointerdown` as a guard.

### Reminder
- After "successful" shell/python replacements, verify the final file actually contains the expected code (search for the exact branch/string). 
- Hard refresh (`Ctrl+F5`) when testing local HTML.

## Wand selects nothing / wrong area — 2026-12-31

### Symptom
- Wand click produced no selection (or behaved unpredictably).
- Status showed Wand: empty pixel even when clicking a colored pixel.

### Actual cause
- In the rasterized wand selection, row index was calculated as:
  - wrong: const off = y*w - minX;
  - correct: const off = (y-minY)*w - minX;
- This wrote outside the grid (or wrong positions), so sampled target was 
ull.

### Reminder
- When changing flood-fill/wand code, test with a real drawn block (not just syntax check).
- Quick browser eval test:
  - draw a small block in layer ops
  - call wandSelectAt({x,y})
  - verify selected cell count and bounds
