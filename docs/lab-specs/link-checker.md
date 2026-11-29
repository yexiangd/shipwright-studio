# Link Checker — Build Spec

- **Slug:** `link-checker`
- **Title:** Link Checker
- **URL:** `/lab/link-checker/`
- **Seed tagline:** "Paste HTML, find every broken or suspicious link."

## Concept

Link Checker is a free online tool that scans pasted HTML (or a plain list of URLs) and reports every link it finds, classified as OK, suspicious, broken-looking, or local — entirely in the browser, with nothing uploaded. It is for anyone about to publish a page, send a newsletter, or clean up an old site who wants a fast answer to "are any of these links dodgy?" before the page goes live. An optional live check tries to reach each link and reports honestly what the browser can and cannot prove about it.

## Feature list (MVP, in priority order)

1. **Paste input** — a textarea accepting pasted HTML or one URL per line; auto-detects mode (HTML if it contains an `<a` tag, otherwise a URL list). Also accepts raw URLs found anywhere in pasted text.
2. **Href extraction** — pulls every `href` from `<a>` tags (double-quoted, single-quoted, and unquoted), preserving the link text and source line context; in URL-list mode each non-empty line is one link.
3. **Client-side classification** — each link gets one verdict plus reason tags:
   - **Broken-looking**: empty/missing href, unparseable URL, dangerous scheme (`javascript:`, `data:`, `vbscript:`).
   - **Suspicious**: non-HTTPS `http:`, IP-address host, punycode (`xn--`) host, known URL shortener, tracking parameters (`utm_*`, `fbclid`, `gclid`, `msclkid`, `mc_cid`, …).
   - **Local**: anchor-only (`#…`) and relative links — flagged as "local, not checked".
   - **Other scheme**: `tel:`, `ftp:` and other non-web schemes (including email links, caught by the generic unusual-scheme branch) — reported, not judged as web links.
   - **OK**: well-formed `https:` URL with none of the above flags.
   - Duplicates are counted and flagged on every repeat occurrence.
4. **Summary counts** — total links, unique links, and counts per verdict, shown as clickable chips that filter the table.
5. **Filterable results table** — rows show verdict badge, URL (truncated, full in title), reason tags, link text, occurrences, and a per-link Copy button; filter chips: All / OK / Suspicious / Broken / Local / Duplicates.
6. **Live reachability check (optional)** — "Check live" per row and "Check all live" for the whole table; uses `fetch(url, {mode:'no-cors'})`. An opaque response means "reachable — status hidden by browser CORS"; a rejected fetch means "unreachable (network/DNS error)". The page never claims a status code it cannot see, and copy states this plainly.
7. **Sample + Clear** — "Load sample HTML" fills the textarea with a small page containing one of each link type; "Clear" resets input, results, and summary.
8. **Honest limits note** — a short paragraph under the results explaining what client-side checking can and cannot prove (no real status codes, no server-side redirects, CORS hides responses).

Out of scope: crawling a live site by URL, following redirects, checking link text SEO, batch export (CSV/JSON), saved history.

## Design

- Page structure top to bottom: nav (`← Lab` / `Shipwright Studio`), eyebrow "Lab · App", `h1` "Link Checker", definition paragraph ("Link Checker is a free online tool that ..."), input card (textarea + mode hint + buttons: Check links / Load sample / Clear), summary chips card (hidden until a check runs), results card (filter chips + table), live-check note card, "What this check can and cannot prove" explainer, footer ("Built by Shipwright Studio" + link back to `/ideas/`).
- Visual treatment: studio dark aesthetic (`#0a0c0f`, Fraunces headings, brass `#d2a24c`); verdict colours — OK green `#5cb85c`, Suspicious amber `#d2a24c`, Broken red `#e06c5a`, Local muted blue-grey `#7aa2c4`; table rows on `#0d1014` with `#1c2128` borders; badges are small pills.
- States: empty — before a check, results area shows "Paste HTML or URLs, then press Check links"; active — checking runs synchronously and renders immediately; success — summary + table with counts; error — empty input or no links found shows a friendly inline message ("No links found — paste some HTML or URLs"); live-check per-row status updates in place ("checking…" → "reachable" / "unreachable").
- Mobile: textarea full width; table scrolls horizontally inside its card; filter chips wrap; buttons ≥44px tap targets.

## Acceptance criteria

1. Pasting the sample HTML finds every link in it and classifies each correctly: `javascript:` → broken, IP host → suspicious, shortener → suspicious, `http:` → suspicious, anchor-only and relative → local, plain `https:` → OK, empty href → broken, duplicate URLs counted and flagged.
2. URL-list mode treats each non-empty line as one link and classifies it the same way.
3. Summary counts equal the table contents, and each filter chip shows exactly the matching rows.
4. The live check never reports a status code: an opaque fetch resolves to "reachable — status hidden by browser CORS", a rejected fetch to "unreachable".
5. The page has exactly one `h1`, a unique title/description, canonical link, definition paragraph, and `WebApplication` JSON-LD; no external JS dependencies; no email addresses or secrets.

## Implementation notes

- Extraction regex (case-insensitive): `<a\b[^>]*?\bhref\s*=\s*(?:"([^"]*)"|'([^']*)'|([^\s>]+))` — plus a fallback that grabs bare `https?://…` URLs from plain text when no `<a>` tags are present. `href` present-but-empty counts as a link with an empty value (broken), distinct from no `href` attribute at all (not a link).
- Classification order matters: check scheme first (dangerous → broken), then parse failure (broken), then empty (broken), then anchor/relative (local), then other schemes (`tel:`, `ftp:` → other; any other non-web scheme such as an email link falls through to the generic "Unusual scheme" → other branch), then host checks (IP, punycode, shortener → suspicious), then `http:` (suspicious), then tracking params (suspicious), else OK. The literal email-link scheme string must not appear anywhere in the shipped file (repo rule: no email-link scheme on the site) — email links are therefore classified by the generic branch, never by a named entry, and the sample HTML uses a `tel:` link instead.
- Shortener list (v1, common): `bit.ly`, `tinyurl.com`, `t.co`, `goo.gl`, `ow.ly`, `is.gd`, `buff.ly`, `rb.gy`, `cutt.ly`, `shorte.st`, `adf.ly`, `rebrand.ly`, `s.id`, `lnkd.in`.
- Tracking params: any query key starting `utm_` plus `fbclid`, `gclid`, `gclsrc`, `msclkid`, `mc_cid`, `mc_eid`, `igshid`, `_ga`, `yclid`, `dclid`.
- IP host: `/^(?:\d{1,3}\.){3}\d{1,3}$/` on the hostname (plus `[::1]`-style bracketed IPv6 via `hostname.includes(':')`).
- Pure functions (extracted so they can run under node): `extractLinks(input)` → array of `{url, text, line}`; `classifyLink(raw)` → `{verdict, reasons[]}`; `analyse(input)` → `{links, summary, duplicates}` — node-tested with known cases (see Acceptance criteria 1).
- Live check: `fetch` with `{mode:'no-cors', redirect:'follow', cache:'no-store'}` and a 10 s `AbortController` timeout; `response.type === 'opaque'` → reachable-hidden; rejection → unreachable. Never read `response.status` for an opaque response (it is 0 and meaningless).
- Guard the DOM wiring so the script is requireable under node: pure functions at the top, `if (typeof module !== "undefined" && module.exports)` export at the bottom, DOM code inside `if (typeof document !== "undefined")`.
