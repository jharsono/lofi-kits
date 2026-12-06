# Lofi research: production, composition, and the scoring rubric

Stage 2 of the lofi build (see `claude/projects/LOFI_PROJECT_BRIEF.md` in the app repository). These findings feed the draft `LOFI_RULES.md`, the `genre_score` rubric and the app's lofi mode.

**The producer's decisions (5 Dec 2026):**
- **Packs:**
  - The usual packs are in: Niko, Ghosthack ×4, Quin, Unison melody, and the Unison drum pack for stand-in grooves. Top 100 is skipped because it duplicates Niko/5.
  - New packs: add `Lofi jazz chords progressions`, `AHBSNT Midi Chords Vol. 1` and `Clark Audio - Free R&B MIDI`.
  - Skipped: `chord substitutions`, `FamousMIDI_Bonus` and the loose `Idea67_*` files.
- **Tempo:** 60–95 BPM.
- **Swing and timing feel:** none in the MIDI or the app. Kit files, playback, MIDI out and export all stay straight; the producer applies swing and lay-back in Live after production. (This replaces the earlier "playback only" answer.)
- **Sub-style:** jazzy chillhop.

**How far to trust the sources.**
- Most "how to make lofi" pages are vendor blogs (Native Instruments, Splice, UJAM, LANDR). They agree with each other but are thin.
- The firmer ground:
  - Roger Linn's and the MPC 3000 manual's definitions of swing
  - E-mu and Rossum specs for the SP-1200
  - the jazz-piano pedagogy on rootless voicings
  - Ethan Hein's and Dan Charnas's writing on "Dilla time"
  - a University of Oslo study of laid-back drumming
- **Producer-specific technique is thin.** I found no lofi equivalent of Logan Grimé's arranging course: no named producer setting out a method step by step. The producer notes in §3 are descriptive (what their records sound like and how they say they start), not recipes.

---

## 1. Production

### Tempo
- The range most sources give is about 70–90 BPM.
  - The Native Instruments and ModeAudio pages go lower, to 60–90 and 60–80 respectively.
  - Others put the bulk of tracks around 75–85.
  - Chillhop specifically is put at 80–90 by one French production cheat-sheet.
