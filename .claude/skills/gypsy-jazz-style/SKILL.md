---
name: gypsy-jazz-style
display-name: Gypsy Jazz Style
description: Style guide for gypsy jazz lead lines, used with guitar-etude so an etude sounds like the style and not only plays well. Lists the devices to draw on (enclosures around arpeggio notes, ending a phrase on the 9th or 13th, chromatics, voice leading, diminished and harmonic minor over the dominant, triplet sweeps, octaves, rest-stroke picking, classic endings) with how to write, label and check each one.
---

# Gypsy Jazz Style

`guitar-etude` makes an etude **playable**: chord tones, the proximity rule, the fret window. This skill makes it **sound like gypsy jazz**. Load it whenever you write or revise an etude, and whenever a student asks how a line or lick gets its gypsy jazz sound.

How to use it:

- **Pick two or three items per etude**, chosen to serve the etude's one idea. Use a few devices per phrase, not all of them in every bar.
- **Every item still obeys `guitar-etude`.** The proximity rule, the fret window and the chord check come first. A device that breaks them gets rewritten, not excused.
- **Name the device in the practice notes**, at the bar where it happens, so the student knows what to listen for.
- **Label it in the degree line.** `a` marks a note outside the chord (approach or enclosure); extensions such as `9` and `13` use their own number.

The items are numbered so they can be referred to ("use style items 1 and 2").

---

## 1. Enclosures

An enclosure **surrounds an arpeggio note** before landing on it: one note above the target, one note below, then the target. It is the most common way gypsy jazz players dress up a plain arpeggio, and it makes a chord tone sound "arrived at" instead of just played.

### The shapes

| Shape | Notes (target A) | Notes in the line | Checker |
| --- | --- | --- | --- |
| **Chromatic, above first** | half step above, half step below, target | `Bb G# A` | passes as an enclosure |
| **Chromatic, below first** | half step below, half step above, target | `G# Bb A` | passes as an enclosure |
| **Scale step above, chromatic below** | scale note above, half step below, target | `B G# A` | the scale note fails unless it is a chord tone: mark it with `*` and a footnote |
| **Extended (four notes)** | chord tone above, half step above, half step below, target | `C Bb G# A` (over Am6) | passes when the first note is a chord tone |
| **Double chromatic from below** | half step above, whole step below, half step below, target | `C A Bb B` (target B) | fails: mark the run with `*` and check by hand |

Start with the chromatic shapes. Add the scale-step and extended shapes once the student hears the basic one.

### Double chromatic from below

This is one of the most common enclosures in gypsy jazz. Touch the note a half step **above** the target, drop to the whole step **below**, then climb chromatically into the target: `C A Bb B` for target B. The two chromatic notes from below give it its forward push.

- **Rhythm:** three enclosing eighths, then the target on a strong beat. For a target on beat 3, start the enclosure on the "&" of 1.
- **Best targets:** the 3rd of a major or dominant chord (B over G6 or G7), the root, or the 5th.
- **One string is easiest:** the four notes sit in a 4-fret window (frets 5, 2, 3, 4 below), and the drop from the first note to the second is exactly 3 frets, the proximity limit.
- **Checker:** `check_etude.py` accepts at most two non-chord notes, each a half step from the target, so it reports this shape as notes outside the chord. Mark the run with `*`, add a footnote ("* double chromatic enclosure from below, style item 1"), and say in the etude that it was checked by hand.

```
  G6 1
e|------------------------|
B|------------------------|
G|---5--2--3--4-----------|
D|------------------------|
     a  a  a  3
```

### Rules for writing them

- **Target an arpeggio note:** root, 3rd, 5th, 6th or 7th of the bar's chord. The 3rd and the root are the strongest targets; enclosing the 3rd is the classic sound.
- **Land the target on the beat**, ideally a strong one (1 or 3). In swung eighths the two enclosing notes fill the beat before it: the target on beat 3 means the enclosure sits on beat 2 and its "&".
- **Resolve right away.** Nothing goes between the enclosure and its target.
- **Keep it in one hand position.** The notes are a semitone or a step from the target, so on one string they sit within 2 frets. Across strings, check the frets against the 3-fret rule.
- **One or two per phrase.** An enclosure before every chord tone sounds mechanical.
- **Into a chord change:** an enclosure is a good way to land on the nearest chord tone of the new chord. The enclosure belongs to the new chord's target, so the chord check and the 5-6 fret change-over limit apply to the move from the old chord's last note to the first enclosing note.

