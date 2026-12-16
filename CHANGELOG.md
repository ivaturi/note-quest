# Changelog

Newest first. Each release carries the same plain summary that goes on its GitHub Release and pull request.

## Unreleased

- No more UI jumps: the question area keeps one fixed height, so the staff and keyboard never move. When a step is solved, its answer, fact and Wonder question replace the question in place; long messages scroll inside the bubble ([#28](https://github.com/ivaturi/note-quest/issues/28)).
- New **Comic** theme replaces Ink: an original comic-book look on a night page, with heavy ink panels, Ben-Day dots, off-register pink and cyan print, a graffiti logo, caption boxes and changing burst words (YES!, BAM!, ZING!). It has one short glitch, only when he gets something right. The staff and keys stay plain. Anyone saved on Ink lands on Comic ([#30](https://github.com/ivaturi/note-quest/issues/30), [#22](https://github.com/ivaturi/note-quest/issues/22)).
- Published on GitHub Pages: the live app at https://ivaturi.github.io/note-quest/ (from `main`) and a preview of the pull request under review at https://ivaturi.github.io/note-quest/dev/ ([#18](https://github.com/ivaturi/note-quest/issues/18)). The preview saves progress separately from the live app.

## v0.1 (pending acceptance, 2026-12-16)

The first frozen build of Note Quest, ready for a playtest. Milestone: [v0.1](https://github.com/ivaturi/note-quest/milestone/1).

**What's new for the player**

- Three quests (*The staff is a ladder*, *Landmark notes*, *Crack the code*), three steps each, some with a guess first and a Wonder question at the end. Finishing them cracks the secret code of the lines and spaces.
- Note Rush: 60-second reading rounds in three levels, with score, streak and best.
- Four real pieces to read and play: Twinkle Twinkle, Ode to Joy, Minuet in G and Für Elise, the last two unlocked by Note Rush streaks.
- Keys start blank; hints step up from letters to landmark staffs, never giving the answer. The right letter in the wrong octave always counts as a discovery.
- A verified "Did you know?" fact after each step, round and piece.
- Two looks: Quiet (default) and Ink (manga).

**Fixed during UAT**

- The play screen now fits one landscape tablet or laptop screen, even with an answer and fact showing ([#23](https://github.com/ivaturi/note-quest/issues/23)).
- Each Note Rush level tests exactly the notes its label names until the player moves the keyboard ([#24](https://github.com/ivaturi/note-quest/issues/24)).

**What we're testing**

- H1: does working out the ladder rule himself make it stick? Watch whether he can explain it back in his own words.
- H2: does Note Rush keep him going for 5+ minutes without being asked?
- H3: does reading a real piece at the end feel like a reward?

**Known gaps**

- Treble clef only: no bass clef, rhythm, writing or K-pop beat/tempo yet (all in the parking lot).
- Fonts load from Google Fonts; the game works offline but looks plainer.
- Progress lives in one browser only.
