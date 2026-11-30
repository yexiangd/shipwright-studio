# Clipboard Lab — build spec

**Slug:** `clipboard-lab`
**Tagline:** "What your clipboard holds, formats and all."
**Status:** spec written 2026-11-30

## Concept

Clipboard Lab is a free online clipboard inspector that shows exactly what your clipboard is carrying, format by format. Copy anything — plain text, rich HTML from a web page, a screenshot — then paste or read it here and see each format laid out as its own detail card: counts, source, rendered preview, dimensions, and a way to copy each format back. It is for developers, writers, designers and anyone who has ever wondered why a paste came out wrong. The delight is transparency: the clipboard stops being a black box, and every inspection happens entirely in the visitor's own browser — nothing is ever uploaded.

## Feature list (MVP, in priority order)

1. **Read clipboard button** — uses `navigator.clipboard.read()` (secure context only) to pull all available formats at once; clear status line for success, empty clipboard, permission denied, and not-supported / insecure-context cases.
2. **Paste zone fallback** — a large click-to-focus area that accepts Ctrl/Cmd+V (and long-press paste on mobile); this is the reliable path when `clipboard.read()` is blocked by permissions, and the primary path on browsers that don't support it.
3. **Format detection** — lists every detected MIME type (`text/plain`, `text/html`, `image/png`, …) as chips with byte sizes; unknown types get a generic "raw data" card rather than being dropped.
4. **Per-format detail cards**
   - Plain text: full text, char / word / line counts, plus a copy-back button.
   - HTML: rendered preview (sandboxed iframe) next to an escaped source view, plus copy-back.
   - Image: preview, dimensions, file size, copy-back of the image blob.
   - Other types: type name, size, and a note that no preview exists.
5. **Copy back to clipboard** — one button per format; falls back to `execCommand` when `clipboard.write` is unavailable; confirms with a "Copied" state.
6. **Clear button** — empties the current capture and resets to the empty state.
7. **Session history** — the last 5 captures in this session (memory only, never persisted): each entry shows time, formats, and a short text preview; clicking one restores it. Cleared when the page is closed.
8. **Sample-data button** — "Try a sample" fills a realistic capture (text + HTML + a generated PNG) so the page is demonstrable without granting clipboard permission.

**Out of scope for this version:** reading the clipboard automatically on page load (browsers forbid it without a user gesture), writing multi-format clipboard items, persistence across page loads (no localStorage), clipboard change monitoring / polling, and downloading captured content as files.

## Design

**Page structure (top to bottom):**
1. Nav (Home · Lab) + eyebrow "Lab · App" + `h1` "Clipboard Lab".
2. Quotable definition paragraph: "Clipboard Lab is a free online tool that …".
3. Capture card: "Read clipboard" (brass primary) + "Try a sample" + "Clear" buttons; a status line (role=status); a paste zone beneath the buttons (dashed border, "Click here, then press Ctrl+V / Cmd+V — or long-press and Paste on mobile").
4. Results card (hidden until a capture exists): format chips row, then one detail card per format.
5. History card (hidden until a second capture exists): list of the last 5 captures.
6. Privacy card: "What stays on this page" — nothing is uploaded; reads need your permission; history lives only in memory; the sample is generated locally.
7. Footer: "Built by Shipwright Studio" + back link to /ideas/.

**Key interactions and states:**
- **Empty:** only the capture card and privacy card are visible; results/history cards hidden; status line reads "Nothing captured yet — copy something, then read or paste it here."
- **Active (capturing):** button shows "Reading…" and is disabled while `clipboard.read()` is in flight.
- **Success:** format chips appear, detail cards render, the capture is added to history, status line confirms the format count.
- **Permission denied:** status line explains the browser blocked the read and points at the paste zone (highlighted with a brass border flash); no error modal.
- **Not supported / insecure context:** the Read button is disabled with a note ("Clipboard read needs HTTPS and a supported browser — use the paste zone instead"); paste zone still works.
- **Empty clipboard:** status line says the clipboard appears empty, results stay hidden.
- **Copy back:** button label flips to "Copied ✓" for ~1.2 s, then reverts; failure shows "Copy failed — try the paste zone" hint.
- **History:** clicking a history entry restores that capture; a per-entry time stamp ("14:32:05") and format list are shown.

**Visual treatment:** studio aesthetic — dark `#0a0c0f` background, `#101318` panels, Fraunces serif headings, brass `#d2a24c` accent, generous whitespace, `JetBrains Mono` for source/code and stats. Paste zone uses a dashed brass-tinted border and a `:focus-within` glow. Format chips are pill buttons. Image previews sit on a dark checkerboard-ish backdrop (subtle CSS gradient) so transparency reads. No images on the page itself.

**Mobile considerations:** buttons wrap in a row; the paste zone is tall (min-height ~120px) and tappable; HTML preview iframe scales to full width; detail cards stack; stats wrap; the paste zone hint switches wording to long-press paste on touch devices (detected via `pointer: coarse` media query text is avoided — instead the hint lists both keyboard and long-press).

## Acceptance criteria

1. A user can click "Read clipboard" and, after granting permission, see every format on their clipboard as a separate detail card with accurate counts/sizes.
2. A user who denies permission (or whose browser lacks `clipboard.read`) can still paste into the paste zone with Ctrl/Cmd+V and get the same format cards.
3. A user can click "Try a sample" and immediately see text, HTML and image cards without granting any permission.
4. A user can copy any single format back to the clipboard from its card and see a "Copied" confirmation.
5. The page states on-page that nothing is uploaded, keeps history only in memory, and works (empty / denied / unsupported states) without errors on a mobile browser.

## SEO

- Title: `Clipboard Lab · Shipwright Studio`
- Description: "Free online clipboard inspector — see every format your clipboard holds, from plain text and HTML to images, with counts, previews and copy-back, all in your browser."
- Canonical: `https://shipwright-studio.pages.dev/lab/clipboard-lab/`
- JSON-LD `WebApplication` with name, description, `UtilitiesApplication`, `operatingSystem: "Web"`.
- Exactly one `h1`; no images (so no `alt` concerns).
