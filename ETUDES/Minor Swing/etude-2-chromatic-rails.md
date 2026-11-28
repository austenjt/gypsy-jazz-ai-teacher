# Etude 2: Chromatic Rails

**Purpose:** drills style item 1, enclosures, with chromatic approach notes, one harmonic minor run and one chromatic run into a chord tone (style items 1, 13 and 14).

Chart: *Minor Swing* (Reinhardt-Grapelli), A minor, the 16-bar A section as written in the iReal chart: Am6 Am6 Dm6 Dm6 / E7 E7 Am6 Am6 / Dm6 Dm6 Am6 Am6 / Bb7 E7 Am6 E7, here played with the chart's alternate chords in bars 9-12 (Dm7, G13b9, Cmaj7, Fmaj7) and with the b9 colour on E7 in bar 6 (E7b9). See `SONGS/minor-swing.md`.

Standard tuning `E A D G B e`. Notes are named in written guitar pitch (the sounding pitch is an octave lower). 4/4, swung eighth notes: **quarter = 160** to learn it, work up to 180-200. Each bar has eight note slots of three columns each, so two-digit frets fit. A slot with no fret is a rest; after the last note of a phrase it means "let the note ring". Chord symbols sit above each bar with the bar number. The line under each row of tab labels every note by its role in that bar's chord: `R` root, `3` or `b3`, `5`, `6`, `7` or `b7`, `9`, `b9`, `a` for a chromatic approach or enclosure note that is not in the chord, and `*` for a note that the checker script reports and that was checked by hand (see the footnotes). A repeated note repeats its label.

Written to the `guitar-etude` fingering rule: while a chord lasts, consecutive notes are at most 3 frets apart and on the same or an adjacent string; at a chord change the line moves at most 6 frets; each bar fits a four-fret window. Style devices are numbered as in the `gypsy-jazz-style` skill ("style item 2").


## The idea

Rhythmic and chromatic. Every note outside a chord leads straight into a chord tone, and that chord tone always falls on a beat; the leading notes sit on the offbeats and on beats 2 and 4. Three phrases start on the "&" of 1 after an eighth rest (bars 1, 4 and 5, style item 3), and every bar has at least one rest (item 7). Every chord change is a half step or a common tone. Three style items carry the idea:

- **Enclosures (item 1).** Chromatic enclosures, one note above and one below, then the target on beat 3: around C, the b3 of Am6 (bar 1); around E (bar 7); around D, the 5th of G13b9 (bar 10); and around A (bar 15). Bar 3 has the **double chromatic enclosure from below** into A, the 5th of Dm6: Bb above, then G, G#, A, all on the high e string (frets 6, 3, 4, 5).
- **Harmonic minor over the dominant, descending (item 13).** Bar 6 falls down A harmonic minor from F, the b9 of E7b9: F E D C B A G#. The chord tones F, D, B and G# fall on the beats, C and A on the offbeats, and the G# resolves up to A on beat 1 of bar 7.
- **A chromatic run into a target (item 14).** Bar 8 falls from A on beat 3 by half steps, A G# G F#, and lands on F, the b3 of Dm7, on beat 1 of bar 9.

The other notes outside the chords are single **chromatic approach notes** (item 5), a half step from the chord tone after them: D# to E (bar 2), E to F (bar 4), A# to B (bar 5), G# to A (bars 9 and 12), D# to E (bar 11), C# to D (bar 13), C to B (bar 14) and A# to B (bar 16).

## Tab

```
  Am6 1                    Am6 2                    Dm6 3                    Dm6 4
e|---------------0--2-----|5-----2-----------------|---6--3--4--5-----------|------------5--7--5-----|
B|------2--0--1-----------|---------4--5-----------|6--------------6--3-----|---6--5--6--------------|
G|---2--------------------|------------------------|------------------------|------------------------|
D|------------------------|------------------------|------------------------|------------------------|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
     R  a  a  b3 5  6      R     6  a  5            b3 a* a* a* 5  b3 R         b3 a  b3 5  6  5

  E7 5                     E7b9 6                   Am6 7                    Am6 8
e|---4--7--6--7--4--------|------------------------|------------------------|------------5--4--3--2--|
B|------------------5-----|6--5--------------------|------6--4--5-----------|5--------5--------------|
G|------------------------|------7--5--4-----------|---5--------------5-----|---5--------------------|
D|------------------------|---------------7--6-----|7-----------------------|------------------------|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
     3  5  a  5  3  R      b9 R  b7 a  5  a  3      R  b3 a  a  5     b3     5  b3    5  R  a* a* 6

  Dm7 9                    G13b9 10                 Cmaj7 11                 Fmaj7 12
e|------5--4--5-----------|---------------1--4-----|------------------7-----|8-----------------------|
B|6--------------6--------|------4--2--3-----------|8--------------8--------|------10-9--10----------|
G|------------------7--5--|4-----------------------|------9--8--9-----------|---------------10-9-----|
D|------------------------|------------------------|------------------------|------------------------|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
  b3    5  a  5  b3 R  b7  3     a  a  5  b7 b9     5     3  a  3  5  7      5     3  a  3  R  7

  Bb7 13                   E7 14                    Am6 15                   E7 16
e|------------------4-----|4-----------------------|------------------0-----|0-----------------------|
B|6--------------6--------|---5--3-----------------|1--------------1--------|---3--------------------|
G|------7--6--7-----------|---------5--4-----------|------3--1--2-----------|------4--3--4-----------|
D|------------------------|------------------------|------------------------|------------------6-----|
A|------------------------|------------------------|------------------------|------------------------|
E|------------------------|------------------------|------------------------|------------------------|
  5     3  a  3  5  b7     3  R  b7 a  5            b3    a  a  R  b3 5      R  b7 5  a  5     3
```

\* Bar 3: double chromatic enclosure from below (style item 1), Bb G G# into A. Bar 8: chromatic run (style item 14), A G# G F# into the F of bar 9. The checker script accepts at most two notes outside the chord, each a half step from the target, so it reports the Bb in bar 3 and the G# in bar 8. Both runs were checked by hand: each starts on a chord tone, moves by half steps (the Bb to G drop in bar 3 is 3 frets on one string) and lands on a chord tone on a strong beat.

## Practice notes

- **Every leading note is light, every target is heavy.** Play the `a` notes softly and put the weight on the chord tone after them.
- **Bars 1, 7, 10 and 15 (item 1):** the same enclosure rhythm each time, target on beat 3. Play the four bars back to back until the shape is automatic.
- **Bar 3 (item 1):** the double chromatic enclosure. Slowly on the e string: 6, 3, 4, 5, with the first finger on fret 3. The drop from 6 to 3 is the hard part; the climb back up is three frets in a row.
- **Bar 6 (item 13):** the harmonic minor run is the gypsy sound of the tune. Listen for the jump from F down past E D C B A to G#, and the G# pulling up to A.
- **Bar 8 (item 14):** one string, fingers 4-3-2-1, then cross to the B string for the F. Let the F land on beat 1 of bar 9 with an accent.
- **Bars 9-14:** every bar has one approach note into beat 3. Say the target note's name as you play it.

Every pitch in the tab was checked against the chord in its bar by script (`.claude/skills/guitar-etude/scripts/check_etude.py`), and so was the fingering rule: inside a chord the biggest jump between notes is 3 frets, at a chord change it is 4 frets, and no bar needs more than a four-fret window. The script's two reports (bars 3 and 8) are explained in the footnote. The frets run from 0 to 10. The etude has not been played on an instrument; fingerings are one way to play it, not the only way.
