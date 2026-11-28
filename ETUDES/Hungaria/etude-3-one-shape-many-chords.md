# Etude 3: One Shape, Many Chords

**Purpose:** drills style item 16, a sequenced riff: one short call moved through every chord of the form by the smallest steps, with a double note in it and a classic b9-to-root ending (style items 16, 9 and 20).

Chart: *Hungaria* (Django Reinhardt), key of G, the 32-bar form from the iReal chart: G6/9 G6/9 Ab6/9 Ab6/9 / G6/9 G6/9 E7 E7 (A), A7 A7 D7 D7 / G/B Bbo7 Am7 D7 (B), the A again, then Am7 Cm6 G/B Bbo7 / Am7 D7 G6/9 G6/9 (C). Ab6/9 is a passing chord a half step above the tonic, and Bbo7 is a dim7 passing chord (the bass walks B, Bb, A). See `SONGS/hungaria.md`.

Standard tuning `E A D G B e`. Notes are named in written guitar pitch (the sounding pitch is an octave lower). 4/4, medium up swing, swung eighth notes: **quarter = 140** to learn it, work up to 160-180. Each bar has eight note slots of three columns each, so two-digit frets fit. A slot with no fret is a rest; after the last note of a phrase it means "let the note ring". Chord symbols sit above each bar with the bar number. The line under each row of tab labels every note by its role in that bar's chord: `R` root, `3` or `b3`, `5`, `b5`, `6`, `9`, `b7`, `bb7`, `a` for a chromatic approach or enclosure note that is not in the chord, and `*` for a note that the checker script reports and that was checked by hand (see the footnotes). On G6/9 and Ab6/9 the 6th and 9th are chord tones. A repeated note repeats its label.

Written to the `guitar-etude` fingering rule: while a chord lasts, consecutive notes are at most 3 frets apart and on the same or an adjacent string; at a chord change the line moves at most 6 frets; each bar fits a four-fret window. Style devices are numbered as in the `gypsy-jazz-style` skill ("style item 2").


## The idea

One idea, moved through the changes. A one-bar **call** (style item 16) is stated on one chord and restated on the next with exactly the same rhythm and contour, each note moved to the nearest tone of the new chord (voice leading, item 6). The call is: a chord tone on beat 1, a step up on the "&", an eighth rest, a step up on the "&" of 2, the same note again on beat 3 (a **double note**, item 9), a step down, and a quarter rest.

| Bars | Chord | Call | Degrees |
| --- | --- | --- | --- |
| 1, 5, 31 | G6/9 | B D E E D | 3 5 6 6 5 |
| 3 | Ab6/9 | C Eb F F Eb | 3 5 6 6 5 |
| 7 | E7 | B D E E D | 5 b7 R R b7 |
| 9 | A7 | A C# E E C# | R 3 5 5 3 |
| 11 | D7 | A C D D C | 5 b7 R R b7 |
| 13 | G/B | G B D D B | R 3 5 5 3 |
| 14 | Bbo7 | G Bb C# C# Bb | bb7 R b3 b3 R |
| 15 | Am7 | G A C C A | b7 R b3 b3 R |
| 25, 29 | Am7 | C E G G E | b3 5 b7 b7 5 |
| 26 | Cm6 | C Eb G G Eb | R b3 5 5 b3 |
| 27 | G/B | B D G G D | 3 5 R R 5 |
| 30 | D7 | C D F# F# Eb D | b7 R 3 3 a R |

Listen for what stays and what moves. G6/9 and E7 (bars 5-7) share the same three notes, so only the chord under them changes. Ab6/9 moves every note up a half step and back. In bars 13-15 the middle note of the call walks down B, Bb, A with the bass of G/B, Bbo7, Am7. In bars 25-27 the line slides down by half steps: from Am7 to Cm6 only E moves (to Eb), then C and Eb move down to B and D for G/B.

Between the calls, a falling **response** (bars 2, 4, 6, 10 and 12, and the same in bars 18, 20 and 22: rest, three notes down, rest, one note down and back up) leads to the first note of the next call. Four phrases break the pattern at their end: bar 8, and bars 16 and 28 after three calls in a row, and bar 24, which climbs up to the C section. The second A section (bars 17-24) plays the same calls an octave lower, on the A and D strings.

The **classic ending (item 20)** is the b9 to the root over the dominant, resolving into the tonic's 3rd: in bar 30 the call on D7 falls F#, Eb, D, and the D steps down to B, the 3rd of G6/9, on beat 1 of bar 31. Bar 31 is the call in its first form, and bar 32 steps down B, A, G to the root.

The whole etude sits in frets 0-6.

## Tab