### Example

The enclosure `Bb G# A` lands on the root of Am6, then the line climbs the arpeggio.

```
  Am6 1
e|------------------------|
B|---------------5--------|
G|------------5-----5-----|
D|---8--6--7-----------7--|
     a  a  R  b3 5  b3 R
```

---

## 2. End a phrase on the 9th or 13th

Gypsy jazz phrases often **end on a colour note instead of the root**: the 9th, or the 13th (the 6th). Ending on the root sounds finished and plain; ending on the 9th or 6th leaves the sweet, open sound that Django's lines are known for.

### Which note on which chord

| Chord | 9th | 13th (6th) | Notes |
| --- | --- | --- | --- |
| **Minor 6** (Am6) | B | F# | The 6th is already in the chord. The 9th over minor 6 is the signature ending. |
| **Major 6 / 6/9** (C6, G69) | D (on C) | A (on C) | Either works; the 6/9 chord holds both. |
| **Dominant 7** (E7) | F# (natural 9) | C# (13) | Use b9 (F) or b13 (C) instead when the next chord is minor, such as E7 to Am. |
| **Major 7** (Cmaj7) | D | A | Fine on the last note; the 6th is the softer choice. |
| **Minor 7 / m7b5** | 9 on m7 only | avoid | Rarely a phrase ending in this style. |

