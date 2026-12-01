# Session Saver — build spec

- **Slug:** `session-saver`
- **Title:** Session Saver
- **Tagline:** Save and restore tab sessions — concept and demo.
- **Idea:** idea-072, category `extension`, effort M
- **Date:** 2026-12-01

## Concept

Session Saver is a concept demo for a browser extension that saves open tab sessions and restores them later. It is aimed at researchers, writers and anyone who keeps dozens of tabs open "just in case" — people who lose a good set of tabs to a browser restart, a crash, or an over-enthusiastic "close all". The demo recreates that experience in the browser: a realistic sample browser window full of tabs, one click to capture the whole set as a named session, and a sessions library where each session can be restored, renamed, duplicated or deleted — so the idea can be tried before anything is installed.

## Feature list (MVP, in priority order)

1. **Sample browser window** — a realistic mock browser (two windows: "Work" and "Research") with ~14 sample tabs each, showing favicon dots, titles and URLs; the user can tick/untick individual tabs to choose exactly what gets saved.
2. **Save session** — capture the selected tabs into a named session (name input with a sensible default, e.g. "Morning research — Dec 1"); validates empty selection and duplicate names.
3. **Sessions library** — cards listing every saved session with name, saved time, tab count, window count, and per-tab list preview; persisted in `localStorage` so sessions survive a page reload.
4. **Restore (simulated)** — restores a session by re-opening its tabs into the sample browser window (and re-selecting them), with a success status message.
5. **Rename and delete** — inline rename (prompt-style, validated) and delete with confirmation; both update storage immediately.
6. **Duplicate-tab detection** — when saving, tabs sharing the same URL are collapsed and the user is told how many duplicates were skipped.
7. **Session stats bar** — totals across the library: sessions saved, tabs saved, windows saved, and an estimated "time saved" figure (tabs × 20 seconds, the rough cost of re-finding a tab).
8. **"How the real extension would work" explainer** — a short section explaining what the demo simulates vs. what a real extension does (tabs API, storage, crash recovery, sync).

### Out of scope for this version

- A real browser extension (no manifest, no `chrome.tabs` API, no install).
- Cross-device sync or cloud accounts.
- Automatic session snapshots / crash auto-restore.
- Tab grouping, search within sessions, or exporting sessions to a file.
- Restoring real tabs in the user's actual browser (restore is simulated inside the demo window).

## Design

### Page structure (top to bottom)

1. **Nav** — `Shipwright Studio` · `Lab` (house pattern).
2. **Eyebrow** `Lab · Extension concept` + `h1` "Session Saver" + definition paragraph (quotable, near the top).
3. **Stats bar** — four live totals (sessions, tabs saved, windows, est. time saved); empty state shows zeros with a muted note.
4. **Sample browser window** — mock Chrome-style window with tab strip (favicon dot, title, close ×), an address bar showing the active tab's URL, and a small "content" pane showing the active tab's title/URL/domain. Two window tabs ("Window 1 — Work", "Window 2 — Research") switch the tab set. Checkboxes on each tab row for selection; "Select all / Select none" controls.
5. **Save bar** — session-name input + "Save session" button + status line (success/error messages). Shows duplicate-skip notice when applicable.
6. **Sessions library** — grid of session cards (name, meta line, first few tab titles, actions: Restore / Rename / Delete). Empty state: friendly placeholder explaining nothing is saved yet, pointing back at the save button.
7. **Explainer card** — "How the real extension would work": three short bullets (what the demo simulates, what the extension API does, what sync/crash recovery would add).
8. **Privacy note card** — everything stays in the browser; demo data is clearly labelled sample data; sessions live in `localStorage` and can be cleared.
9. **Footer** — `Built by Shipwright Studio · More Lab experiments` (house pattern).

### Key interactions and states

- **Empty:** stats all zero; library shows empty-state placeholder; save button disabled until at least one tab is selected.
- **Active:** tab rows toggle selection (checkbox + row click); switching windows keeps each window's selection; active tab click updates the address bar and content pane.
- **Success:** saving shows "Session '…' saved — N tabs, W windows (M duplicates skipped)"; restoring shows "Restored '…' — N tabs re-opened in the demo window".
- **Error:** saving with no tabs selected ("Select at least one tab first"); empty session name ("Give the session a name"); duplicate name ("A session with that name already exists — pick another"); rename to an empty or duplicate name is rejected with a message.
- **Delete:** `confirm()` before deleting; status confirms the deletion.
- **Persistence:** sessions load from `localStorage` on page load; corrupt stored JSON is discarded gracefully (library starts empty, no crash).

### Visual treatment

Studio aesthetic: dark `#0a0c0f` background, Fraunces serif headings, brass `#d2a24c` accents, generous whitespace, max-width ~960px, UI text in system sans. The mock browser window is a panel (`#101318`) with a tab strip styled like a browser chrome (rounded tab chips, small coloured favicon dots per domain). Session cards use the house `.card` pattern; brass is reserved for primary actions and counts. Buttons are pill-shaped with hover states matching the house pattern.

### Mobile considerations

- Tab rows wrap and stay tappable (min 44px hit area); the tab strip scrolls horizontally if needed.
- Stats bar wraps to two columns; session cards stack to a single column.
- Save bar stacks vertically (input full-width, button full-width) under 640px.
- Address bar text truncates with ellipsis; no horizontal page overflow.

## Acceptance criteria

1. A user can select tabs across both sample windows and save them as a named session, which then appears in the sessions library.
2. A user can restore a saved session and see its tabs re-open in the demo browser window with a success message.
3. A user can rename and delete sessions, and sessions persist across a page reload via `localStorage`.
4. Saving tabs with duplicate URLs collapses the duplicates and reports how many were skipped.
5. The page has exactly one `h1`, a unique title/description, canonical link, WebApplication JSON-LD, no images without `alt` (none used), no `mailto:` and no email addresses, and works on mobile widths.

## SEO

- Title: `Session Saver · Shipwright Studio`
- Meta description: "Free online tab session saver demo — capture open tabs into named sessions, restore them in one click, and see how the extension would work, all in your browser."
- Canonical: `https://shipwright-studio.pages.dev/lab/session-saver/`
- JSON-LD: `WebApplication`, name "Session Saver", applicationCategory "UtilitiesApplication", operatingSystem "Web".
