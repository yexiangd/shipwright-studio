# Font Detective — Build Spec

- **Slug:** `font-detective`
- **Title:** Font Detective
- **URL:** `/lab/font-detective/`
- **Seed tagline:** "Inspect the fonts on this very page, live."

## Concept

Font Detective is a free online tool that inspects the very page it runs on and reports every distinct font actually rendered there — which webfonts loaded, which families are just system fallbacks, and exactly which elements use each one. It is for designers, developers, and the type-curious who open a page, wonder "what font is that?", and want the answer in one click instead of digging through DevTools. Everything runs in the browser; nothing is uploaded, and the page under inspection is the demo itself, so the report is always real and always fresh.

## Feature list (MVP, in priority order)

1. **Scan this page** — a "Scan fonts" button walks the DOM (up to 2,000 elements, deepest-first order preserved), reads `getComputedStyle` for every element (`font-family`, `font-weight`, `font-style`, `font-size`), and groups elements by the first family in their stack. Scans automatically on page load and again on demand.
2. **Font family cards** — one card per distinct family, showing: a large specimen ("Aa" plus the user's sample text) rendered in that family at several sizes, the weights/styles/sizes actually in use, the full resolved font stack, how many elements use it, and up to 5 example selectors (tag + class/id) where it appears.
3. **Webfont vs system status** — for each family, `document.fonts` is consulted: a family is a **loaded webfont** if a `FontFace` with that family exists with status `loaded`; otherwise it is a **system fallback** (or a webfont that failed to load, shown as "not loaded"). A summary line reports e.g. "3 font families · 2 webfonts loaded · 1 system fallback".
4. **Search / filter** — a search box filters cards by family name; filter chips: All / Webfonts / System fonts. Filtering is live as you type.
5. **Try your own text** — a specimen input (default "The quick brown fox jumps over the lazy dog") re-renders every card's specimen in that text.
6. **Copy font-family CSS** — each card has a "Copy CSS" button that copies a ready-to-paste `font-family: …;` declaration for that family (full stack, quoted where needed), with a "Copied" confirmation state.
7. **Graceful empty state** — if no webfonts are loaded on the page, the Webfonts filter shows "No webfonts loaded on this page — every family below is a system font." (and the page still lists the system families). If a scan somehow finds zero families, a plain empty-state message explains why and offers a re-scan.
8. **Honest limits note** — a short explainer under the results: what the inspector can see (computed styles, loaded FontFace entries) and cannot (the original source of a font file, whether a webfont is actually downloaded vs. served from cache, fonts used only inside shadow DOM or iframes, and families declared in CSS but never applied to any element).

Out of scope: inspecting other sites by URL (cross-origin pages cannot be read), inspecting iframes/shadow DOM, downloading or identifying font files by name, font-file format/version details, exporting a report (CSV/JSON), a bookmarklet.

## Design

- Page structure top to bottom: nav (`Shipwright Studio` / `Lab`), eyebrow "Lab · App", `h1` "Font Detective", definition paragraph ("Font Detective is a free online tool that ..."), controls card (Scan fonts button, search box, specimen-text input, filter chips, summary line), results area (font cards, one per family), limits explainer card, footer ("Built by Shipwright Studio" + link back to `/ideas/`).
- Visual treatment: studio dark aesthetic (`#0a0c0f`, Fraunces headings, brass `#d2a24c`); status colours — loaded webfont green `#5cb85c`, system fallback muted blue-grey `#7aa2c4`, not-loaded red `#e06c5a`; cards on `#101318` with `#1c2128` borders; specimens render in the inspected family itself so each card visibly demonstrates its own typeface; family names in JetBrains Mono.
- States: empty — before the first scan completes, results area shows "Scanning…"; active — scan runs synchronously and renders cards immediately; success — summary line + cards, with counts; error — a scan that finds no families shows "No fonts found on this page." plus a re-scan button; copy button flips to "Copied ✓" for 1.2 s.
- Mobile: cards stack full width; controls wrap; specimen sizes scale down via `clamp()`; search and specimen inputs full width.

## Acceptance criteria

1. Scanning this page finds at least the families it actually uses (Fraunces, JetBrains Mono, and the system sans-serif stack) and groups elements correctly by first family in the computed stack.
2. `document.fonts` status is reported honestly: Fraunces and JetBrains Mono show as loaded webfonts (once loaded); the system sans stack shows as a system fallback, not a webfont.
3. Search filters cards by family name (case-insensitive substring) and the Webfonts / System fonts chips show exactly the matching cards; the empty state appears when a filter matches nothing.
4. Changing the specimen text re-renders every card's specimen; "Copy CSS" puts a valid `font-family: …;` declaration on the clipboard.
5. The page has exactly one `h1`, a unique title/description, canonical link, definition paragraph, and `WebApplication` JSON-LD; no external JS dependencies; no email addresses or secrets.

## Implementation notes

- Stack parsing (pure, node-testable): split a computed `font-family` string on commas **outside** quotes, strip surrounding single/double quotes and whitespace from each name, drop empty entries; the first name is the primary family. Generic families (`serif`, `sans-serif`, `monospace`, `cursive`, `fantasy`, `system-ui`, `ui-serif`, `ui-sans-serif`, `ui-monospace`, `ui-rounded`, `math`, `emoji`, `fangsong`) are real families for grouping purposes — the page's body stack resolves to `system-ui` etc., so keep them as families and label them system.
- Weight normalisation: `getComputedStyle` returns numeric weights ("400", "700") or keywords (`normal` → 400, `bold` → 700); normalise keywords to numbers, dedupe, sort ascending.
- Size normalisation: computed sizes come back as e.g. "16px"; round to the nearest whole px for display, dedupe, sort ascending.
- Selector labelling: for each element, build a short label — tag name (lowercase) plus `#id` if present else the first class (`.classname`) if present; dedupe per family, keep the first 5.
- Grouping (pure, node-testable): `groupFonts(records)` where a record is `{family, stack, weight, style, size, selector}` → a map keyed by family with `{family, stack, weights[], styles[], sizes[], count, selectors[]}`; `summarise(groups, fontStatus)` counts families, loaded webfonts, and system fallbacks.
- Font status: build a `Map` from `document.fonts` (`face.family → face.status`); a family is "webfont" if present in the map with status `loaded`, "not-loaded" if present with another status, "system" if absent. `document.fonts.check('16px "Family"')` is a fallback only — the `FontFace` map is the primary source because `check()` returns true for families that merely have a local fallback.
- DOM walk: `document.querySelectorAll("*")`, capped at 2,000 elements; skip elements inside the results container itself? No — scanning the whole page including the inspector's own UI is the honest behaviour (its cards use the page's fonts); the scan runs before results render, so the results area is empty at scan time anyway. Elements with `display: none` still have computed styles and are counted; note this in the limits explainer.
- Guard the DOM wiring so the script is requireable under node: pure functions at the top, `if (typeof module !== "undefined" && module.exports)` export at the bottom, DOM code inside `if (typeof document !== "undefined")`.
- Clipboard: `navigator.clipboard.writeText` with a `document.execCommand("copy")` textarea fallback, same pattern as link-checker.
