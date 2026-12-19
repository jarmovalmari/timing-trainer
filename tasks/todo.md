# UI Redesign: Settings Menu + Clean Main View

## Summary
Replace the `?` help icon with a gear icon that opens a dropdown menu. Menu items (Metronome, Microphone, Audio, Help) each open a settings popover to the left. Move all non-essential settings sections out of the main content area. Relocate time signature inline before the pattern (standard notation style). Make notes larger and remove beat separators/labels between quarter notes.

## Steps

### 1. Settings Dropdown + Popovers (CSS + HTML + JS)

**HTML changes:**
- Replace `.help-icon` (`?`) with a gear SVG icon (same positioning)
- Add a dropdown menu element anchored top-right below the gear icon:
  - 4 items: Metronome, Microphone, Audio, Help
  - Clicking gear toggles dropdown open/close
  - Clicking outside closes it
- Add 3 settings popover containers (positioned to the left of the dropdown):
  - `#settingsMetro` — receives Click mode, Grid config, Mute controls
  - `#settingsMic` — receives Input selector, Mic level bar, Threshold/Window sliders
  - `#settingsAudio` — receives Mode toggle, Calibrate button, Volume slider, Latency controls
  - Help item opens the existing help modal (no popover needed)

**CSS:**
- `.settings-icon` — 28×28 gear icon button, same position as current help icon
- `.settings-menu` — dropdown, position:absolute, right:0, top:100%, z-index:70
- `.settings-popover` — positioned to left of menu, z-index:70, rounded card with surface bg
- Backdrop click-to-close behavior

**JS:**
- `toggleSettings()` — open/close the dropdown
- `openSettingsPanel(name)` — shows the relevant popover, hides others
- `closeSettings()` — closes everything
- Click-outside handler

### 2. Move Sections into Settings Popovers

**Remove from main `.app` container:**
- The entire `<div style="display:flex; gap:12px;">` wrapper (Time + Click sections)
- The Audio Output `<div class="section">` (lines 293-313)
- The Microphone `<div class="section">` (lines 314-335)

**Move into settings popovers:**
- **Metronome popover**: Click mode dropdown, grid config, mute controls
- **Microphone popover**: Input selector, mic level row, thresh slider, window slider
- **Audio popover**: Mode toggle, calibrate button, volume slider, latency row

### 3. Remove BPM Presets + "BPM" Label

- Delete `<div class="bpm-presets">...</div>` and its contents (lines 238-242)
- Delete `<div class="bpm-label">BPM</div>` from the BPM display
- Delete `.bpm-presets`, `.bpm-preset` CSS rules

### 4. Time Signature → Inline Before Pattern

**In `renderPat()`:**
- For the first measure (mi === 0), instead of the numeric measure label, render a time signature display: top number stacked over bottom number (like standard notation)
- This replaces the `measure-label` for measure 1 only
- Make it tappable: `onclick` opens a small popover with +/- controls for top and bottom values
- Subsequent measures keep their numeric label

**CSS:**
- `.ts-inline` — stacked time sig display (mono font, vertically stacked numbers)
- `.ts-popover` — small floating popover with +/- controls, positioned near the time sig

### 5. Pattern Visual Improvements

**Remove beat separators between quarter notes:**
- In `renderPat()`, only add `.beat-sep` when the note subdivision warrants it (not between regular quarter notes in 4/4). Specifically: skip beat seps when all notes in the current beat group are a full beat (dur >= 24).

**Remove numbers under notes:**
- In `renderPat()`, stop creating the `.note-label` element entirely (lines 861-871)

**Make notes taller:**
- Increase `.note-sym` height from 36px → 48px
- Increase SVG render size from 28×36 to 32×44
- Update `svgN()` defaults and all render calls
- Update `.beat-sep`, `.bar-line`, `.bar-line-double` heights accordingly (46px → 58px)
- Update `addBeamOverlays()` calculations: `noteSymH = 48`, recalculate `svgTopInSym`