Over a minor chord, the 13th is the **natural 6th** (F# over Am), never the flat 6th (F).

### Rules for writing them

- **Only at the end of a phrase**: the last note before a rest, held for a quarter note or longer. Inside a running line the same note is a passing note and gets labelled `a`, not `9`.
- **Land it on a strong beat** (1 or 3), or on the "&" of 4 tied over, the anticipated landing that swing likes.
- **Reach it by step** from a chord tone (B from A or C over Am6), or with an enclosure (style item 1). Do not leap to it.
- **Hold it and let it ring.** Follow it with a rest of at least an eighth note.
- **Once or twice per etude.** Pair it with root or 3rd endings elsewhere so the colour stands out.

### Labelling and checking

- In the degree line, write `9`, `b9`, `13` or `b13` under the note. On a minor 6 or major 6 chord, the 6th keeps its usual label `6`.
- `check_etude.py` only knows the tones listed for each chord. A 9th or 13th that is not in that list (for example B over Am6) will be **reported as not in the chord**. That is expected: mark the note with `*`, add a footnote ("* 9th, phrase-ending colour note, style item 2"), and say in the etude that the script's report on that note was checked by hand.

### Example

A phrase over Am6 that climbs the arpeggio in 5th position and ends on the 9th, B, reached by step from A, landing on beat 3 and held for the rest of the bar.

```
  Am6 1
e|---------5--7-----------|
B|------5-----------------|
G|---5--------------------|
D|7-----------------------|
  R  b3 5  R  9
```

Every move is 2 frets or less, and the whole bar sits in frets 5-7. The B on beat 3 will be reported by the checker; that is the `*` footnote case above.

---

## 3. Swing feel

Swung eighth notes, with the accent on the offbeats. Start phrases on the "&" of 1 (an eighth rest first) as often as on the beat. Land on chord tones on beats 1 and 3, and let the offbeats carry the decoration.

## 4. Arpeggios as the backbone

Minor 6th over the minor tonic, the dim7 built on the 3rd over a dominant (see `music-theory-arpeggios`). Plain sweeps are the base; the other items dress them.

## 5. Chromatic approach notes and runs

A chromatic approach is one semitone below or above a chord tone, played just before it on a weak beat. A short chromatic run of three or four notes should end on a chord tone on a strong beat. Approach notes (with enclosures and the phrase-ending colour notes of item 2) are the only notes allowed outside the chord, and each approach note must be followed by its target.

## 6. Voice leading

Join chords by the smallest move: the last note of one bar steps to the nearest chord tone of the next. The classic moves are the 7th of a dominant falling to the 3rd of the tonic (D of E7 down to C of Am6) and the leading tone rising to the root (G# to A). Plan the chord-change landing before writing the bar.

## 7. Pauses

Rests are part of the line. Leave an eighth or quarter rest before a chord change, or after a long run, so the hand can move and the phrase can breathe. A bar that is full from beat 1 to the last eighth is a warning sign.

## 8. Double stops

Two notes struck together on adjacent strings: thirds, sixths and octaves, used as accents on a strong beat or at the end of a phrase. Both notes must be tones of the chord. The pair counts as one position for the proximity rule, so measure the distance from the lower note. In tab the two frets are stacked in the same slot. The checker script does not read stacked notes yet, so say in the etude that double stops were checked by hand.

## 9. Double notes

The same pitch played twice in a row, as a repeated eighth note, to give the line a rhythmic push. Repeats cost nothing under the distance rule (0 frets). Use them on the offbeat, not on every beat.

## 10. Slides and hammer-ons

The usual ornaments: a slide into a chord tone (`/`), a hammer-on or pull-off on a weak beat (`h`, `p`), a fast grace note. Use the symbols from `guitar-tablature` and give the legend once.

## 11. Bends

Rare in gypsy jazz and best kept small: a half-step bend into a chord tone, once or twice per etude. The note counts at its target pitch for every check.

---

## 12. Diminished over the dominant (favor ascending)

Over a dominant 7th chord that resolves (E7 to Am), play the **dim7 arpeggio a half step above the root**: F dim7 over E7, which holds the same notes as G# dim7 (`G# B D F`). These are the 3rd, 5th, b7 and b9 of E7b9, so every note is a chord tone of E7b9. The **half-whole diminished scale** from the root (`E F G G# A# B C# D`) is the scale version of the same sound (see `music-theory-scales`).

- **Direction: favor ascending about 70% of the time.** With one diminished run in an etude, make it ascend. With three, two ascend and one descends. Ascending runs climb the neck and resolve upward by a half step (G# to A, or F up into the next chord's tone); descending runs fall from the b9 (F to E).
- **Only over a dominant chord** (or a written dim7 chord). Over a minor or major tonic it sounds wrong.
- **Resolve at the chord change** to the nearest chord tone of the next chord: G# to A, F to E, D to C, B to C.
- The dim7 shape repeats every 3 frets, so the same fingering moves up the neck in minor thirds. Use that for long ascending runs, with a string change to stay inside the fret window.
- Label the degree line against the dominant's root: `3 5 b7 b9`.

```
  E7b9 1                    Am6 2
e|---------------4--------|5-----------------------|
B|---------3--6-----------|------------------------|
G|------4-----------------|------------------------|
D|---6--------------------|------------------------|
     3  5  b7 b9 3         R
```

Ascending G# dim7 from beat 1's "&", a pause, then G# rises a half step to the root of Am6. Every move is 3 frets or less, and the checker passes it.

## 13. Harmonic minor over the dominant (favor descending)

Over the V7 of a minor key (E7 in A minor), play the **harmonic minor of the key**: A harmonic minor, `A B C D E F G#`. Over E7 it gives the b9 (F) and the major 3rd (G#), and the augmented second between F and G# is the most "gypsy" interval there is.

- **Direction: favor descending about 80% of the time.** With one harmonic minor run in an etude, make it descend. With five, four descend. The classic line falls from the b9 down the scale to G# and resolves up to A on the next chord.
- **Chord tones on the beats.** Starting on F on beat 1, a descending run of eighths puts F, D, B and G# (all tones of E7b9) on the beats, and C and A fall on the offbeats as half-step approach notes. Keep that alignment.
- **Resolve at the change:** G# up to A, or B up to C, or F down to E.
- Label passing notes `a`; label chord tones against the dominant's root.

```
  E7b9 1                    Am6 2
e|------------------------|------------------------|
B|6--5--------------------|------------------------|
G|------7--5--4-----------|------------------------|
D|---------------7--6-----|7-----------------------|
  b9 R  b7 a  5  a  3      R
```

A descending run in a 4-7 fret window, resolving G# to A. The checker passes it and reads C and A as approach notes.

## 14. Chromatic runs into a target

A longer chromatic line (4 to 8 notes) that climbs or falls by half steps into a chord tone, landing on a strong beat, usually beat 1 of the next bar.

- **Start on a chord tone and end on a chord tone.** The run is the bridge between them.
- **Change strings to stay in position.** A run of more than four notes on one string breaks the fret window; move to the next string once the run reaches the edge of the window (for example frets 5-6-7-8 on the G string, then continue on the B string from fret 4).
- **Once per etude** at most; it is a big gesture.
- **Checker:** the script accepts at most two notes in a row outside the chord, so a longer run is reported. Mark it with `*`, footnote it ("* chromatic run, style item 14") and check it by hand.

## 15. Triplet arpeggio sweeps

Eighth-note triplets over an arpeggio, swept with the pick across the strings, often crossing the beat so the arpeggio shape and the beat do not line up. Very common in Django's lines, often over minor 6 and dim7 shapes.

- **One note per string** for a sweep; the shape is usually a 3- or 4-note arpeggio repeated up or down an octave.
- **Grid:** a triplet bar has 12 slots, not 8. State the triplet grid above the block, write the bar with 12 three-column slots, and say that the checker (which reads 8 slots) could not check it, so it was checked by hand.
- Land the last note of the sweep on a chord tone on a strong beat.

## 16. Sequenced riff (call and response)

A short figure (two to four beats) stated once, then repeated through the changes, adjusted at each chord to the nearest chord tones while keeping its rhythm and contour.

- **Keep the rhythm exactly the same**; move the notes as little as possible (voice leading, item 6).
- Two or three statements, then break the pattern for the end of the phrase.
- Good for etudes that drill one shape through a progression.

## 17. Tremolo on a held note

Fast down-up picking on one long note, usually the last note of a phrase, often the 9th or 6th from item 2.

- Write the note once and mark the tremolo with `tr` on a line above the tab, over the slots it lasts; add `tr` to the legend.
- Use it for one held note per etude, not as a filler.

## 18. Octaves

The melody played in octaves: two notes, the same pitch an octave apart, struck together with the string between them muted by the fretting hand.

- **Shapes:** E string to D string and A string to G string, the upper note 2 frets higher; D string to B string and G string to e string, the upper note 3 frets higher.
- Both notes are stacked in the same slot, with an `x` on the muted string between them. The proximity rule measures from the lower note.
- The checker does not read stacked notes, so check octave passages by hand.
- Use for a short melody statement or a climax, not a long passage.

## 19. Rest-stroke picking

Gypsy jazz picking: every move to a **higher string** starts with a **downstroke**, a rest stroke that falls onto the next string. Notes on the same string alternate down and up. Moving to a lower string usually takes an upstroke.

- **Do not show picking marks in tablature unless the user asks for them.** Apply this item silently by choosing fingerings that suit rest-stroke picking.
- When the user asks for picking marks, put picking directions on their own line under the degree line: `v` down, `^` up (as in `guitar-tablature`).
- Prefer fingerings that put string changes on downstrokes; it is one more reason to choose one string over another.

## 20. Classic endings

The style has a small set of cadence figures that close a tune or a chorus. Use one in the last two bars of an etude.

- **Descending minor 6 arpeggio** from the 6th or 9th down to the root (`F# E C A` over Am6).
- **b9 to root** over the V7, resolving into the tonic's 3rd or root (F E, then C over Am6).
- **Ending on a colour note** (item 2) held with tremolo (item 17).
- **A final 6/9 or minor 6 double stop** (item 8) on beat 1 of the last bar.

Write these from the chord tones; do not copy a recorded lick note for note.

---

## Keep it in proportion

A good etude has one clear idea (see `guitar-etude`, "Process") and two or three of these items that serve it. When an etude is built to drill one item, say so in its one-line purpose ("drills style item 1: enclosures on the 3rd").
