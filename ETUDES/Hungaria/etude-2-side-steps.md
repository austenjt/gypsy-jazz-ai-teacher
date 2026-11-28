# Etude 2: Side Steps

**Purpose:** drills style item 1, enclosures, with chromatic approach notes on the offbeats and one chromatic run into a chord change (style items 1, 5 and 14).

Chart: *Hungaria* (Django Reinhardt), key of G, the 32-bar form from the iReal chart: G6/9 G6/9 Ab6/9 Ab6/9 / G6/9 G6/9 E7 E7 (A), A7 A7 D7 D7 / G/B Bbo7 Am7 D7 (B), the A again, then Am7 Cm6 G/B Bbo7 / Am7 D7 G6/9 G6/9 (C). Ab6/9 is a passing chord a half step above the tonic, and Bbo7 is a dim7 passing chord (the bass walks B, Bb, A). See `SONGS/hungaria.md`.

Standard tuning `E A D G B e`. Notes are named in written guitar pitch (the sounding pitch is an octave lower). 4/4, medium up swing, swung eighth notes: **quarter = 140** to learn it, work up to 160-180. Each bar has eight note slots of three columns each, so two-digit frets fit. A slot with no fret is a rest; after the last note of a phrase it means "let the note ring". Chord symbols sit above each bar with the bar number. The line under each row of tab labels every note by its role in that bar's chord: `R` root, `3` or `b3`, `5`, `b5`, `6`, `9`, `b7`, `bb7`, `a` for a chromatic approach or enclosure note that is not in the chord, and `*` for a note that the checker script reports and that was checked by hand (see the footnotes). On G6/9 and Ab6/9 the 6th and 9th are chord tones. A repeated note repeats its label.

Written to the `guitar-etude` fingering rule: while a chord lasts, consecutive notes are at most 3 frets apart and on the same or an adjacent string; at a chord change the line moves at most 6 frets; each bar fits a four-fret window. Style devices are numbered as in the `gypsy-jazz-style` skill ("style item 2").


## The idea

Rhythmic and chromatic. Every note outside a chord is a side step into a chord tone: it sits on an offbeat (or on beat 2 or 4) and the chord tone it leads to falls on the next eighth, usually on beat 1 or 3. Nine phrases start on the "&" of 1 after an eighth rest (bars 1, 4, 10, 12, 14, 18, 22, 28 and 30, the swing feel of style item 3), every bar has at least one rest (item 7), and bars 2, 12, 18 and 24 repeat a note on the offbeat as a **double note** (item 9). Three style items carry the idea:

- **Enclosures (item 1).** The etude opens with the **double chromatic enclosure from below** into B, the 3rd of G6/9: C, then A, Bb, B on beat 3 (bar 1). Chromatic enclosures, one note above and one below the target, then the target on beat 3: around D (bar 5), around A, the 5th of D7 (bar 11), around B, the 3rd of G6/9 (bars 17 and 31), and around G for the last note (bar 32).
- **Chromatic approach notes (item 5).** A single note a half step above or below a chord tone, played just before it: from below in bars 3, 4, 6, 8, 13, 15, 19, 20, 21, 25, 26, 29 and 30; from above in bars 7, 9, 10, 16, 23 and 27.
- **A chromatic run into a target (item 14).** Bar 22 climbs by half steps from D, on beat 2, through D# E F F# G and lands on G#, the 3rd of E7, on beat 1 of bar 23. It climbs the G string (frets 7-10), then crosses to the B string to stay in position.

Chord changes are almost all a half step or a common tone, so the side steps also join the chords.

## Tab