**Correct width/height ratio:**
- The SVG viewBox is `0 0 32 40`. At 32×44 rendered size, the aspect ratio is close. Adjust if needed to match traditional engraving proportions.

### 6. Final Cleanup + Test

- Remove orphaned CSS for deleted sections
- Test all settings popovers open/close correctly
- Test pattern renders correctly with taller notes, no beat seps between quarters, no labels
- Test time signature tap-to-edit works
- Verify GO/STOP button remains accessible at all times
- Check for console errors

---

## DialKit demo (2026-09-07)

**Goal:** show what DialKit (live parameter panels, `dialkit@2.0.0`) makes possible, in this project's own domain.

- [x] Identify the library (joshpuckett/dialkit — npm, MIT), read README + vanilla adapter type defs
- [x] Vendor `dist/vanilla/{browser.global.js,styles.css}` into `demo/vendor/dialkit/` (works offline, no build step)
- [x] Build `demo/dialkit-timing-lab.html`: pulse ring + hit-accuracy meter + grading engine, every number driven by DialKit
- [x] Cover the control surface: sliders, toggles, color, text, select, spring, easing, XY pad, folders, actions, shortcuts, presets, persistence
- [x] Verify in-browser (see review)
- [x] `demo/README.md` documenting features, wiring, and how to refresh the vendored files

### Review

Three panels — Pulse, Judgment, Transport — with `persist: true`, so tuned values and saved
versions survive a reload. The grading windows (`windows.perfect`, `windows.good`, in ms) are the
point of the demo: they're the real grading logic, editable while the clock runs.

Verified in the browser pane (clean console, no errors or warnings):

- panel → app wiring: clicking Trail's *Off* radio flips `trail`; `setValue('windows.perfect', 65)`
  re-grades a +40 ms hit from LATE to PERFECT and widens the meter zone
- grading: 0 ms → PERFECT, +30 → LATE, −45 → EARLY, +120 → MISS, with panel colors applied
- keyboard shortcut: tapping **T** toggles the trail control
- clock: 96 bpm 1/4 → 625 ms/pulse; 160 bpm 1/16 → 94 ms/pulse
- XY pad moves the readout, select switches badge/meter/both, text renames the praise word
- actions: Reset stats and Simulate 8 hits (8 hits, streak 8, avg 19.4 ms)
- persistence keys present: `dialkit:pulse`, `dialkit:judge`, `dialkit:transport`

Bugs found and fixed while building:

1. Panel subscriptions fire synchronously inside `createDialKit`, so the first `paint()` ran before
   the scene consts existed (TDZ `ReferenceError`) — gated behind a `ready` flag.
2. Clock ran on `requestAnimationFrame`, which pauses in a backgrounded tab — moved to
   drift-corrected `setTimeout` with re-anchoring; rAF now only integrates the spring.
3. `windows.good` and `windows.perfect` move independently, so `perfect` could exceed `good` and
   overflow the meter — clamped via a single `win()` accessor.
4. Simulated hits were timestamped from click time, not the beat, and a throttled timer distorted
   them — split `deviation(at)` from `applyHit(dev)` so the simulation decides its own offsets.

---

# Free Play mode — phase 1 (live analyzer)

Separate full-screen view, minimal: big live rushing/dragging readout + scrolling hit chart + only the
needed controls. Pattern mode stays unchanged.

- [x] Mode switch Pattern | Free (header of both screens), persisted (`tt_mode`)
- [x] Free Play screen: tempo (− / number / + and slider), grid (♩ ♪ ♬ ³), click On/Off, precision chip
- [x] Engine: own click scheduler (accent on bar start); grid = t0 + k·step; offset vs nearest grid point
      with latency compensation; click Off = one-bar count-in then silence
