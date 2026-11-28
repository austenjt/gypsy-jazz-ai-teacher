# ETUDES: Hungaria

Three guitar etudes on *Hungaria* (Django Reinhardt), key of G. Each one is a full 32-bar chorus (A, B, A, C), written in tab with chord symbols, bar numbers and a degree line (R, 3, 5, ...) under each row. Each etude uses two or three numbered items from the `gypsy-jazz-style` skill and names them in its practice notes at the bar where they happen. Chart: `SONGS/hungaria.md`.

| Etude | Idea | Style items | File |
| --- | --- | --- | --- |
| 1. Six-Nine Sweeps | Arpeggio sweeps on the G6/9 sound; Ab6/9 gets the same line a half step higher | 2 (phrases end on the 6th and the 9th of G6/9), 6 (voice leading), 12 (ascending dim7 sweeps on Bbo7) | [etude-1-six-nine-sweeps.md](etude-1-six-nine-sweeps.md) |
| 2. Side Steps | Every note outside a chord is a side step into a chord tone on a beat; offbeat phrase starts and double notes | 1 (enclosures, opening with a double chromatic enclosure from below), 5 (approach notes), 14 (chromatic run into E7) | [etude-2-side-steps.md](etude-2-side-steps.md) |
| 3. One Shape, Many Chords | One one-bar call moved through every chord of the form to the nearest chord tones, in frets 0-6 | 16 (sequenced riff), 9 (double notes), 20 (b9 to root over D7, into the 3rd of G) | [etude-3-one-shape-many-chords.md](etude-3-one-shape-many-chords.md) |

Every note was checked by script against the chord in its bar (approach notes and enclosures against the note they lead to), and against the `guitar-etude` fingering rule: while a chord lasts, consecutive notes are at most 3 frets apart on the same or an adjacent string; at a chord change the move is at most 6 frets (these etudes use 5 at most); each bar fits a four-fret window. The script reports two notes on purpose, both in etude 2: the double chromatic enclosure in bar 1 and the chromatic run in bar 22. Each is marked `*` in the degree line, explained in a footnote and was checked by hand. The tabs sit in frets 0-13. They have not been played on an instrument.

Run the check yourself: `python3 .claude/skills/guitar-etude/scripts/check_etude.py "ETUDES/Hungaria/etude-1-six-nine-sweeps.md"`.
