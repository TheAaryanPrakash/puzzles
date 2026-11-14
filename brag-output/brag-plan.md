# Brag Plan: Sansita's Puzzles

## What is this app?
An invite-only daily puzzle site built as a birthday gift: 14 original, from-scratch daily puzzle
games (Wordle, Quordle, Spelling Bee, Digits, Sudoku, Mini Sudoku, Connections, Mini Crossword,
Worldle, Zip, Flagle, Globle, Travle, States) plus a 15th bonus "just for fun" chess game, all
sharing one puzzle-per-day ritual, one Hub, streaks, a spoiler-free share button, and a friends
board — for one small invite-only group of friends.

## The angle
The whole pitch is consolidation: instead of bookmarking fourteen different sites every morning,
every game lives on one Hub as a single bento grid of tiles. The video's spine is literally that
grid — the real `/` Hub screen, rendered with all 15 real game cards (icon, accent colour,
tagline) — rapidly populating tile by tile until the full board is on screen at once. That's the
"all in one place" claim, shown, not said.

## Hook (first 2-3 seconds)
Giant word-stack on black, Quicksand, pink accent: "WORDLE." → cut → "CONNECTIONS." → cut →
"SUDOKU." — three game names slammed in fast, rapid-fire, like a list that's about to get long.
Sets up the reveal: there's way more than three.

## Key moments (the middle)
- The Hub bento grid (real screenshot: `assets/images/hub-grid.png`) assembling — tiles for all
  15 games (Wordle, Quordle, Spelling Bee, Digits, Sudoku, Mini Sudoku, Connections, Mini
  Crossword, Worldle, Zip, Flagle, Globle, Travle, States, Chess) popping into place in fast
  sequence, each with its own real `hubAccent` colour flashing briefly before settling — ending on
  the full, real "0 / 14 solved today" grid, static, so it can be read as one object.
- A real gameplay beat: `assets/images/wordle-play.png`, an actual played guess ("CRANE" with a
  yellow C tile) from the real local build — proves it's a working product, not a mockup.
- The social hook, in the project's own words: the real Hub copy "Puzzle Pals leaderboard — You're
  #3 today with 0 points" and the README's own claim of a friends board that "shows how others did
  — only after you finish" (paraphrase allowed in VO, but the on-screen leaderboard line is real
  captured UI copy).

## Outro / punchline
Hub grid holds, pink glow, wordmark "Sansita's Puzzles" + tagline line "Every game. One place." +
`www.sansitalovespuzzles.xyz` (real `SITE_URL` from `src/config.ts`, already the one appended to
every in-app share summary — the site is meant to be linked).

## User flow worth showing
Entry → key action → result, condensed: open the Hub (see every game at once) → play one
(Wordle, a real coloured guess) → the result surfaces on the friends board / leaderboard
("You're #3 today"). This is the real screenshot set captured from the running local build
(`assets/images/hub-grid.png`, `wordle-play.png`); Hyperframes should use these as real images, not
recreate them from scratch, since pixel-accurate real UI is stronger than a redrawn approximation
here — except where the plan explicitly asks for a fast recreated name/colour flash of all 15
games (that part benefits from being type-driven, since it needs rapid, trimmed data, not a
cropped screenshot).

## Tone
- Preset: default
- Creative direction: warm, playful, a little proud — this is a birthday gift that turned into a
  real piece of software for one small friend group, not a startup pitch.
- Interpretation: comfortable pacing (4-5 scenes), room to read each game name, pink-on-black
  brand energy throughout, no corporate language, a soft/clean transition language (crossfade,
  wipe) matching the site's own `--brand-ease` cubic-bezier(0.22,1,0.36,1) motion feel.

## Format: landscape — 1920x1080
## Duration: 21 seconds

