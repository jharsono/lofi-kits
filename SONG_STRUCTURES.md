# Lofi song structures

Planned orchestrations for every lofi kit: 1–4 recommended (★) plus the other templates the kit has parts for. 6 templates, 141 orchestrations, 2.0–2.9 minutes each. Machine-readable plan: `arrangements.json` (same schema as the Aero plans, plus an optional `fx` per section and `alts` per lane block).

## The rules every template follows

- Sections are whole loops of the chords they use (most kits loop 8 bars, a few 2 or 4). Songs land between 1.6 and 3 minutes at the kit's tempo; short ones get an extra A pass, long ones lose a loop from their longest section.
- Lofi holds a mood rather than building to a climax: energy changes by adding and removing layers, and by opening and closing a low-pass filter (the `fx.muffle` amount, 0–1, on intros, breakdowns and outros).
- Melody, Melody alt, Licks and the rootless layer are matched to their own section's chords; each section uses its own files.
- Bass lane: the kit's library bass where it has one, otherwise the generated Walking bass; where both exist the block lists the walking bass under `alts`. The Bass roots lane runs alongside, and the preview's Bass menu picks between them. 'Late-night walk' always uses the walking bass.
- Drums are a stand-in groove, straight (swing is added in Live): full boom-bap, light (hats and rim), kick and snare only, and half-time. Half-time appears only in the 'Beat switch' B section, and only at 75 BPM or more.
- The Counter lane is empty: no library line passes the response test (see LOFI_RULES). The FX lane is unused in lofi.

## Techniques

| Technique | Source | Where it's used |
|---|---|---|
| Intro of chords and crackle, drums and bass drop in, drums-out breakdown, everything back, fading outro | Violet Recording, How to Make Lofi Beats; Native Instruments lo-fi guide | Filtered intro; Drop out, drop in |
| Run the loop through a low-pass for the intro, open it as the drums drop | Violet Recording, How to Structure a Beat | the `muffle` on every intro and outro |
| Chillhop form: intro (4–8), A, B, breakdown, A, outro | Elephorm beatmaker cheat-sheet | Chillhop A-B |
| Bring in one element at a time in 4- or 8-bar phrases; remove things when they get repetitive | Native Instruments, lo-fi hip hop beats | One element at a time |
| Most tracks are 1–3 minutes and stay consistent rather than building to a climax | Native Instruments lo-fi guide | the 1.6–3 minute target; no builds or drops |
| Half-time is a 140/70 feel; at lofi tempos the backbeat stays on 2 and 4 | SampleFocus, 140 BPM guide | half-time only in the Beat switch B section |
| Walking bass: a note on every beat, root–5th–3rd–7th priority, chromatic approach notes | Yamaha Hub, walking bass lines | Late-night walk; the Walking bass files |
| Start from a sample or recorded chords and build around them | j'san (Stereofox interview) | every template opens on the chord loop |

## Templates

Legend: █ on · ░ light drums · ▄ kick and snare only · ▚ half-time · ~ low-pass filter (muffle) on that section

### Filtered intro

The common lofi shape: the chords alone behind a low-pass filter, then drums and bass drop in, the melody enters halfway through A1, B lightens the drums, A3 adds the rootless layer, the second melody and licks, and the outro closes the filter again.

Used by 24 songs. Example: 01 - Rainy Window - B Minor, 2.00 min at 80 BPM.

```
Sections        |   |         |         |        |         |      (40 bars)
Filter          ~~~~                                       ~~~~~
Drums               ████████████████████░░░░░░░░░██████████░░   
Bass                ███████████████████████████████████████     
Bass roots          ███████████████████████████████████████     
Keys (chords)   ████████████████████████████████████████████████
Melody                   ██████████████████████████████████     
```
Intro (filtered) / A1 / A2 / B / A3 / Outro (filtered)

### Chillhop A-B

The chillhop form from the research (intro, A, B, breakdown, A, outro), with each A and B played twice. The breakdown drops drums and bass under a filter; the second A swaps to the alternate melody.

Used by 24 songs. Example: 01 - Rainy Window - B Minor, 2.20 min at 80 BPM.

```
Sections        |   |        |       |    |       |        |      (44 bars)
Filter          ~~~~                 ~~~~~                 ~~~~~
Drums           ░░░░█████████████████     █████████████████     
Bass                █████████████████     █████████████████     
Bass roots          █████████████████     █████████████████     
Keys (chords)   █████████████████████████████████████████████   
Melody              █████████████████     █████████████████     
```
Intro / A / B / Breakdown / A again / B again / Outro

### Beat switch

A, A, then the B part over half-time drums (the one place half-time is allowed), then back to A. Offered only at 75 BPM or more.

Used by 23 songs. Example: 01 - Rainy Window - B Minor, 2.00 min at 80 BPM.

```
Sections        |   |         |         |        |         |      (40 bars)
Filter          ~~~~                                       ~~~~~
Drums           ░░░░████████████████████▚▚▚▚▚▚▚▚▚██████████     
Bass                ███████████████████████████████████████     
Bass roots          ███████████████████████████████████████     
Keys (chords)   ████████████████████████████████████████████████
Melody              ███████████████████████████████████████     
```
Intro / A1 / A2 / Beat switch / A3 / Outro

### Drop out, drop in

Arrange by subtraction: an 8-bar drums-out breakdown on the alternate melody, the full beat drops back in, the bridge rides on kick and snare only (no hats), then a last A.

Used by 24 songs. Example: 01 - Rainy Window - B Minor, 2.40 min at 80 BPM.

