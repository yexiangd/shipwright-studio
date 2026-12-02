# Break Reminder — build spec

- **Slug:** `break-reminder`
- **Title:** Break Reminder
- **Tagline:** Gentle nudges to stand up — concept and timer demo.
- **Idea:** break-reminder, category `extension`, priority 34
- **Status:** spec written 2026-12-02; implementation follows this spec exactly.

## Concept

Break Reminder is an interactive concept demo for a browser extension that watches how long you have been sitting and gently nudges you to stand up and move before stiffness and fatigue set in. Instead of a blaring alarm, it offers a calm full-screen break moment: a short stretch routine, a breathing pause, and a quiet return to work — so the break feels like a reward, not an interruption. It is aimed at desk workers, writers, and developers who lose track of time in deep focus and want healthier workdays without an app nagging them. The demo below is a working timer with the same gentle tone: the real extension would run in the background, detect when you have been idle or active too long, and suggest breaks at the right moment.

## Feature list (MVP, priority order)

1. **Work interval presets + custom minutes** — preset buttons (20 / 25 / 45 / 60 min) plus a custom minutes input (5–180, validated). The selected interval drives the countdown. (Highest priority.)
2. **Break length presets** — 1 / 5 / 10 min choices for how long the break lasts; the break countdown uses the chosen length.
3. **Start / pause / reset controls** — start begins the work countdown, pause freezes it, reset returns to the configured interval. State changes are announced in a status line (aria-live).
4. **Live countdown with progress ring** — an SVG progress ring around the remaining time (mm:ss), updating every second, with the ring draining as the interval runs; a linear progress bar is the fallback rendering for narrow screens.
5. **Break screen with stretch suggestions** — when the work interval ends, the timer flips to a gentle break view: a rotating list of 8 micro-stretches, each with a one-line instruction and a "next stretch" button; the break timer counts down alongside; a soft chime plays (if sound is on) and a browser notification is requested (gracefully, never blocking).
6. **Snooze (+5 min) and "Take break now"** — snooze adds 5 minutes to the current work countdown; "Take break now" jumps straight to the break screen at any time.
7. **Session stats persisted in localStorage** — breaks taken today, current streak (consecutive days with ≥1 break), and total focus minutes today; stats survive a page refresh and reset per calendar day; a "clear stats" link resets them.
8. **Sound toggle + Notification permission** — a gentle WebAudio chime (no audio files) that can be toggled on/off; a "Enable notifications" button requests `Notification` permission and reports the outcome (granted / denied / unsupported) without ever breaking the page.
9. **"How the extension would work" explainer** — a short section below the timer: idle detection, smart scheduling (never interrupting a call or a full-screen video), do-not-disturb hours, and a note that this page is a concept demo/timer.

### Out of scope (this version)

- No real browser extension code, no `chrome.*` API calls, no installation.
- No server, accounts, or sync — stats live only in this browser's localStorage.
- No activity tracking or idle detection in the demo (the concept section describes it; the timer is manual).
- No custom stretch images or video; stretches are text-only with simple instructions.
- No Pomodoro-style cycle logic (no automatic long breaks after N cycles).

## Design

### Page structure (top to bottom)

1. Header/nav — "Shipwright Studio" / "Lab" (house pattern).
2. Eyebrow "Lab · App", `h1` "Break Reminder", definition paragraph (quotable, "Break Reminder is a free online tool that …").
3. **Timer card** — the progress ring with the countdown in the centre, phase label ("Focus" / "Break" / "Paused" / "Ready"), the current stretch name while on break, and the Start / Pause / Reset controls.
4. **Settings card** — work-interval presets (20 / 25 / 45 / 60) + custom minutes input, break-length presets (1 / 5 / 10), sound toggle, notification button, and the Snooze (+5 min) / Take break now buttons.
5. **Break screen (inside the timer card)** — shown only during a break: the current stretch (name + one-line instruction), "Next stretch" button, break countdown, and an "End break early" button.
6. **Stats card** — breaks taken today, current streak (days), total focus minutes today, with a small "Clear today's stats" link.
7. **Explainer card** — "How the extension would work" (4 numbered steps: idle detection, smart scheduling, do-not-disturb hours, gentle nudges) + a note that this page is a concept demo and timer, not an installed extension.
8. Footer — "Built by Shipwright Studio · More Lab experiments" (house pattern).

### Key interactions and states

- **Ready state:** ring full, countdown shows the configured interval, phase label "Ready", Start enabled, Pause disabled.
- **Focus state:** countdown ticks down each second, ring drains, phase label "Focus", Pause and "Take break now" enabled; changing presets while running applies to the next interval (announced in the status line).
- **Paused state:** countdown frozen, phase label "Paused", Start resumes (label becomes "Resume").
- **Break state:** timer card switches to the break view — stretch card visible, break countdown ticking, chime plays once (if sound on), notification attempted (if permission granted); "End break early" returns to Ready and records the break as taken.
- **Snooze state:** +5 min is added to the remaining work time and announced ("Snoozed — 5 more minutes of focus"); works only during a focus interval.
- **Error/validation state:** custom minutes outside 5–180 shows "Enter 5–180 minutes." and keeps the previous value; Notification denied shows "Notifications are off — the timer still works, you'll just see the break screen here."; sound toggle is a simple on/off with no failure mode.
- **Stats state:** completing a break increments "breaks today" and adds the completed focus minutes to the total; the streak increments the first time a break is completed on a new calendar day.

### Visual treatment

Studio aesthetic: dark `#0a0c0f` background, `#101318` panels, `#1c2128` borders, Fraunces serif headings, brass `#d2a24c` accents, generous whitespace. The progress ring is a thin brass arc on a dark track; the countdown numerals use Fraunces in a large size. The break view softens the palette (brass ring, calmer copy) and the stretch card is a bordered panel with the stretch name in serif. UI text uses the system sans stack. No external images.

### Mobile considerations

- Below 640px: the ring shrinks (180px), preset buttons wrap, the settings card stacks vertically, and the stretch card keeps a comfortable tap target for "Next stretch". Countdown and controls remain fully usable by tap; the progress ring keeps its SVG rendering (no fallback bar needed — the ring scales).

## Acceptance criteria

1. A user can pick a work interval (preset or custom 5–180 min) and a break length, then start a live countdown that ticks every second with a draining progress ring.
2. When the work interval ends, the page switches to a break view showing a stretch suggestion, a break countdown, and a chime/notification attempt that never breaks the page when denied or unsupported.
3. A user can snooze (+5 min) during focus, take a break early, and end a break early; each completed break updates the persisted stats (breaks today, streak, focus minutes).
4. Stats survive a page refresh (localStorage) and roll over to a fresh day when the calendar date changes.
5. The page passes the house SEO checks: one `h1`, unique title/description, canonical link, WebApplication JSON-LD, no `mailto:`/emails/secrets, and all internal links point to real pages (`/` and `/ideas/`).
