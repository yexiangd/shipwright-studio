# Tab Tiling — build spec

- **Slug:** `tab-tiling`
- **Title:** Tab Tiling
- **Tagline:** Split-screen layouts for tab hoarders — concept page.
- **Idea:** idea-073, category `extension`, effort S
- **Status:** spec written 2026-12-01; implementation follows this spec exactly.

## Concept

Tab Tiling is an interactive concept demo for a browser extension that tames tab overload by arranging open tabs into a tidy split-screen layout inside one window. Instead of hunting through dozens of tabs, the user picks a tiling layout — a two-way split, three columns, a 2×2 grid, or a main pane with a sidebar — and assigns each open tab to a tile, resizing the dividers until the arrangement feels right. It is aimed at researchers, writers, and anyone who keeps 30+ tabs open "just in case" and wants their browser to feel like a calm, organised desk rather than a junk drawer. The demo below is a working simulation with sample tabs: the real extension would do the same thing with your live tabs.

## Feature list (MVP, priority order)

1. **Layout picker** — five layouts: Two-way split, Three columns, 2×2 grid, Main + sidebar, Four-way (main + two stacked side tiles). Clicking one rebuilds the stage. (Highest priority.)
2. **Tile assignment** — click a tile to select it, then click a sample tab in the tab strip (or a tab in the "unassigned" tray) to place it in that tile. Each tile shows the assigned tab's title, favicon dot, and a short preview line.
3. **Drag-to-resize dividers** — dividers between tiles are draggable (pointer events) and resize the two adjacent tiles within sane min/max bounds (15%–85% of the shared axis). Sizes are shown as a percentage readout while dragging.
4. **Swap tiles** — a "Swap mode" toggle: click two tiles in sequence and their contents trade places. Esc or toggling off cancels.
5. **Layout description output** — a live, human-readable description of the current arrangement ("2 columns · 60/40 · left: Docs, right: Mail") plus a "Copy layout" button that copies a compact text/JSON summary to the clipboard, with a copied confirmation.
6. **Reset & sample data** — a "Reset demo" button restores the default layout and assignments; all demo tabs are clearly labelled as sample data.
7. **"How the real extension would work" explainer** — a short section below the stage: install → grant tab permission → pick layout → tiles follow your tabs live (tabs can be dragged between tiles in the real extension; this demo simulates it).
8. **Mobile graceful degradation** — on narrow screens the stage stacks tiles vertically in reading order and dividers become non-draggable; layout picker and assignment still work.

### Out of scope (this version)

- No real browser extension code, no `chrome.tabs` API calls, no installation.
- No persistence (no localStorage) — refresh resets the demo.
- No tab search, grouping, or session restore.
- No custom layouts beyond the five presets; no freeform drag of tile boundaries beyond the single divider per axis.
- No keyboard shortcuts.

## Design

### Page structure (top to bottom)

1. Header/nav — "Shipwright Studio" / "Lab" (house pattern).
2. Eyebrow "Lab · App", `h1` "Tab Tiling", definition paragraph (quotable, "Tab Tiling is a free online tool that …").
3. **Layout picker card** — five layout buttons (small inline SVG thumbnails), current layout name + a one-line description of the layout.
4. **Browser stage card** — a mock browser chrome bar (three dots, address bar reading `shipwright-studio.pages.dev/lab/tab-tiling/`), below it the tiling stage: tiles with tab titles; a tab strip / "Unassigned tabs" tray beneath the stage holding the sample tabs not yet placed; a hint line explaining "Click a tile, then click a tab".
5. **Controls row** — Swap mode toggle, Copy layout, Reset demo; status line (aria-live) for feedback (assigned / swapped / copied / error states).
6. **Layout description card** — live text description + a `<pre>` with the compact layout summary (updates on every change).
7. **Explainer card** — "How the real extension would work" (4 numbered steps) + a note that all tabs in this demo are sample data.
8. Footer — "Built by Shipwright Studio · More Lab experiments" (house pattern).

### Key interactions and states

- **Empty state:** on load, the default layout (Two-way split) has two tabs pre-assigned and two tabs in the unassigned tray; the tray shows "2 sample tabs waiting for a tile". If a tile is emptied (via its × button), it shows a dashed placeholder: "Empty tile — click, then pick a tab".
- **Active state:** selected tile gets a brass outline; the tab strip highlights which tab is assigned where (assigned tabs show a small tile badge).
- **Success state:** status line confirms assignments ("Placed 'Inbox' in the left tile"), swaps, and copies ("Layout copied to clipboard").
- **Error state:** clicking a tab with no tile selected shows "Pick a tile first — click a tile, then a tab." Copy failure (clipboard blocked) shows "Copy didn't work — select the text below and copy it yourself."
- **Resize state:** while dragging a divider, the percentage readout appears on the divider and both affected tiles resize live; pointer capture keeps the drag smooth; min 15% / max 85% per side.

### Visual treatment

Studio aesthetic: dark `#0a0c0f` background, `#101318` panels, `#1c2128` borders, Fraunces serif headings, brass `#d2a24c` accents, generous whitespace. The mock browser window is a panel with a slightly lighter chrome bar; tiles are separated by 4px gutters with brass dividers on hover/drag. Tile content uses the system sans stack for UI text. Sample tab "favicons" are single-colour dots with initials — no external images.

### Mobile considerations

- Below 640px: the stage stacks tiles vertically (each tile full width, fixed ~140px height) in layout order; dividers hidden and non-draggable; layout picker buttons wrap; the description `<pre>` scrolls horizontally. Assignment, swap, copy, and reset all still work via tap.

## Acceptance criteria

1. A user can pick any of the five layouts and the stage rebuilds to match the layout's tile count and arrangement.
2. A user can click a tile then a sample tab to assign it, and the tile shows the tab's title and preview; unassigned tabs stay in the tray.
3. A user can drag a divider on desktop to resize adjacent tiles between 15% and 85%, with a live percentage readout.
4. A user can enable Swap mode, click two tiles, and see their contents trade places; the layout description updates after every change.
5. The page passes the house SEO checks: one `h1`, unique title/description, canonical link, WebApplication JSON-LD, no `mailto:`/emails/secrets, and all internal links point to real pages (`/` and `/ideas/`).
