# Lessons Learned

## Timing Trainer Project

### Don't add detection complexity that breaks proven simple detection
- The energy spike detection (for ANC headphones) seemed like a good idea but introduced a cascading chain of bugs: baseline bootstrap deadlock, phantom hits, 150ms timing offset, broken calibration
- The re-arm condition went from simple OR (`peak < threshold || timeout`) to AND+OR (`(peak AND energy) || timeout`), making re-arm dependent on the ML timeout in practice
- **Rule**: When adding a secondary detection pathway, make it purely additive — it should never make the existing pathway stricter or change its re-arm logic
- **Rule**: If a simple workaround exists (mic selector), prefer it over complex signal processing changes

### Always route audio through a master gain node
- Without a master gain, scheduled Web Audio oscillators play even after "stop" because they're already in the audio scheduler
- A master gain node at gain=0 instantly silences everything
- **Rule**: Create a master gain node at audio init time and route ALL output through it

### Test each detection change against the previous version's calibration
- The 150ms offset was exactly the ML (max lockout) value — dead giveaway that re-arm was always hitting the timeout
- **Rule**: After any detection logic change, run calibration and compare the offset value to the previous version. If it matches a hardcoded constant (ML, MR), the detection logic has a bug

### Don't let monitoring loops mutate detection state
- The mic meter (25ms interval) was calling `isHitDetected()` which updated `energyBaseline` — same shared state used by the 3ms hit detection loop
- Two loops updating the same decaying average at different rates = unpredictable behavior
- **Rule**: Monitoring/display loops should be read-only (getPeak only). Only the active detection loop should mutate state.

### SVG elements need setAttribute for className
- `element.className = 'value'` doesn't work on SVG elements because they use `SVGAnimatedString`
- **Rule**: Always use `element.setAttribute('class', 'value')` for SVG elements

### Don't add animations to precision-critical UI elements
- User explicitly rejected a "pop" animation on hit marker dots — they want the dot to appear instantly with zero visual embellishment
- For timing-sensitive feedback, any animation (even perceptual tricks) feels like latency or distraction
- **Rule**: Hit dots, timing indicators, and detection feedback must be instant display:block/none. No transitions, no keyframes, no scale effects.

### Solo project — skip PRs, push directly
- This is a solo project. Don't create PRs — just commit and push to main directly.
- **Rule**: When asked to commit/push, push straight to main. No branches, no PRs, no extra ceremony.

### Absolute-level re-arm thresholds never fire in real rooms
- The detector re-armed only when level fell below 30% of threshold (~3.6/128) — below a typical room noise floor, so re-arm always came from the timeout while the drum still rang, and it fired again (37 ghost hits for 44 real ones in simulation)
- Amplitude alone can't separate a restrike from ringing; a new hit can even lower the level for a moment through phase cancellation
- **Rule**: Trigger hits on a *rise* (attack/high-frequency energy, or level ×1.5 over a tracking floor), never on absolute level alone
- **Rule**: Before claiming a detection change works, run it against synthetic ringing drums (snare + click-less kick, fast tempos, timer stalls) and count misses, doubles, and jitter against the previous version

### Phones keep stale copies of the app — bump the build on every push
- User reported "still the old dots, no results" after two pushes: GitHub Pages sends max-age=600 and
  home-screen web apps hold cached pages, so the phone never got the new version
- The page now has `<meta name="tt-build">`; on open/return it fetches itself fresh and reloads once if the
  build differs. This only works if the number changes.
- **Rule**: Bump `tt-build` (date.N) in index.html in every commit that will be pushed. The build shows in Help.

### Timing curves must show the grouping, not the outliers
- User: the Free Play bell curve was "very wide" even when their grouping was tight. Width came from plain
  mean/σ, so one stray hit among 12 (or a few per session) roughly tripled σ and shifted the centre
- Now `fpCore()` keeps hits within median ± 3 robust σ (MAD) and the curves, centre line, big number and σ
  are computed from those; strays are only counted ("(n strays)"). On-time % still counts every hit
- **Rule**: Any "how am I playing" summary (average, spread, curve) uses robust core statistics, never raw
  mean/σ. Test it with a tight group plus a few wild hits

### Curves: height = how many hits landed there, never normalised to the peak
- User: curves still "very wide", live looked all over the place while the result said in the pocket.
  Each curve was scaled to full lane height, so a loose grouping looked as big as a tight one, and a
  fitted Gaussian showed a guess instead of the hits
- **Rule**: Show distributions as a density of the actual hits on one fixed scale (share of hits),
  same scale live and after STOP, so tight = tall + narrow and loose = low + flat

### "The visual is wide" can be the measurement — test the whole pipeline, with flams
- Detector-only tests (σ 0.1 ms) hid that a snare + hi-hat a few ms apart gave the snare the hat's
  time (σ 5.8 ms in a groove). Real drummers never hit two drums at exactly the same instant
- **Rule**: Verify timing changes with a synthetic GROOVE through detector → recognition → per-drum
  timing, drums with independent human offsets, ringing drums and a cymbal wash; report σ and 5–95%
  span per drum, phantom hits, false labels — compared with the live build

### Recognition tests need sympathetic sound, and "also heard" counts as wrong
- User: the bass drum also triggers the snare. The synthetic kick had no snare-wire rattle and the
  self-test passed a kick labelled kick+snare, so it scored 100%
- **Rule**: Simulate drums that set each other off (rattle, phone mic, hits softer/harder than the
  learned ones), score extra labels as errors, and compare with the live build on fresh random hits
- **Rule**: When recognising more hits, recheck timing spread: a drum that can't be timed is better left out

### A page without sound is throttled when another window covers it
- Free Play is safe because its click is audible; a silent mode gets 1 timer tick per second and
  misses most hits
- **Rule**: Any mode that listens without playing sound must be driven by a Worker tick (fpTicker),
  and be tested with the page hidden
- **Rule**: The built-in browser pane never reports hidden. Use headless Chrome with a second tab in
  front, and AudioContext sinkId 'none' (without a sound device the audio clock stays at 0)