```
  G69 1                    G69 2                    Ab69 3                   Ab69 4
e|------------------0-----|------------------------|------------------------|------------------------|
B|---1-----------3--------|3-----------------------|---------------4--6-----|---6--4--3--4-----------|
G|------2--3--4-----------|------4--4--2-----------|------5--4--5-----------|---------------5--------|
D|------------------------|---------------5--------|6-----------------------|------------------------|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
     a* a  a  3  5  6      5     3  3  9  R         R     3  a  3  5  6         6  5  a  5  3

  G69 5                    G69 6                    E7 7                     E7 8
e|------------------3-----|5-----3--2--3-----------|------4--5--4-----------|------------------------|
B|------4--2--3--5--------|---------------5--3-----|5--------------5--3-----|3-----------------------|
G|4-----------------------|------------------------|------------------------|------4--3--4--1--------|
D|------------------------|------------------------|------------------------|------------------------|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
  3     a  a  5  6  R      9     R  a  R  6  5      R     3  a  3  R  b7     b7    5  a  5  3

  A7 9                     A7 10                    D7 11                    D7 12
e|---------------0--3-----|---3--0--1--0-----------|------------------------|---2--5--5--2-----------|
B|------2--3--2-----------|---------------2--------|3--------------1--3-----|------------------3-----|
G|2-----------------------|------------------------|------3--1--2-----------|------------------------|
D|------------------------|------------------------|------------------------|------------------------|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
  R     3  a  3  5  b7        b7 5  a  5  3         R     a  a  5  b7 R         3  5  5  3     R

  G/B 13                   Bbo7 14                  A-7 15                   D7 16
e|------------3--2--3-----|---3--0-----------------|---------------0--3-----|------5--6--5-----------|
B|3--2--3-----------------|---------2--------------|------1--0--1-----------|7--------------7--------|
G|------------------------|------------3-----------|2-----------------------|------------------------|
D|------------------------|------------------------|------------------------|------------------------|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
  5  a  5     R  a  R         bb7b5 b3 R            R     b3 a  b3 5  b7     3     5  a  5  3

  G69 17                   G69 18                   Ab69 19                  Ab69 20
e|---------------10-------|---12-10-10-------------|------------------11----|11----------------------|
B|------13-11-12----------|------------12----10----|------13-12-13----------|------13----11-10-11----|
G|12----------------------|------------------------|13----------------------|------------------------|
D|------------------------|------------------------|------------------------|------------------------|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
  R     a  a  3  5            6  5  5  3     9      R     3  a  3     5      5     3     9  a  9

  G69 21                   G69 22                   E7 23                    E7 24
e|------------------------|------------------------|------7--8--7-----------|------------------------|
B|10----8--7--8-----------|---------------6--7--8--|9--------------9--------|------------------------|
G|---------------9--7-----|------7--8--9-----------|------------------9-----|7-----4--4--------------|
D|------------------------|---9--------------------|------------------------|------------6-----------|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
  9     R  a  R  6  5         3  5  a  6  a* a* R   3     5  a  5  3  R      b7    5  5  3

  A-7 25                   C-6 26                   G/B 27                   Bbo7 28
e|------------------------|------3--2--3-----5-----|------7--8--7-----10----|---9--6-----------------|
B|------------5--4--5-----|4-----------------------|8-----------------------|---------8--------------|
G|------5-----------------|------------------------|------------------------|------------9-----------|
D|7-----------------------|------------------------|------------------------|------------------------|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
  R     b3    5  a  5      b3    5  a  5     6      R     3  a  3     5         b3 R  bb7b5

  A-7 29                   D7 30                    G69 31                   G69 32
e|------------------------|------------------------|------8--6--7-----5-----|7-----------------------|
B|------------------------|---------------7--------|8-----------------------|------9--7--8-----------|
G|9-----------------------|------5--6--7-----------|------------------------|------------------------|
D|------10-9--10----7-----|---7--------------------|------------------------|------------------------|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
  5     b3 a  b3    R         5  b7 a  R  3         R     a  a  3     9      3     a  a  R
```

\* Bar 1: double chromatic enclosure from below (style item 1), C then A Bb into B. Bar 22: chromatic run (style item 14), D D# E F F# G into the G# of bar 23. The checker script accepts at most two notes outside the chord, each a half step from the target, so it reports the C in bar 1 and the F in bar 22. Both were checked by hand: each figure starts on or next to a chord tone, moves by half steps (the C to A drop in bar 1 is 1 fret across two strings) and lands on a chord tone on a strong beat.

## Practice notes

- **Light, then heavy.** Play every `a` note softly and lean on the chord tone after it.
- **Bar 1 (item 1):** the double chromatic enclosure. Play C, A, Bb, B slowly as three pickups and a target, B on beat 3. Then the same shape in bars 17 and 31 with only two enclosing notes: compare them.
- **Bars 5 and 11 (item 1):** the target is the middle note of three frets (frets 4-2-3 in bar 5 on the B string, frets 3-1-2 in bar 11 on the G string).
- **Bar 22 (item 14):** the run is four frets on the G string and three on the B string. Keep the eighths even and accent the G# on beat 1 of bar 23.
- **Bars 17-20:** this part sits at frets 10-13. Move up during the rest at the end of bar 16.
- **Bar 32:** the last enclosure, Ab and F# around G. Land the G on beat 3 and let it ring.

Every pitch in the tab was checked against the chord in its bar by script (`.claude/skills/guitar-etude/scripts/check_etude.py`), and so was the fingering rule: inside a chord the biggest jump between notes is 3 frets, at a chord change it is 5 frets, and no bar needs more than a four-fret window. The script's two reports (bars 1 and 22) are explained in the footnote. The frets run from 0 to 13. The etude has not been played on an instrument; fingerings are one way to play it, not the only way.
