# Hyperframes Composition Brief: Sansita's Puzzles

## Objective
Create a short launch-style brag video for Sansita's Puzzles — an invite-only daily puzzle site
with 14 daily games plus a 15th bonus chess game, all on one Hub. The video must move through all
15 games quickly and land hard on "it's all in one place."

## Output
- Composition directory: `brag-output/composition/`
- Rendered video: `brag-output/brag.mp4`
- Format: landscape — 1920x1080
- Duration: ~21 seconds (flex to fit the generated voiceover; stay within 15-25s)

## Source Material
- Project root: `/Users/aaryan/Documents/Projects/Puzzles`
- Primary files read: `CLAUDE.md`, `README.md`, `src/config.ts`, `src/styles/brand.css`,
  `src/pages/Hub.tsx`, every `src/games/<id>/meta.ts` (15 games), live screenshots of the running
  local build (`/` Hub and `/wordle` with a real played guess)
- Product name: Sansita's Puzzles
- Tagline / strongest claim: "Every game. One place." (video-original line, grounded in the real
  single-Hub product shape — the README's own words are "Fourteen original browser puzzle games...
  shared by a small group of friends")
- Key UI or visual moment to recreate: the Hub's bento grid of 15 real game tiles (real screenshot
  provided at `composition/assets/images/hub-grid.png`) — icon, title, tagline, and each game's
  real `hubAccent` colour per tile
- Copy that must appear verbatim (real, captured from the running app or source):
  - "Wordle" / "Guess the word in 6 tries"
  - "Connections" / "Group the sixteen words into four"
  - "Sudoku" / "Fill the grid — every row, column and box, 1 to 9"
  - "Spelling Bee" / "Find words that use the center letter"
  - "0 / 14 solved today"
  - "Puzzle Pals leaderboard — You're #3 today with 0 points"
  - "www.sansitalovespuzzles.xyz" (the real `SITE_URL` from `src/config.ts`)
  - All 15 game titles + taglines listed in `brag-plan.md`'s "Visual identity" section, for the
    fast grid-reveal scene

## Creative Direction
- Tone preset: default
- Creative direction: warm, playful, a little proud — a birthday gift that became a real shared
  ritual for one small friend group. Not a startup pitch.
- Interpretation: comfortable pacing, 5 scenes, each beat given room to read; pink-on-black brand
  energy throughout; clean/soft transitions (crossfade, soft wipe), matching the site's own
  `--brand-ease` cubic-bezier(0.22, 1, 0.36, 1) motion feel; no chaotic hard cuts except the very
  opening 3-word slam, which is intentionally punchy.
- Angle: see `brag-plan.md` "The angle" — the whole pitch is consolidation. Fourteen+ different
  daily puzzle habits, one Hub. The video proves this by showing the real Hub grid fill up with
  all 15 games in quick succession, then holding on it as a single, complete, readable object.
- Hook: "WORDLE." → "CONNECTIONS." → "SUDOKU." slammed in fast, one at a time, then "...and twelve
  more." as the turn into the reveal.
- Outro / punchline: Hub grid glowing, "Sansita's Puzzles" wordmark, "Every game. One place.",
  `www.sansitalovespuzzles.xyz`.
- Avoid:
  - Generic SaaS language ("streamline your workflow," etc.)
  - Abstract filler visuals — every scene must reference a real game name, real tagline, real
    colour, or a real captured screenshot
  - Unrelated visual redesign — use the project's actual near-black/pink palette and Quicksand
    font, not a new look

## Visual Identity
- Background: `#130b0e`
- Text: `#f5eaee` (fg), `#b899a3` (muted)
- Accent: `#df497b` (brand pink), glow `#f986ac`, solid `#c5265b`, ring `#f47ba3`
- Display font: "Quicksand" (Google Fonts) — the project's single site-wide font
- Body font: "Quicksand"
- Visual references from the project:
  - `composition/assets/images/hub-grid.png` — real Hub screenshot, full 15-tile bento grid
  - `composition/assets/images/wordle-play.png` — real Wordle screenshot, a played guess row
  - `composition/assets/images/connections.png` — real Connections screenshot (optional/backup
    material if a second real-gameplay beat is useful; not required if scene 4 is already full)
  - Per-game `hubAccent` colours listed in `brag-plan.md`, for the fast grid-reveal scene if it's
    recreated in HTML/CSS rather than used as a static screenshot for that specific sub-beat (the
    15-tiles-landing-in-sequence motion needs to be driven by real data, not a cropped static PNG
    — Hyperframes should pick whichever approach renders most cleanly at video scale: animate the
    real screenshot image, or recreate the grid in HTML from the real tile data; use the real
    screenshots as-is for the scene-3 hold and the scene-4 Wordle/leaderboard beats either way)

## Storyboard
Use the full storyboard in `brag-output/brag-plan.md` as the creative contract. Scene summary:
1. Hook — 2.5s — "WORDLE." / "CONNECTIONS." / "SUDOKU." hard-cut slam
2. Turn — 1.5s — "...and twelve more." then wipes into the grid
3. Centerpiece — 7s — all 15 Hub tiles populate fast (real colours/icons/titles), holds on the
   complete real grid (readable: "Hi, Sansita" / "0 / 14 solved today" / leaderboard line)