- **Producer decision: 60–95.** I'll weight 70–90 highest and accept 60–69 and 91–95.
- Sources: [MasterClass](https://www.masterclass.com/articles/what-is-lofi-explained), [NI blog](https://blog.native-instruments.com/lo-fi-hip-hop/), [ModeAudio](https://modeaudio.com/magazine/lofi-hip-hop-5-production-essentials), [Violet Recording](https://violetrecording.com/what-is-lofi-music/), [Elephorm cheat-sheet](https://www.elephorm.com/formation/audio-mao/guide-de-production-du-beatmaker-le-cheatsheet-par-style/cheatsheet-de-production-lo-fi-chill-et-ambient)

### Swing (the MPC convention)
- **The convention.**
  - Swing is stated as the share of each 8th-note pair that the first 16th gets.
  - 50% is straight. 66% puts the second 16th on the triplet. The MPC tops out at 75%.
  - Only the even-numbered 16ths move.
- **Useful middle values.**
  - Linn notes that a 90 BPM groove feels looser at 62% than at a full 66%.
  - He also says about 54% loosens straight 16ths without audibly swinging.
  - The MPC 3000 manual calls 62% at 100 BPM a more relaxed swing than a perfect triplet.
- **What the app does:** nothing. The producer swings in Live (54–66% is the useful range from these sources). The kits' job is to stay straight so any Live groove applies cleanly.
- Sources: [Attack Magazine: swing in DAWs](https://attackmagazine.com/technique/passing-notes/daw-drum-machine-swing/2), [Roger Linn via Attack](https://attackmagazine.com/?p=10694), [MPC 3000 manual p.63](https://www.manualslib.com/manual/207365/Akai-Mpc-3000.html?page=63)

### "Dilla time" and why the kits don't use it
- **What it is.** J Dilla's feel layers several time-feels at once: straight, swung, and parts ahead of or behind the grid. Kick and snare can sit tens of milliseconds early or late, with different swing on each element.
- **Why the kits don't use it.** Mixed feels inside the files would fight whatever groove the producer applies in Live, and they match the polyrhythm problem Aero ran into. The kits stay straight.
- Sources: [Ethan Hein, Dilla Time](https://ethanhein.substack.com/p/dilla-time), [MusicRadar on Dilla](https://www.musicradar.com/artists/djs-producers/every-producer-bows-down-to-dilla-whether-they-like-it-or-not-how-j-dilla-and-his-mpc-changed-beatmaking-forever), [The Pudding: Wonky](https://pudding.cool/2023/06/groove/)

### Laid-back timing
- Laid-back and pushed feels are micro-timing offsets of roughly 10–40 ms.
- A typical laid-back pattern keeps the hi-hat close to the grid and lets the snare backbeat land late.
- Several practical guides suggest 10–20 ms of drag.
- **What the app does:** nothing; this is applied in Live after production.
- Sources: [Câmara et al., Univ. of Oslo](https://duo.uio.no/handle/10852/99383), [Soundbrenner](https://www.soundbrenner.com/blogs/articles/rhythm-library-laid-back-feel), [SampleFocus](https://samplefocus.com/blog/swing-shuffle-and-humanization-how-to-program-grooves.md)

### Drums
- **The boom-bap template:**
  - snare on 2 and 4
  - hats on 8ths, swung
  - kick on 1, plus a syncopated kick (on the "and" of 2 or similar)
  - quiet ghost hits, mostly snare, which should be felt rather than heard
- **Minimal by design:** lofi patterns often use only two or three drum elements.
- **What the app does:** a straight boom-bap stand-in, adapted from the Unison 80 BPM Standard grooves. Its sections are full, light (hats and rim), kick and snare only, no drums, half-time (see below) and fill.
- Sources: [NI: what is boom bap](https://blog.native-instruments.com/what-is-boom-bap), [MusicRadar: ghost notes](https://musicradar.com/tuition/tech/how-to-add-groove-and-pace-to-a-beat-using-ghost-notes-625526), [ModeAudio](https://modeaudio.com/magazine/lofi-hip-hop-5-production-essentials)

### Half-time
- At lofi tempos, the backbeat on 2 and 4 is the norm.
- The half-time feel is mainly associated with 140 BPM trap and dubstep, which sounds like 70.
- **Proposal:** half-time is allowed only as a one-off breakdown section, never for a whole song, and never below 75 BPM. At that speed the backbeat would fall at 37 BPM or slower. This is milder than Aero's outright ban.
- **Source files at 160 BPM** (the Liquid DnB extras, Unison 160) are read at 80 BPM, halving their note values.
- Source: [SampleFocus: 140 BPM](https://samplefocus.com/blog/everything-you-need-to-know-about-140-bpm.md)

### Sound palette (for the Live template and GM stand-ins)
- **Keys:** Rhodes or Wurlitzer, usually with tremolo and chorus, or felt/upright piano. Most guides call electric piano the default chord instrument.
- **Guitar:** jazzy or nylon guitar. Tomppabeats and j'san are guitar-led.
- **Bass:** a warm round sub, or upright.
- **GM stand-ins in the app:** Electric Piano 1 (prog 4), Acoustic Grand (0), Jazz Guitar (26), Acoustic Bass (32) or Fingered Bass (33), Vibraphone (11), Flute (73) for leads.
- Sources: [pianowithjonny: neo-soul](https://pianowithjonny.com/piano-lessons/4-steps-to-play-neo-soul-chords-on-piano/), [MusicTech: tremolo](https://musictech.com/tutorials/logic-vintage-keys-step-by-step/), [UJAM](https://www.ujam.com/tutorials/how-to-use-vibe-for-lofi-production/), [Music Finland](https://musicfinland.com/en/news/tomppabeats-kupla-and-idealism-superstars-of-low-fidelity-and-low-profile)

### Texture effects (applied in Live; the preview app leaves texture out)

| Effect | What the sources say | Suggested starting point in Live |
|---|---|---|
| Muffle (low-pass) | Most sources treat a low-pass as the single biggest move. One guide suggests rolling off above 2–4 kHz; another uses a gentler 12 kHz. A band-pass "telephone" filter is used for intros | Low-pass on the master, 800 Hz–16 kHz, default 6 kHz; automatable per section (filtered intro) |
| Wow and flutter | Pitch warble like a warped record or a worn tape machine; a chorus can stand in for it. Keep it subtle, and don't stack it in several places | Pitch LFO on the master: wow 0.5–1 Hz, flutter 6–10 Hz, small depth |
| Vinyl noise | Crackle and hiss are near-universal | Synthesised crackle and hiss, level control |
| Bit/rate reduction | The SP-1200 runs at 26.04 kHz and 12-bit, and its pitch-shifting is aliased ("drop-sample") | Bit crush (16→8 bit) and sample-rate hold, defaulting to 12-bit/26 kHz |
| Saturation | Tape saturation is the usual partner to wow and flutter | Soft-clip drive |
| Sidechain "pump" | Optional and subtle: make room for the kick without an EDM pump | Kick-keyed ducking on keys and bass, 0–6 dB |

- Sources: [Yamaha Hub](https://hub.yamaha.com/proaudio/recording/how-to-create-lo-fi), [MusicRadar: 3 techniques](https://musicradar.com/how-to/three-techniques-for-achieving-dusty-lo-fi-goodness), [Splice: Origin Sound](https://splice.com/blog/?p=6189), [UJAM guide](https://www.ujam.com/tutorials/the-ultimate-guide-to-lofi-hip-hop/), [Wikipedia: SP-1200](https://www.wikipedia.org/wiki/SP-1200), [Rossum SP-1200](https://www.rossum-electro.com/products/sp-1200/)

---

## 2. Composition

### Harmony
- **The core vocabulary:**
  - 7th chords instead of triads: maj7, m7, dominant 7
  - 9ths, 11ths and 13ths on top
  - the ii–V–I as the backbone, with turnarounds such as I–vi–ii–V
  - neo-soul's hazier, more chromatic version with 9ths and 11ths
- **The difference from jazz:** lofi holds each chord for a bar or more and loops four bars, rather than running through fast changes.
- **What the rubric rewards** (jazzy chillhop): ii–V motion, dominant 7th, 9th and 13th chords, m9 and m11, and maj7 and maj9. Chromatic passing chords and passing diminished chords are fine, unlike in Aero.
- Sources: [flat.io](https://blog.flat.io/lofi-chord-progressions/), [Violet Recording](https://violetrecording.com/lofi-chord-progressions/), [Splice](https://splice.com/blog/lo-fi-chord-progressions/), [Violet: R&B](https://violetrecording.com/rnb-chord-progressions/)

### Voicing
- **Rootless voicings** (Bill Evans voicings):
  - Type A, major and minor: 3-5-7-9
  - Type B, major and minor: 7-9-3-5
  - Dominants: 3-7-9-13
- **The bass carries the root.**
- **Register:**
  - They sound best near middle C. The practical range is about C3–A4 in scientific pitch, which is MIDI 48–69.
  - The bottom note should be no lower than the D below middle C (MIDI 50).
- **This becomes the "Rootless chords" alternate** (the lofi version of Aero's Voiced chords): rootless A/B voicings with smallest moves, alternating A and B through ii–V chains, with Roots or Bass underneath.
- Sources: [PianoGroove](https://www.pianogroove.com/?p=96), [The Jazz Piano Site](https://www.thejazzpianosite.com/jazz-piano-lessons/jazz-chord-voicings/rootless-voicings/), [jazzedge](https://jazzedge.academy/?p=4706), [HMC rootless notes](https://www.cs.hmc.edu/courses/2002/fall/mus84/rootless.pdf), [pianowithjonny: funk chords](https://pianowithjonny.com/piano-lessons/funk-chords-the-complete-guide/)

### Bass
- **Walking bass:** steady quarter notes, priority root, 5th, 3rd, 7th, with chromatic approach notes.
- **Otherwise:** a root-following line with syncopation that locks to the kick.
- **This becomes two alternates:**
  - **Walking bass** (generated): the root on each chord's attack, then chord tones, with a chromatic approach into the next root.
  - **Bass roots** (as in Aero).
- **The library bass test stays the same,** but walking lines get a relaxed root share (see the rules).
- Sources: [Yamaha Hub: walking bass](https://hub.yamaha.com/?p=35844), [Wikipedia: bassline](https://Www.Wikipedia.org/wiki/Bassline), [MasterClass](https://www.masterclass.com/articles/how-to-write-a-bass-line)

### Melody
- Short motifs, repeated with small variations.
- Antecedent and consequent (call and response).
- Pentatonic plus chord tones.
- Sparse phrasing, sitting beside the chords rather than on top of them.
- **For the kits:**
  - The lead scores better with rests and bar-to-bar motif repetition.
  - The counter melody's job becomes **response**: it plays in the lead's gaps.
- Sources: [Soundfly: motif techniques](https://flypaper.soundfly.com/write/7-melody-writing-and-motivic-development-techniques-for-songwriters/), [Soundfly: call and response](https://flypaper.soundfly.com/?p=22529), [iZotope](https://www.izotope.com/en/learn/how-to-write-a-melody-for-your-chord-progression)

### Form and length
- **Length:** most tracks run 1–3 minutes. They hold a steady mood rather than building to a climax.
- **The common shape:**
  - an intro of chords and crackle, sometimes low-passed
  - drums and bass drop in
  - a drums-out breakdown
  - everything returns
  - an outro that fades or filters
- **Chillhop's slightly fuller form:** Intro (4–8 bars), A, B, breakdown, A, outro.
- **Arranging means adding and removing,** in 4- and 8-bar phrases.
- **For the song plans:**
  - target 1:30–3:00
  - sections of 4, 8 or 16 bars
  - section kinds: filtered intro, A, B ("beat switch"), breakdown, A return, outro
- Sources: [NI](https://blog.native-instruments.com/lo-fi-hip-hop/), [Violet: lofi beats](https://violetrecording.com/how-to-make-lofi-beats/), [Elephorm](https://www.elephorm.com/formation/audio-mao/guide-de-production-du-beatmaker-le-cheatsheet-par-style/cheatsheet-de-production-lo-fi-chill-et-ambient), [Soundtrap](https://blog.soundtrap.com/?p=649)

---

## 3. Named producers (what the sources support; descriptive, not recipes)

- **J Dilla.** Unquantised MPC programming with mixed time-feels. Deliberately not copied into the MIDI; groove is the producer's job in Live.
- **Nujabes.** Modal-jazz samples over boom-bap drums, smoother than his East Coast models. He's widely called the godfather of lofi. Relevant to the minor 7th, 9th and 11th harmony and to keeping the drums boom-bap.
  - Sources: [jazz.fm](https://jazz.fm/nujabes-jazz-samples-lofi-hip-hop/), [Vanderbilt Hustler](https://vanderbilthustler.com/?p=45636), [Wikipedia: Lofi hip-hop](https://en.wikipedia.org/wiki/Lofi_hip-hop)
- **j'san.** Starts from a sample or a recorded chord part and builds everything around it. This supports building the kits "anchors first".
  - Source: [Stereofox](https://www.stereofox.com/interviews/interview-jsan-mini-mix/)
- **Tomppabeats, Idealism, Kupla.** Tomppabeats: melancholic acoustic guitars and surface noise. Idealism: relaxing piano chords and field recordings. This supports guitar or piano as the main instrument, plus texture.
  - Source: [Music Finland](https://musicfinland.com/en/news/tomppabeats-kupla-and-idealism-superstars-of-low-fidelity-and-low-profile)

---

## 4. genre_score rubric (0–100, plus or minus up to 15 from names)

Scored with sub-style weighting for **jazzy chillhop**. It is applied per file after dedup, then checked against the lofi-named Niko and Lofi-jazz folders, which should rank near the top, before any name points are added (the same validation Aero used).

| Part | Points | Scores well | Scores badly |
|---|---|---|---|
| Harmony colour | 30 | Most chords with a 7th or more; 9, 11, 13 extensions; ii–V or turnaround root motion (falling 5ths); maj7 or m9 tonic | Triad-only loops; power chords; long sus-only pads; aug held for a bar or more |
| Rhythm and feel | 20 | Chords held or comped (1–4 attacks per bar); lines at 8th or 16th density at most 6 notes per bar; straight or cleanly straightenable | Gated 16th chords; trap hat-style rolls; free (unquantised) timing that can't be gridded |
| Register and density | 15 | Chords at MIDI 48–79 with 4–6 voices; lead at 60–84; bass at 28–52 | Lead buried under the chords; chords below 48 (mud) |
| Line shape | 15 | Lead: motif repeats across bars, pentatonic or chord-tone share at least 0.7, rests. Bass: passes the root-weighted test | Through-composed noodling; arp-style running 16ths for a lead |
| Tempo | 10 | Native 70–90 (full points); 60–69 or 91–95 (part); 120–190 that halves into range (part) | Anything else |
| Names | ±15 | lofi, jazz, neo soul, rnb, chill, smooth, mellow, dreamy, nostalgic, rainy, late night | trap, drill, edm, dubstep, house, epic, aggressive, hard, festival |

**Jazzy-chillhop weighting:** within Harmony, dominant motion and maj7 brightness count for more than static m11 darkness. That favours chillhop over sleepy or boom-bap lofi without excluding minor kits.