- [x] Hit detection: reuse `detPoll` (same as Pattern mode / calibration), speaker blanking, grid-scaled lockout
- [x] Readout: rolling mean of last 8 hits → "In the pocket" / "Rushing" / "Dragging", coloured by precision window
- [x] Chart: last ~6 s scrolling, late up / early down, green ±window band, beat + bar lines
- [x] Transport GO/STOP dispatch by mode; calibration-first flow returns to Free Play; wake lock
- [x] Verify in browser with synthetic hits; push

Later phases: gap click (N on / M off) · tempo tracking without click · instrument training + focus filters

## Review — phase 1
Verified in the browser with synthetic drum hits through a real AnalyserNode (latency 0):
readout went Rushing −12 → In the pocket −2 → Dragging +10 as planned; each hit measured within
~1 ms of its planned offset (constant bias, removed by calibration). Chart freezes on STOP; mode,
grid, click and tolerance persist; switching modes stops whatever is running; console clean.

# Free Play — phases 2 + 3

- [x] Click chip cycles: Click on → Gap 1:1 → Gap 1:3 → Gap 2:2 → Gap 4:4 → No click (persisted)
- [x] Gap click: grid keeps the true tempo through silent bars; silent bars shaded in the chart;
      readout compares "with click" vs "in the gap" offsets (the internal-clock number)
- [x] No click: one-bar count-in, then a tempo tracker (least-squares fit of hit times vs grid
      index over the last 16 hits) → big readout in BPM, Steady / Speeding up / Slowing down
      judged by drift per bar vs the precision window; dots = evenness vs your own pulse;
      beat/bar lines follow the tracked pulse
- [x] Verify with synthetic hits (gap drift, accelerating tempo), push

## Review — phases 2 + 3
Browser, synthetic hits through a real AnalyserNode:
- Gap 1:3 @120, silent bars planned −6/−12/−18 ms → measured −5/−11/−17 (constant +1 ms bias);
  32/32 hits; readout "with click +1 ms · in the gap −11 ms". Silent bars shaded in the chart.
- No click @100, 8ths with rests, ramp to 104 BPM: 100.2 "Steady" → 101.8 → 103.7 → 104.0
  "Speeding up". Fit over 16 hits lags a tempo change by ~2 s (smoothing, intended).

# Free Play — phase 4: instrument training + focus

- [x] Fingerprint: 1024-sample Hann FFT from the onset (captured ~24 ms after the hit) → energy in 15
      log-spaced bands (30 Hz–16 kHz)
- [x] Training overlay: kick ×8 → snare ×8 → hi-hat ×8, auto-advancing; stored per device (`tt_kit`)
- [x] Classifier: per-band scaling + per-instrument templates; each hit decomposed with non-negative
      least squares over the templates → multi-label (kick + hat on one hit)
- [x] Built-in feasibility test after training: leave-one-out accuracy per instrument + synthetic
      combined hits; shown to the user with a warning if weak
- [x] Focus row in Free Play: All · Kick · Snare · Hat · Backbeat (snare on beats 2 & 4) · ⚙ train;
      readout + chart show only focused hits (others faint grey)
- [x] Verify with synthetic kick/snare/hat sounds; push

## Review — phase 4
- Synthetic kits (3 seeds): single hits 115–120/120 exact; kick+hat 39–40/40; kick+snare 39–40/40;
  snare+hat 32–34/40 (soft hat under loud snare is the weak spot — snare is still found).
- Bugs found while testing and fixed: (1) presence by share of total energy hid kicks under snares →
  share × own-band dominance; (2) combined hits took the earliest drum's time for every drum →
  per-drum band-limited onset with training-measured filter delay; (3) Hann window weighted a
  late second drum differently than in training → false "snare" on kick flams → flat-top Tukey 2048.
- Browser groove (hat on time, kick +12, snare −10): Kick +12.5, Snare −8.9, Backbeat −8.9,
  Hat +0.8 — all within ~1 ms of plan. Console clean.
- Untested on real hardware: accuracy depends on the user's kit/mic/room — the trainer reports it.
