# Lofi Kits

Key-matched lofi / jazzy-chillhop construction kits built from the MIDI packs in `~/Music/Midis`, with song plans, a preview app and a Live template.
The source packs were only read; nothing in them was changed. Built with the same structure, naming and honesty rules as the Frutiger Aero kits.

- **Kits/** — 24 kits, one folder per song (`NN - Name - Key`), 842 files. Each kit has an A loop, a B part and a bridge.
- **Library/** — 504 scored picks from the packs, by role and key family (206 chords, 131 melodies, 50 bass, 50 licks and arps, 42 full ideas, 25 voicings - single chords).
- **index.csv** — one row per file: location, section, kit, role, key, bpm, source, original, progression, genre_score, fit_to_chords, how_chosen, note (every edit is listed).
- **arrangements.json / SONG_STRUCTURES.md** — 141 song plans from 6 templates, 2–3 minutes each.
- **The preview app** is in the app repository `midi-kit-preview` (git): double-click **Build and Open Lofi Preview.command** there to build `build/Lofi Preview.html` from this folder and open it. It links to the Aero preview and back.
- **Lofi Preview Template.als** — the Live set for MIDI out: the Aero routing (IAC Driver Bus 2, same lane channels, effect CCs on channel 16) with lofi track names.
- **LOFI_RESEARCH.md** — what makes lofi lofi, with sources, and the scoring rubric. The rules are in the app repository's `claude/rules/` (COMMON_RULES, LOFI_RULES).
- **_to_delete/** — superseded files generated during the build (earlier passes, test data). Nothing in it is used; delete it when you like.

## What "lofi" means here

Jazzy chillhop at 60–95 BPM (most kits at a target of 80): 7th to 13th chords with ii–V motion held a bar or more, motif-based melodies above the chords,
bass on the roots, boom-bap drums with the backbeat on 2 and 4. **All MIDI is straight**: swing, lay-back and texture (filtering, tape, vinyl, crunch) are added in Live.

## What's in a kit

| File | What it is | How it was made |
|---|---|---|
| `Chords - <NNS labels>` | The section's chord loop (2, 4 or 8 bars) | Library pick: the A loop is the anchor; B part and bridge were chosen by root motion and their transitions with A |
| `Melody`, `Melody alt` | Lines above the chords | Library, matched note by note (fit ≥ 0.80), low skeleton notes stripped, placed above the chord top |
| `Bass` | Library bass line | Library, passing the root-weighted bass test |
| `Walking bass` | Root on every chord change, 5th, octave, 3rd, chromatic approach | Generated |
| `Bass roots` | One note per chord, on the chord's own attack | Generated |
| `Rootless chords` | A/B jazz voicings (3-5-7-9, 7-9-3-5; dominants 3-7-9-13), MIDI 50–76 | Generated, kept only where the melody still fits |
| `Comp chords - <style>`, `Comp rootless chords - <style>` | Charleston, anticipation, two-feel, chopped 8ths | Generated from the chord file's own notes (held chord parts only) |
| `Licks` | Short fills in the melody's gaps | Library (only one kit has one: few library parts qualify) |

Prefixes: none for A, `B part - `, `Bridge - `. Suffixes: `from X up N` transposed, `halved` note values halved (a 120–190 BPM source made to sound the same at half the tempo),
`straightened` moved onto the 16th grid, `cleaned` skeleton notes removed or held semitone rubs shortened, `up 12` / `down 12` octave moves.

Counts across all kits: 276 Comp chords, 176 Comp rootless chords, 72 Bass roots, 72 Chords, 69 Melody, 68 Walking bass, 46 Rootless chords, 38 Bass, 24 Melody alt, 1 Licks.

## The kits

| Kit | BPM | Anchor from | A loop | Melodies | Library bass | Rootless | Walking | Transposed parts |
|---|---|---|---|---|---|---|---|---|
| 01 - Rainy Window - B Minor | 80 | Lofi jazz chords | `1m9 1m7 4m7 b3maj9` | 4 | Bridge | B part, Bridge | B part, Bridge, A | 0 |
| 02 - Late Bus - D Minor | 80 | AHBSNT | `1m11 1m7 1m11 4m9 5m11 5m9 1m11 1m7 1m11 1m7 4m9 5m11 etc` | 3 | B part | B part, Bridge | B part, Bridge, A | 3 |
| 03 - Coffee Rings - F Major | 80 | GH Construction Kits | `6m7on1 3dom9 6dom7 2m9 3dom9 6m7 2dom13 4add9` | 4 | none (Walking / Roots) | B part, Bridge, A | B part, Bridge, A | 3 |
| 04 - Paper Lanterns - Db Major | 80 | Unison | `2m9 5dom9 1maj9 4maj7 2m7 5dom9 1maj9 6m7` | 4 | B part, A | B part, Bridge, A | B part, Bridge, A | 3 |
| 05 - Study Lamp - C Minor | 80 | GH Construction Kits | `1m9 5m9 2m9 6m9 b3maj9 b6maj13 b2maj13 1m9` | 4 | B part, Bridge | B part, Bridge, A | B part, Bridge, A | 2 |
| 06 - Vinyl Dust - D Major | 80 | Lofi jazz chords | `3m7 1maj9 6m7 6m9 1maj9` | 4 | none (Walking / Roots) | B part, A | B part, Bridge, A | 2 |
| 07 - Slow Sunday - F Minor | 80 | GH Construction Kits | `1m9 b2maj9 b3maj7 b6maj9 4madd9 b7m7 b3m7 1m9` | 4 | B part, A, Bridge | A | B part, Bridge, A | 3 |
| 08 - Night Train - Gb Major | 80 | Unison | `4maj7#11 1maj9 4maj7#11 1maj9 1maj7` | 4 | B part, A, Bridge | B part, Bridge | B part, Bridge, A | 5 |
| 09 - Corner Cafe - G Minor | 80 | Niko | `4dom9no3 b7add6add4on5 b6maj7 1maj7` | 4 | A, Bridge | B part, Bridge, A | B part, Bridge, A | 1 |
| 10 - Warm Static - Eb Minor | 80 | Niko | `b6maj9 b2maj9no3 4m9 4m7 5m7` | 4 | Bridge | Bridge | Bridge, A | 2 |
| 11 - Old Polaroid - Bb Minor | 80 | Niko | `b3maj9 5dom7 1m9 7m9 b7m9 b3dom7 b6maj9 5dom7` | 4 | A | B part, Bridge, A | B part, Bridge, A | 4 |
| 12 - Fogged Glass - G sharp Minor | 80 | Niko | `b6maj7 5dom7 1dom11sus b7m7 b3dom7` | 4 | B part | B part, Bridge | B part, Bridge, A | 3 |
| 13 - Lazy Cat - E Minor | 80 | Niko | `4m7 b7dom7 b3maj7 b6maj7 5m7 4m9 b7dom7 b3maj7 b6maj7 5m7` | 4 | A, Bridge | B part, Bridge | B part, Bridge, A | 3 |
| 14 - Tea Steam - A Minor | 80 | Niko | `b6maj9 5dom7sus4 1dom7 2m7 b6maj9 5dom7sus4 1maj7 2m11` | 4 | A, Bridge | Bridge, A | B part, A | 3 |
| 15 - Midnight Library - C sharp Minor | 80 | Niko | `1m11 4m9 1m11 b3maj9on5` | 4 | A, Bridge | none | B part, Bridge, A | 3 |
| 16 - Bike Ride Home - F sharp Minor | 80 | Niko | `b6maj7 5dom7 1dom7 4m7 b7dom11sus 1maj7` | 4 | A, Bridge | B part, A | B part, Bridge, A | 1 |
| 17 - Tape Hiss - G Major | 80 | Niko | `5m7 1dom9 4maj7` | 4 | B part, Bridge | B part | B part, Bridge, A | 1 |
| 18 - Sleepy Town - B Major | 80 | Niko | `3m9 2m9 5dom13 1maj9 7dom7b9 3m9 2m9 5dom13 1maj9 7dom7` | 4 | B part, A, Bridge | B part, Bridge | Bridge, A | 3 |
| 19 - Moon Laundry - Eb Major | 61.5 | Niko | `2m9 2m11 5 1maj9 1maj13 6dom7 2m9 2m11 5 1maj9 1maj13 7m13onb6 etc` | 3 | A | B part, Bridge | B part, Bridge | 2 |
| 20 - Soft Rain - Bb Major | 80 | Niko | `2dom11sus 4maj9 2m9 2m11 5dom11sus 1maj7` | 4 | A | Bridge | B part, Bridge, A | 2 |
| 21 - Window Seat - Ab Major | 80 | Niko | `2dom11sus 4maj9on5 4m9on5 5dom11sus` | 4 | A | B part, A | B part, Bridge, A | 1 |
| 22 - Cassette Rewind - E Major | 80 | Niko | `1maj9 b7maj9 1maj9 4maj9` | 3 | A, Bridge | B part, Bridge | B part, Bridge, A | 3 |
| 23 - Streetlight - A Major | 80 | Niko | `1maj7 4maj9 5sus4 1maj7 b6maj9 5add9` | 4 | B part, A, Bridge | Bridge | B part, Bridge, A | 6 |
| 24 - Afternoon Nap - C Major | 80 | Niko | `2madd9 2m11 5dom9no3 3m7 1maj13on3 6m7 5m11 1dom11 1dom7` | 4 | none (Walking / Roots) | B part, A | B part, Bridge, A | 2 |

## How the library was built

- **Packs used:** Niko MIDI Pack, Ghosthack Ultimate MIDI Collection 1 and 2, Ghosthack Melodic Library 2, Ghosthack MIDI Construction Kits, Quin's MIDI Vault, Unison MIDI Melody & Chord Selection,
  Lofi jazz chords progressions, AHBSNT Midi Chords Vol. 1, Clark Audio Free R&B MIDI. Skipped: Top 100 Melody Starters (identical to Niko/5, 40 of 40 checked), chord substitutions,
  FamousMIDI_Bonus (transcriptions of commercial songs), the loose Idea67 files.
- **Repeats:** Niko's 12 key folders are the same ideas transposed (120 ideas checked against 3 other keys: 360/360 identical), so each idea was scored once and used from the key folder each kit needs.
  The new packs duplicate nothing already in the corpus.
- **Keys:** declared keys are forced; Ghosthack names give only the root, so the mode came from the notes. AHBSNT names chords, not keys: their keys are a best guess (noted in index.csv).
- **genre_score** (0–100 from the music, ±15 from names; see LOFI_RESEARCH.md §4): harmony colour 30, rhythm and feel 20, register 15, line shape 15, tempo 10, mood 10.
  Checked before name points: lofi- and jazz-named progressions land around the 81st percentile, EDM/house/trap/rock-named ones around the 31st.
  The musical part does not separate lofi melodies from others (55th vs 57th percentile); the name points and the note-by-note matching in the kits do that work.

## Caveats

- **Tempo:** most sources give none, so most kits use a target of 80 BPM; kit 19 is 61.5 (from its halved source). Parts with a known tempo are within ±20% of their kit's.
- **Counter melodies and licks:** almost no library line passes the lofi response test, so the Counter lane is empty and only one kit has Licks. The song project can write them per song.
- **Rootless chords** exist where the melody still fits them, so some sections keep only the original voicing; three keep a chord 3rd that sits a semitone from the melody (the rules keep 3rds).
- **Chord labels** are about as accurate as in the Aero kits (slash chords and 11th/13th spellings are ambiguous).
- **Drums** in the preview are a stand-in groove; real drums are your Live kit.