## Visual identity (from the project)
- Background: `#130b0e` (near-black, warm-pink-tinted, never pure grey)
- Accent: `#df497b` (brand pink), glow `#f986ac`, solid `#c5265b`
- Text: `#f5eaee` (fg), muted `#b899a3`
- Display font: "Quicksand" (the site's one font, everywhere, incl. in-game)
- Body font: "Quicksand"
- Strongest visual element: the Hub's bento grid of 15 real game tiles, each with its own
  `hubAccent` (per-game colours straight from each game's `meta.ts`):
  wordle `#367846`, quordle `#5144a7`, bee `#ebca47`, digits `#9c581c`, sudoku `#324b85`,
  mini-sudoku `#9b3b7b`, connections `#c8a641`, mini `#d4c4c9`, worldle `#2b735b`, zip `#e7a540`,
  flagle `#3b6ea5`, globle `#e46772`, travle `#356e82`, states `#be6d37`, chess `#ad1f42`.

## Share copy (draft)
"14 daily puzzles (+ chess, just for fun) — all in one place, one link, every morning. 🧩"

## Audio direction
- Role: warm, upbeat bed under a short, friendly voiceover; sparse SFX on tile pops
- Music: `happy-beats-business-moves-vol-1-by-ende-dot-app.mp3` (120 BPM, CC BY 4.0, Sascha Ende /
  ende.app — credit required), copied to `composition/assets/music/`
- Music treatment: starts at low presence under the hook, builds slightly into the grid-reveal
  beat section, ducks under the voiceover throughout, small swell for the outro logo card, fades
  out by the last frame
- Music cue guidance: preset read from
  `happy-beats-business-moves-vol-1-by-ende-dot-app.music-cues.md` (120.19 BPM). Strong cues in
  window: 16.02s, 17.02s, 17.52s, 18.02s, 18.52s, 20.02s. Use 1-2 of these for the outro
  card/logo-land beat only (the grid-reveal happens earlier, ~4-11s, outside the listed strong-cue
  window — use the dense beat grid there instead, ~0.5s apart, for tile pops). Restraint: this is
  `default` tone, not chaotic — lock only 1-2 moments, let the rest breathe with natural timing and
  VO pacing.
- Audio-reactive treatment: subtle — the pink glow behind the Hub grid / outro wordmark may
  breathe gently with music RMS; never a waveform or equalizer graphic.
- SFX posture: sparse. A soft card/tile pop per grid tile landing during the fast reveal (very
  short, low high-frequency risk since they repeat ~15 times quickly), one slightly bigger
  confirm-chime on the Wordle tile flip, nothing on the outro beyond the music swell.
- Audio-coupled moments: tile-by-tile grid reveal (pop per tile, snapped to the beat grid, not the
  VO); Wordle tile flip (match the real flip motion); outro logo land (small swell, maybe one
  strong-cue lock).
- Restraint rule: never let SFX or beat-locking fight the voiceover — VO is the priority audio
  layer from its first word to its last; duck music, not VO.

## Voiceover script
(Kokoro `af_heart`, generated to `composition/assets/voiceover.wav`; scene timings below flex to
match its actual rendered duration, per the skill's own rule — cut the script rather than stretch
past 25s if it overruns.)

> "Wordle. Connections. Sudoku. Spelling Bee — and a dozen more, plus a chess game just for fun.
> Fifteen games, a new puzzle every single day, all living in one place — for me, and for my
> friends. This is Sansita's Puzzles."

(~35 words, ≈15s spoken — leaves room inside the 21s runtime for the silent hook slam and the
final logo hold.)

## Storyboard

### Scene 1 — Hook — 2.5s
Three game names slam onto black, Quicksand, oversized, one after another, hard cut, no crossfade:
"WORDLE." → "CONNECTIONS." → "SUDOKU." Each gets ~0.7-0.8s hold (readable), pink `#df497b` text on
`#130b0e`.
Sequential/interaction: yes — 3 words, one by one, hard-cut rhythm (not a crossfade list).
Audio intent: a quick, curious opener — three small percussive hits, not yet "the drop."
Audio-coupled idea: a soft key/tick sound on each word landing.
Music: enters quiet under this, barely a pulse.
Transition mood: hard cut → Scene 2.

### Scene 2 — The reveal: "...and twelve more." — 1.5s
Text: "...and twelve more." (small, lands under where the big words were, a breath beat) — then
wipes to reveal the real Hub screenshot/grid starting to build.
Sequential/interaction: none (single line, quick beat).
Audio intent: the turn — this is where the joke resolves into the real claim.
Audio-coupled idea: a light whoosh/wipe transition sound.
Music: starts to build.
Transition mood: soft wipe → Scene 3.

### Scene 3 — The grid (centerpiece) — 7s
The real Hub bento grid (`assets/images/hub-grid.png`, or a faithful HTML recreation using the
exact tile copy/colours above if Hyperframes judges that renders more cleanly at video scale) —
all 15 tiles populate in fast sequence, left-to-right/top-to-bottom, each tile's real accent colour
bar flashing on as it lands (Wordle green, Quordle purple, Bee yellow, Digits rust, Sudoku blue,
Mini Sudoku magenta, Connections gold, Mini parchment, Worldle teal, Zip amber, Flagle blue,
Globle coral, Travle slate-teal, States orange, Chess crimson) — ends holding on the complete real
grid with its real header copy ("Hi, Sansita" · "0 / 14 solved today" · "Puzzle Pals leaderboard —
You're #3 today with 0 points") fully readable for the back half of the scene.
Sequential/interaction: yes — 15 tiles, one by one, fast (~0.3-0.4s apart), snapped to the dense
beat grid (beats ~0.5s apart at 120 BPM) — not readable as individual text at that speed, which is
fine: the viewer reads it as rhythm/density ("so many games"), then reads the full assembled grid
once it holds.
Audio intent: building energy, a little proud, like watching a board fill up.
Audio-coupled idea: soft tile-pop SFX per tile landing, beat-grid snapped.
Music: builds through this scene.
Transition mood: clean crossfade → Scene 4.

### Scene 4 — Play it / share it — 6s
Split beat: first half, the real Wordle screenshot (`assets/images/wordle-play.png`) — the yellow
"C" guess tile, a real played state, held ~2.5s (long enough to read as "a real game, not a mock").
Second half, the real leaderboard line reused/called out as its own card: "You're #3 today with 0
points" over the friends-board idea — read as "and everyone's doing it together."
Sequential/interaction: none within each half; one hard/clean cut between the two halves.
Audio intent: warmer, personal — this is the "my friends and I" beat.
Audio-coupled idea: a soft confirm chime synced to the Wordle tile's flip motion.
Music: steady, under the VO's back half.
Transition mood: clean crossfade → Scene 5.

### Scene 5 — Outro / punchline — 4s
The Hub grid returns, settled and glowing, pink `#f986ac` ambient glow breathing subtly with the
music. Wordmark "Sansita's Puzzles" in Quicksand, then "Every game. One place." underneath, then
`www.sansitalovespuzzles.xyz` as the final line. Hold on this card for the full width of the scene.
Sequential/interaction: wordmark → tagline → URL, three lines arriving in order, each held to the
readable floor (~0.8-1s each).
Audio intent: a settled, warm landing — the "ta-da," not a hard stop.
Audio-coupled idea: one small musical swell/outro hit, optionally beat-locked to one of the strong
cues in the 16-20s window if it falls naturally at the scene boundary.
Music: swells briefly, then fades to silence by the last frame.
Transition mood: soft crossfade in from Scene 4; hard stop/fade at the very end.

**Music mood for this video:** upbeat, warm, a little proud — business-casual energy kept playful
by the pink/black palette and the Quicksand type, never corporate.
**Audio summary:** quiet curious opener → gentle build through the grid reveal (tile pops on the
beat) → warm personal beat under the VO's second half → a settled musical swell under the outro
card, fading to silence. The voiceover is the lead vocal track throughout scenes 1-4; music ducks
under it and only comes forward briefly in the wordless outro hold.
