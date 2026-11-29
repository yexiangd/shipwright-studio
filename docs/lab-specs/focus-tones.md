# Focus Tones — Build Spec

- **Slug:** `focus-tones`
- **Title:** Focus Tones
- **URL:** `/lab/focus-tones/`
- **Seed tagline:** "Binaural beats and ambient drones for deep work."

## Concept

Focus Tones is a free online sound generator for deep work: it plays binaural beats — two slightly different tones, one in each ear — layered over a soft ambient drone, so the listener can settle into a focused session with nothing to install and nothing recorded. Pick a preset for the mental mode you want (deep focus, creative flow, calm, alert), set a session timer, and press play. It is for people who work with headphones on and want a steady, unobtrusive sound bed for a 25–90 minute stretch of concentration.

## Feature list (MVP, in priority order)

1. **Binaural beat engine** — two oscillators, one per ear via a `ChannelMergerNode`; carrier frequency slider (100–400 Hz, default 200 Hz) and beat frequency slider (1–30 Hz, default 10 Hz). Left = carrier − beat/2, right = carrier + beat/2; sliders update the live oscillators.
2. **Beat presets** — four one-tap presets: Deep Focus 10 Hz (alpha), Creative Flow 6 Hz (theta), Calm 4 Hz (delta), Alert 18 Hz (beta). Each sets the beat slider and shows its band name. Honest note on the page: cognitive effects of binaural beats are not medically proven — the tool is a sound generator, not a medical device.
3. **Ambient drone layer** — a toggleable low drone: two detuned sine oscillators (55 Hz and 55.5 Hz) plus a brown-noise buffer through a lowpass filter (240 Hz), with its own volume slider. Independent of the binaural layer — either layer can run alone.
4. **Session timer** — presets 25 / 50 / 90 minutes plus a custom-minutes input (1–180). Shows remaining time counting down; at zero the master gain fades out gently over 10 seconds, then a soft completion chime (two quiet sine notes) plays and playback stops.
5. **Master controls** — Play/Pause button, master volume slider, per-layer volume sliders (binaural, drone), elapsed-time display, and remaining-time display. Space bar toggles play/pause. AudioContext is created and resumed only on the Start gesture.
6. **Live readout** — shows the exact left/right frequencies (e.g. 195 Hz / 205 Hz) and the current beat band, updating as sliders move.
7. **Headphone reminder** — a short note that binaural beats only work with stereo headphones (one tone per ear); a "headphone check" hint if the user has no headphones is out of scope, the note suffices.

Out of scope: recording or downloading audio, saved sessions / accounts, guided meditation voice tracks, isochronic tones, mobile-app packaging.

## Design

- Page structure top to bottom: nav (`← Lab` / `Shipwright Studio`), eyebrow "Lab · App", `h1` "Focus Tones", definition paragraph ("Focus Tones is a free online tool that ..."), master control card (Play/Pause, master volume, elapsed + remaining time), beat preset buttons row, carrier + beat sliders card with live L/R frequency readout, drone layer card (toggle + volume + description), session timer card (25/50/90 presets + custom minutes + status line), "How it works" card (what binaural beats are, the honest-effects note, headphone note, everything-generated-live note), footer ("Built by Shipwright Studio" + link back to `/ideas/`).
- Visual treatment: studio dark aesthetic (`#0a0c0f`, Fraunces headings, brass `#d2a24c`); active preset / playing state in brass; sliders brass accent; calm, uncluttered cards with generous whitespace.
- States: empty — before first play, Play button starts the audio graph; active — playing, elapsed time ticks, sliders live-update tones; success — timer ends: gentle fade-out, soft chime, "Session complete" status; error — no WebAudio support shows a friendly message instead of the controls.
- Mobile: sliders full-width, large tap targets (≥44px), preset buttons wrap, timer presets stack.

## Acceptance criteria

1. Carrier 200 Hz + beat 10 Hz produces exactly 195 Hz left and 205 Hz right (verified in node tests); changing either slider updates both frequencies live.
2. Each preset sets its documented beat frequency and band: Deep Focus 10 Hz alpha, Creative Flow 6 Hz theta, Calm 4 Hz delta, Alert 18 Hz beta.
3. The session timer counts down second by second and reaches 0 exactly; at zero the master gain fades to silence over 10 s and the completion chime plays once.
4. The drone layer (detuned oscillators + brown noise) can run alone, with the binaural layer off, and has independent volume.
5. The page has exactly one `h1`, a unique title/description, canonical link, definition paragraph, and `WebApplication` JSON-LD; no external JS dependencies; no email addresses or secrets; audio starts only on a user gesture.

## Implementation notes

- Audio graph: `ChannelMergerNode(2)` — left oscillator → merger input 0, right oscillator → input 1; merger → binaural gain → master gain → destination. Drone: two sines (55 Hz, 55.5 Hz) + brown-noise buffer source through a lowpass (240 Hz) → drone gain → master gain. Master gain → destination (no analyser needed).
- Pure functions to extract and node-test: `beatFreqs(carrier, beat)` → `{left, right}` (left = carrier − beat/2, right = carrier + beat/2), `PRESETS` table with beat Hz and band for each of the four presets, `fmtTime(seconds)` → `"MM:SS"`, `fadeAt(t, start, duration)` linear fade value 0→1 with clamped endpoints, `tickRemain(remain)` → `remain − 1` reaching exactly 0.
- Fade-out: `master.gain.setTargetAtTime(0.0001, ctx.currentTime, 3)` over ~10 s (setTargetAtTime reaches ~99% in ~5 time constants, so τ=2 gives a ~10 s audible fade); chime: two sine oscillators (880 Hz then 660 Hz) at low gain, 0.8 s each, staggered.
- Timer: `setInterval` 1 s, decrement remaining; when it hits 0, clear interval, start fade, schedule chime + stop at fade end. Custom minutes input clamps to 1–180.