```
Sections        |   |       |       |       |       |       |     (48 bars)
Filter          ~~~~        ~~~~~~~~                        ~~~~
Drums               ████████        ████████▄▄▄▄▄▄▄▄████████    
Bass                ████████        ████████████████████████    
Bass roots          ████████        ████████████████████████    
Keys (chords)   ██████████████████████████████████████████████  
Melody              ████████████████████████████████████████    
```
Intro / A1 / Breakdown / Drop / Bridge / A2 / Outro

### One element at a time

No B part: build one layer every few bars (chords, drums, bass, melody, second melody), strip back to chords and bass, then all in. For kits whose A loop carries the song.

Used by 24 songs. Example: 01 - Rainy Window - B Minor, 2.40 min at 80 BPM.

```
Sections        |       |       |       |       |   |       |     (48 bars)
Filter          ~~~~~~~~                        ~~~~        ~~~~
Drums               ░░░░████████████████████████    ████████    
Bass                    ████████████████████████████████████    
Bass roots              ████████████████████████████████████    
Keys (chords)   ████████████████████████████████████████████████
Melody                          ████████████████    ████████    
```
Chords, then drums / + bass / + melody / Second melody / Strip back / All in / Out

### Late-night walk

The generated walking bass carries the whole song under light drums; the bridge drops the hats. A jazzier, sleepier take.

Used by 22 songs. Example: 01 - Rainy Window - B Minor, 2.00 min at 80 BPM.

```
Sections        |   |         |         |        |         |      (40 bars)
Filter          ~~~~                                       ~~~~~
Drums               ░░░░░░░░░░██████████▄▄▄▄▄▄▄▄▄██████████     
Bass            ████████████████████████████████████████████████
Keys (chords)   ████████████████████████████████████████████████
Melody              ███████████████████████████████████████     
```
Intro (walk) / A1 / A2 / Bridge / A3 / Outro

## Every song

★ = recommended. The rest are extra variations the kit has the parts for.

| Kit | Key | BPM | B part | Bridge | Library bass | Walking bass | Rootless layer | Orchestrations (length) |
|---|---|---|---|---|---|---|---|---|
| 01 - Rainy Window - B Minor | B Minor | 80 | yes | yes | no | yes | no | ★ Filtered intro (2:00); ★ Chillhop A-B (2:12); ★ Beat switch (2:00); ★ Drop out, drop in (2:24); One element at a time (2:24); Late-night walk (2:00) |
| 02 - Late Bus - D Minor | D Minor | 80 | yes | yes | no | yes | no | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 03 - Coffee Rings - F Major | F Major | 80 | yes | yes | no | yes | yes | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 04 - Paper Lanterns - Db Major | Db Major | 80 | yes | yes | yes | yes | yes | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 05 - Study Lamp - C Minor | C Minor | 80 | yes | yes | no | yes | yes | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 06 - Vinyl Dust - D Major | D Major | 80 | yes | yes | no | yes | yes | ★ Filtered intro (2:00); ★ Chillhop A-B (2:12); ★ Beat switch (2:00); ★ Drop out, drop in (2:24); One element at a time (2:24); Late-night walk (2:00) |
| 07 - Slow Sunday - F Minor | F Minor | 80 | yes | yes | yes | yes | yes | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 08 - Night Train - Gb Major | Gb Major | 80 | yes | yes | yes | yes | no | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 09 - Corner Cafe - G Minor | G Minor | 80 | yes | yes | yes | yes | yes | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 10 - Warm Static - Eb Minor | Eb Minor | 80 | yes | yes | no | yes | no | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 11 - Old Polaroid - Bb Minor | Bb Minor | 80 | yes | yes | yes | yes | yes | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 12 - Fogged Glass - G sharp Minor | G sharp Minor | 80 | yes | yes | no | yes | no | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 13 - Lazy Cat - E Minor | E Minor | 80 | yes | yes | yes | yes | no | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 14 - Tea Steam - A Minor | A Minor | 80 | yes | yes | yes | yes | yes | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48) |
| 15 - Midnight Library - C sharp Minor | C sharp Minor | 80 | yes | yes | yes | yes | no | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 16 - Bike Ride Home - F sharp Minor | F sharp Minor | 80 | yes | yes | yes | yes | yes | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 17 - Tape Hiss - G Major | G Major | 80 | yes | yes | no | yes | no | ★ Filtered intro (2:00); ★ Chillhop A-B (2:12); ★ Beat switch (2:00); ★ Drop out, drop in (2:24); One element at a time (2:24); Late-night walk (2:00) |
| 18 - Sleepy Town - B Major | B Major | 80 | yes | yes | yes | yes | no | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 19 - Moon Laundry - Eb Major | Eb Major | 61.5 | yes | yes | yes | no | no | ★ Filtered intro (2:36); ★ Chillhop A-B (2:52); ★ Drop out, drop in (2:52); One element at a time (2:52) |
| 20 - Soft Rain - Bb Major | Bb Major | 80 | yes | yes | yes | yes | no | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 21 - Window Seat - Ab Major | Ab Major | 80 | yes | yes | yes | yes | yes | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 22 - Cassette Rewind - E Major | E Major | 80 | yes | yes | yes | yes | no | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 23 - Streetlight - A Major | A Major | 80 | yes | yes | yes | yes | no | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
| 24 - Afternoon Nap - C Major | C Major | 80 | yes | yes | no | yes | yes | ★ Filtered intro (2:24); ★ Chillhop A-B (2:48); ★ Beat switch (2:24); ★ Drop out, drop in (2:48); One element at a time (2:48); Late-night walk (2:24) |