4. Play it / share it — 6s — real Wordle played-guess screenshot, then the leaderboard line as its
   own beat
5. Outro — 4s — Hub glow, wordmark, tagline, URL

## Audio
- Audio role: warm bed under a lead voiceover, with sparse motion-matched SFX
- Audio arc: quiet curious opener → gentle build through the grid reveal (tile pops on the beat
  grid) → warm personal beat under the VO's second half → a settled musical swell under the outro,
  fading to silence
- Music: `happy-beats-business-moves-vol-1-by-ende-dot-app.mp3` (already copied to
  `composition/assets/music/`). CC BY 4.0 — credit "Music: Sascha Ende, ende.app (CC BY 4.0)"
  somewhere appropriate (share-copy.txt / video description, not necessarily burned into frame).
- Music treatment: enters low under the hook, builds into the grid-reveal scene, ducks under VO
  throughout, small swell for the outro, fades to silence by the last frame
- Music cue guidance: preset at
  `/Users/aaryan/.claude/skills/brag/assets/music/cues/happy-beats-business-moves-vol-1-by-ende-dot-app.music-cues.md`
  (120.19 BPM). Strong cues in the 15-20s planning window: 16.02s, 17.02s, 17.52s, 18.02s, 18.52s,
  20.02s — use at most 1-2 of these for the outro card/logo-land beat. Use the dense beat grid
  (~0.5s apart) for the scene-3 tile-pop sequence instead; that scene lands earlier than the listed
  strong-cue window.
- Audio-reactive treatment: subtle — the pink glow behind the Hub grid / outro wordmark may breathe
  gently with music RMS/presence. No waveform, equalizer, or particle visuals.
- Audio-coupled moments:
  - Scene 1 word slams — soft key/tick sound per word
  - Scene 2 wipe — light whoosh
  - Scene 3 tile-by-tile grid reveal — soft tile-pop SFX per tile, beat-grid snapped
  - Scene 4 Wordle tile flip — a confirm chime synced to the flip motion
  - Scene 5 outro — one small musical swell, optionally beat-locked to a strong cue near the scene
    boundary
- SFX selection guidance: sparse and motion-matched; prefer low high-frequency-risk sounds for the
  ~15 repeated tile pops in Scene 3 so it doesn't get harsh at that density
- SFX analysis guidance: use the `media-use` skill's `sfx-analysis.md` during composition for exact
  file choice
- Exact SFX choice: Hyperframes should choose filenames, timestamps, density, and volume based on
  the implemented animation
- Audio files: music is already in `composition/assets/music/`; copy any selected SFX into
  `composition/assets/` as well

## Voiceover
Voice is enabled for this run (user explicitly requested narration). Script (from
`brag-plan.md`):

> "Wordle. Connections. Sudoku. Spelling Bee — and a dozen more, plus a chess game just for fun.
> Fifteen games, a new puzzle every single day, all living in one place — for me, and for my
> friends. This is Sansita's Puzzles."

Generate via Kokoro (`af_heart`) to `composition/assets/voiceover.wav`. Wire it on its own audio
track; duck music to 0.12-0.15 under the VO and restore after it ends. Check the rendered WAV's
actual duration and adjust scene durations to match — the VO should start just after the Scene 1
hook slam resolves (i.e., roughly at the Scene 2 turn) and run through the end of Scene 4, landing
just before the wordless Scene 5 outro hold. If the generated narration overruns ~19-20s of the
21s total, cut the script and regenerate rather than stretching the video past 25s.

## Hyperframes Instructions
Load the composition-building Hyperframes skills — `hyperframes` (composition contract +
`data-*` timing, `references/format.md`; motion, eases and seek-safe keyframes in
`references/motion.md`; look in `references/look.md`), `hyperframes-registry` (ready-made effects,
transitions, titles), `media-use` (music, SFX, audio-reactive data, voiceover), and
`hyperframes-cli` (lint/check/render). `/brag` is its own workflow: skip the `hyperframes`
storyline step — don't read `references/types/*` or `references/story.md`, don't propose
storylines, and don't write a `SPEC.md`. The brag plan and this brief replace them, including the
LOOK line `references/look.md` asks for. Also skip its `usage`, `history`, `feedback` and
REVIEW.md steps; `check` is brag's gate. Do not route into its generic launch-video workflow.
Prefer native Hyperframes conventions over anything in `/brag`.

Requirements:
- Show at least one real UI, copy, or visual element from the source project (the Hub grid and the
  Wordle screenshot both qualify — use both).
- Keep all text readable in the final render.
- Keep the video within 15-25 seconds.
- Include the planned music/voiceover/SFX layers — audio was explicitly requested, not disabled.
- Treat `/brag` audio notes as guidance, not a fixed cue sheet. Choose SFX after the visual
  animation exists.
- Treat music cue metadata as optional timing hints. Ignore cues that hurt readability, scene
  pacing, the product story, or that conflict with the voiceover's own pacing (VO takes priority).
- Use only 1-2 strong-cue locks in this 21s video (the outro beat), per the restraint note above.
- Run `hyperframes check` before render — it is brag's single gate.
- Keep creation and rendering local. Remote or publishing workflows require a separate explicit
  user request.