```
  G69 1                    G69 2                    Ab69 3                   Ab69 4
e|------------------------|------------------------|------------------------|------------------------|
B|---3-----5--5--3--------|---5--3-----------------|---4-----6--6--4--------|---6--4-----------------|
G|4-----------------------|---------4-----2--4-----|5-----------------------|---------5-----3--5-----|
D|------------------------|------------------------|------------------------|------------------------|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
  3  5     6  6  5            6  5  3     9  3      3  5     6  6  5            6  5  3     9  3

  G69 5                    G69 6                    E7 7                     E7 8
e|------------------------|------------------------|------------------------|---0--------------------|
B|---3-----5--5--3--------|---5--3-----------------|---3-----5--5--3--------|------3--0-----0--------|
G|4-----------------------|---------4-----2--4-----|4-----------------------|------------------1-----|
D|------------------------|------------------------|------------------------|------------------------|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
  3  5     6  6  5            6  5  3     9  3      5  b7    R  R  b7           R  b7 5     5  3

  A7 9                     A7 10                    D7 11                    D7 12
e|---------0--0-----------|---0--------------------|------------------------|------------------------|
B|---2-----------2--------|------2-----------------|---1-----3--3--1--------|---3--1-----------------|
G|2-----------------------|---------2-----0--2-----|2-----------------------|---------2--------2-----|
D|------------------------|------------------------|------------------------|---------------4--------|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
  R  3     5  5  3            5  3  R     b7 R      5  b7    R  R  b7           R  b7 5     3  5

  G/B 13                   Bbo7 14                  A-7 15                   D7 16
e|------------------------|------------------------|------------------------|------------------------|
B|---0-----3--3-----------|---------2--2-----------|---------1--1-----------|------------------------|
G|0--------------4--------|---3-----------3--------|0--2-----------2--------|---2--------------------|
D|------------------------|5-----------------------|------------------------|------4-----------------|
A|------------------------|------------------------|------------------------|---------5-----3--------|
E|------------------------|------------------------|------------------------|------------------------|
  R  3     5  5  3         bb7R     b3 b3 R         b7 R     b3 b3 R            5  3  R     b7

  G69 17                   G69 18                   Ab69 19                  Ab69 20
e|------------------------|------------------------|------------------------|------------------------|
B|------------------------|------------------------|------------------------|------------------------|
G|------------------------|------------------------|------------------------|------------------------|
D|---0-----2--2--0--------|---2--0-----------------|---1-----3--3--1--------|---3--1-----------------|
A|2-----------------------|---------2-----0--2-----|3-----------------------|---------3-----1--3-----|
E|------------------------|------------------------|------------------------|------------------------|
  3  5     6  6  5            6  5  3     9  3      3  5     6  6  5            6  5  3     9  3

  G69 21                   G69 22                   E7 23                    E7 24
e|------------------------|------------------------|------------------------|------------------------|
B|------------------------|------------------------|------------------------|---------0-----3--------|
G|------------------------|------------------------|------------------------|------1-----------------|
D|---0-----2--2--0--------|---2--0-----------------|---0-----2--2--0--------|---2--------------------|
A|2-----------------------|---------2-----0--2-----|2-----------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
  3  5     6  6  5            6  5  3     9  3      5  b7    R  R  b7           R  3  5     b7

  A-7 25                   C-6 26                   G/B 27                   Bbo7 28
e|---------3--3-----------|---------3--3-----------|---------3--3-----------|------0--3-----0--------|
B|---5-----------5--------|---4-----------4--------|---3-----------3--------|---2--------------2-----|
G|5-----------------------|5-----------------------|4-----------------------|------------------------|
D|------------------------|------------------------|------------------------|------------------------|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
  b3 5     b7 b7 5         R  b3    5  5  b3        3  5     R  R  5            b3 b5 bb7   b5 b3

  A-7 29                   D7 30                    G69 31                   G69 32
e|---0-----3--3--0--------|---------2--2-----------|------------------------|------------------------|
B|1-----------------------|1--3-----------4--3-----|---3-----5--5--3--------|------------------------|
G|------------------------|------------------------|4-----------------------|---4--2-----0-----------|
D|------------------------|------------------------|------------------------|------------------------|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
  b3 5     b7 b7 5         b7 R     3  3  a  R      3  5     6  6  5            3  9     R
```

## Practice notes

- **The call (item 16):** learn bar 1 until it is automatic: beat, "&", rest, "&", beat, "&", rest. Keep exactly that rhythm in every call.
- **The double note (item 9):** the note on the "&" of 2 is repeated on beat 3. Accent the first of the two, on the offbeat, so it pushes the line forward.
- **Bars 1-7:** play only the calls (bars 1, 3, 5 and 7) back to back and hear the line move up a half step and back, then stay put while the chord changes to E7.
- **Bars 13-15:** play the second note of each call (B, Bb, A) and hear it follow the bass.
- **Bars 17-24:** the same calls on the A and D strings. Keep the tone full; the low register needs a firmer pick stroke.
- **Bar 30 (item 20):** the Eb is a passing b9, light and short; the weight goes on the D and then on the B at the start of bar 31.
- **Make your own:** write a new one-bar call on G6/9, then move each note to the nearest chord tone of each chord of the form, keeping the rhythm.

Every pitch in the tab was checked against the chord in its bar by script (`.claude/skills/guitar-etude/scripts/check_etude.py`), and so was the fingering rule: inside a chord the biggest jump between notes is 3 frets, at a chord change it is 3 frets, and no bar needs more than a four-fret window. The script reports no problems (it reads the Eb in bar 30 as an approach note to D). The frets run from 0 to 6. The etude has not been played on an instrument; fingerings are one way to play it, not the only way.
