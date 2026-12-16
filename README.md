# Note Quest

A sight-reading game for young piano learners. It teaches how the treble staff works from first principles, then connects each step to real pieces.

It has two themes, picked with the switch at the top: **Quiet** (the default), a calm Scandinavian instrument look in warm greys with one orange accent, and **Comic**, a loud, original comic-book page on a night background with heavy ink panels, Ben-Day dots, off-register pink and cyan print and Pip, a small note character who asks the questions in speech bubbles. (Comic replaced the earlier Ink theme in v0.2.) The choice is remembered in the browser.

It is one self-contained web page (`index.html`): no build step, no server, no dependencies to install.

## What's inside

Each part opens on its own selector page (quests, levels or pieces). Once you pick one, the screen shows only the question, the staff and the piano.

- **Quests**: three quests, each a short journey of three steps toward one idea: *The staff is a ladder*, *Landmark notes* and *Crack the code*. Each step is one small challenge on the big on-screen piano; finishing all three quests reveals the secret code (E G B D F, F A C E).
- **Note Rush**: a 60-second note-reading race with three levels. Each level tests its own notes (Level 1: C D E F G). To practise other notes, move the keyboard with Lower or Higher before you start: then the white keys you can see are tested. The range is locked once the round starts. The key labels fade away as the levels go up, so you have to read the staff.
- **Real pieces**: read and play Twinkle Twinkle, Ode to Joy, Minuet in G and Für Elise. The harder pieces unlock as your streak grows.

The piano runs from C2 to C6 with Middle C in the centre. Keys can show a tiny staff and the letter name, just the letter, or nothing. You can play with the on-screen keys, the computer keyboard, or a MIDI keyboard. Progress is saved in the browser (localStorage), and a "For the grown-up" panel has a copyable session log.

## Built for curiosity

- **Predict first:** some steps ask for a guess before you play ("which way will the notes move?"), then show whether it was right.
- **Right letter, wrong octave counts:** playing the right letter in another octave is acknowledged as a discovery and costs nothing; you're then asked for the one written on the staff.
- **Hints, one rung at a time:** keys start blank. The first hint shows letter names; the second adds the mini staff on some landmark keys (C and G), never on the answer's own key. In Note Rush a hinted note doesn't score. The 4-way label switch appears in free exploration.
- **Wonder questions:** each quest ends with a question that leads into the next one.

## Play it online

- **Live app:** https://ivaturi.github.io/note-quest/ (always `main`, what has been merged)
- **Preview:** https://ivaturi.github.io/note-quest/dev/ (the open pull request under review; with none open, it shows `main`)

Both are published by `.github/workflows/pages.yml` on every merge to `main` and every update to a pull request. The preview has a small orange "Preview" tag and its own save slot (`notequest.dev.v1`), so testing it never touches the player's real progress (`notequest.v1`). To preview a specific pull request when several are open, run the **Pages** workflow by hand from the Actions tab and give its number.

## Open it locally

1. Download or clone this repository.
2. Double-click `index.html` to open it in a browser (Chrome, Edge, Safari or Firefox).

That's it. An internet connection is only needed for the web fonts; the game works without them. MIDI keyboard support needs a browser with Web MIDI (Chrome or Edge).

If you prefer serving it, any static server works, for example `python3 -m http.server` in this folder and then open http://localhost:8000.

## Sources for the "Did you know?" facts

Each fact was checked against these pages (December 2026):

- Guido of Arezzo, the staff and do-re-mi: [Wikipedia: Guido of Arezzo](https://en.wikipedia.org/wiki/Guido_Monaco)
- Neumes and the four-line chant staff: [Wikipedia: Neume](https://en.wikipedia.org/wiki/Neume)
- Triads built from thirds: [Open Music Theory: Triads](https://viva.pressbooks.pub/openmusictheory/chapter/triads/)
- Middle C as C4: [Open Music Theory: ASPN](https://pressbooks.nebraska.edu/openmusictheory/chapter/aspn)
- Treble clef as a letter G; which instruments use which clef: [Smithsonian: The evolution of the treble clef](https://www.smithsonianmag.com/arts-culture/the-evolution-of-the-treble-clef-87122373/), [Wikipedia: Clef](https://en.wikipedia.org/wiki/Clef)
- B-A-C-H in German note names: [Wikipedia: BACH motif](https://en.wikipedia.org/wiki/BACH_motif)
- Twinkle Twinkle, the Alphabet Song and Mozart's variations: [Wikipedia: Ah! vous dirai-je, maman](https://en.wikipedia.org/wiki/Ah!_vous_dirai-je,_maman)
- Beethoven's deafness and the 1824 premiere: [HISTORY.com](https://www.history.com/this-day-in-history/may-7/beethoven-ninth-symphony-debuts-vienna); Ode to Joy as EU anthem: [European Union](https://european-union.europa.eu/principles-countries-history/symbols/european-anthem_en)
- Minuet in G by Petzold: [Wikipedia: Minuets in G major and G minor](https://en.wikipedia.org/wiki/Minuets_in_G_major_and_G_minor)
- Für Elise publication and "Elise": [Wikipedia: Für Elise](https://en.wikipedia.org/wiki/F%C3%BCr_Elise)
- 3RACHA in Stray Kids: [Wikipedia: 3Racha](https://en.wikipedia.org/wiki/3RACHA)
