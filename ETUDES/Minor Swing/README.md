# ETUDES: Minor Swing

Three guitar etudes on *Minor Swing* (Reinhardt-Grapelli). Each one is a full 16-bar chorus of the A section, written in tab with chord symbols, bar numbers and a degree line (R, b3, 5, ...) under each row, with the chart's alternate chords in bars 9-12 (Dm7, G13b9, Cmaj7, Fmaj7) and E7b9 in bar 6. Each etude uses two or three numbered items from the `gypsy-jazz-style` skill and names them in its practice notes at the bar where they happen.

| Etude | Idea | Style items | File |
| --- | --- | --- | --- |
| 1. Rising Tide | Arpeggio sweeps through each chord, the register rising to the 14th fret and back to the nut | 2 (phrases end on the 9th and 6th of Am6), 6 (voice leading), 12 (ascending G#dim7 over E7b9) | [etude-1-rising-tide.md](etude-1-rising-tide.md) |
| 2. Chromatic Rails | Enclosures and approach notes into chord tones, each target on a beat | 1 (enclosures, with a double chromatic enclosure from below), 13 (descending A harmonic minor over E7b9), 14 (chromatic run into Dm7) | [etude-2-chromatic-rails.md](etude-2-chromatic-rails.md) |
| 3. Motif in Motion | One one-bar call moved through the changes to the nearest chord tones, in the first position | 16 (sequenced riff), 9 (double notes), 20 (descending minor 6 ending) | [etude-3-motif-in-motion.md](etude-3-motif-in-motion.md) |

Every note was checked by script against the chord in its bar (approach notes and enclosures against the note they lead to), and against the `guitar-etude` fingering rule: while a chord lasts, consecutive notes are at most 3 frets apart on the same or an adjacent string; at a chord change the move is at most 6 frets (these etudes use 4 at most); each bar fits a four-fret window. The script reports three notes on purpose: the 9th that ends a phrase in etude 1 (read as an approach note), and the double chromatic enclosure and the chromatic run in etude 2. Each is marked `*` in the degree line, explained in a footnote and was checked by hand. The tabs sit in frets 0-14. They have not been played on an instrument.

Run the check yourself: `python3 .claude/skills/guitar-etude/scripts/check_etude.py "ETUDES/Minor Swing/etude-1-rising-tide.md"`.

Chart source: `SONGS/minor-swing.md`. Arpeggio and scale definitions: `.claude/skills/music-theory-arpeggios` and `.claude/skills/music-theory-scales`. Style devices: `.claude/skills/gypsy-jazz-style`.
