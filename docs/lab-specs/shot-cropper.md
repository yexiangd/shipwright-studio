# Shot Cropper — build spec

- **Slug:** `shot-cropper`
- **Title:** Shot Cropper
- **Tagline:** Capture, crop, annotate — the extension concept.
- **Idea:** idea-036 (shot-cropper), category `extension`, effort M
- **Date:** 2026-12-02

## Concept

Shot Cropper is a concept demo for a browser extension that captures a screenshot, crops it to exactly the part that matters, and annotates it before sharing. It is aimed at anyone who explains things with screenshots — support teams, developers filing bugs, designers giving feedback — people who today paste a full-screen grab into chat and then type "see the top right" underneath. The demo recreates that flow in the browser: a built-in sample screenshot drawn on a canvas, drag to select a crop region, mark it up with arrows, rectangles, highlights, text and blur, then download the finished PNG — so the idea can be tried before anything is installed.

## Feature list (MVP, in priority order)

1. **Sample screenshot on canvas** — a plausible fake browser window / photo scene rendered with canvas primitives (browser chrome, a page mock with hero, cards and text, plus a photo-like gradient scene). No external images, so the demo is fully self-contained.
2. **Drag-to-select crop region** — click-drag on the canvas draws a selection rectangle; dragging a corner/edge handle resizes it; dragging inside moves it. Live readout of selection size in px.
3. **Preset aspect ratios** — Free, 16:9, 4:3, 1:1. Choosing a preset clamps the selection to that ratio (keeping the centre); Free removes the constraint.
4. **Crop preview with zoom/pan** — a live preview pane shows the cropped region; a zoom slider (fit → 4×) scales it, and dragging inside the preview pans when zoomed past fit.
5. **Annotation tools** — Arrow, Rectangle, Highlight (translucent fill), Text (click to place, type the label), and Blur / pixelate a region. Each annotation is an object in a list, so it can be re-drawn and undone.
6. **Undo / clear annotations** — Undo removes the last annotation; "Clear annotations" removes all of them (with confirmation). Crop selection itself is not part of the undo stack.
7. **Download PNG + copy to clipboard** — renders the cropped, annotated result to an offscreen canvas and downloads it as a PNG; a "Copy to clipboard" button uses the Clipboard API with a graceful fallback message when unavailable.
8. **"How the extension would work" explainer** — a short section explaining the concept flow (capture → crop → annotate → share) and what a real extension would do differently (capture API, keyboard shortcut, cloud upload).

### Out of scope for this version

- A real browser extension (no manifest, no `chrome.tabs.captureVisibleTab`, no install).
- Uploading the user's own screenshot (sample image only; upload would be a natural v2).
- Freehand drawing / pen tool and colour picker (fixed brass/red palette).
- Cloud upload or share links (download + clipboard only).
- Saving annotations between page loads.

## Design

### Page structure (top to bottom)

1. **Nav** — `Shipwright Studio` · `Lab` (house pattern).
2. **Eyebrow** `Lab · Extension concept` + `h1` "Shot Cropper" + definition paragraph (quotable, near the top, starting "Shot Cropper is a free online tool that ...").
3. **Toolbar card** — tool buttons (Select, Arrow, Rectangle, Highlight, Text, Blur), preset aspect-ratio buttons (Free, 16:9, 4:3, 1:1), Undo and Clear annotations buttons, and a selection-size readout. Active tool is highlighted in brass.
4. **Canvas card** — the sample screenshot on a `<canvas>` (with a "Sample screenshot" tag). Dragging with Select draws/moves/resizes the crop region; dragging with an annotation tool draws that annotation. Handles on the crop corners when a selection exists. Hint line explains the current tool.
5. **Preview + export card** — live preview canvas of the cropped region (with annotations applied), zoom slider (1×–4×), drag-to-pan hint when zoomed, "Download PNG" and "Copy to clipboard" buttons, and a status line. Empty state (no selection yet): preview shows the full image with a note to drag a region first.
6. **Annotations list** — small list of current annotations (type + label) with per-item delete; empty state: "No annotations yet."
7. **Explainer card** — "How the extension would work": four steps (capture → crop → annotate → share) plus a note that this is a concept demo using a sample image, not a real extension.
8. **Privacy note card** — everything runs in the browser; nothing is uploaded; the sample image is drawn by the demo itself.
9. **Footer** — `Built by Shipwright Studio · More Lab experiments` (house pattern).

### Key interactions and states

- **Empty:** a sensible crop is pre-selected on load, so the preview and export work immediately; the no-selection fallback (preview shows the full image, export disabled) is implemented in the render path for completeness.
- **Active:** selection rectangle with 8 resize handles; aspect preset clamps the ratio on resize and on preset change; tool switching changes the cursor and the hint text; text tool opens an inline prompt for the label.
- **Success:** download triggers a PNG file download; copy shows "Copied to clipboard"; undo shows "Undid the last annotation".
- **Error:** copy-to-clipboard failure shows a friendly fallback ("Clipboard copy isn't available here — use Download PNG instead"); text annotation with empty input is cancelled silently.
- **Annotation rendering:** annotations are drawn in image coordinates, so they scale with the crop and the zoom; blur is applied by drawing the region to a small offscreen canvas and scaling it back up (pixelation).
- **Undo stack:** annotations only; crop selection and zoom are independent state.

### Visual treatment

Studio aesthetic: dark `#0a0c0f` background, Fraunces serif headings, brass `#d2a24c` accents, generous whitespace, max-width ~960px, UI text in system sans. The canvas sits in a panel (`#101318`) with a thin border; the selection rectangle is drawn in brass with white handles; annotation colours are brass (arrow/rectangle), translucent brass (highlight), and a muted red for emphasis. Buttons are pill-shaped with hover states matching the house pattern; the active tool button is filled brass on dark text.

### Mobile considerations

- Canvas scales to the container width (CSS width 100%, internal resolution fixed); pointer events unify mouse and touch; tool buttons wrap.
- Preview and export controls stack vertically under 640px; zoom slider full-width.
- Crop handles are 18px hit targets on touch (drawn larger when pointer is coarse).

## Acceptance criteria

1. A user can drag a crop region on the sample screenshot and see its size in px, and switching aspect-ratio presets clamps the selection to that ratio.
2. A user can add arrow, rectangle, highlight, text and blur annotations, undo the last one, and see them rendered in the live crop preview.
3. A user can zoom the preview (1×–4×) and pan while zoomed, and can download the cropped, annotated result as a PNG.
4. The page has exactly one `h1`, a unique title/description, canonical link, WebApplication JSON-LD, no images without `alt` (no `<img>` used), no `mailto:` and no email addresses, and works on mobile widths.
5. The core geometry (crop math, aspect-ratio clamping, annotation rendering order) is validated by a node test run before shipping.

## SEO

- Title: `Shot Cropper · Shipwright Studio`
- Meta description: "Free online screenshot cropper demo — drag to crop a screenshot, annotate it with arrows, highlights and blur, then download the finished PNG. See how the extension concept works."
- Canonical: `https://shipwright-studio.pages.dev/lab/shot-cropper/`
- JSON-LD: `WebApplication`, name "Shot Cropper", applicationCategory "MultimediaApplication", operatingSystem "Web".
