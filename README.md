# Note Quest

A sight-reading game for young piano learners. It teaches how the treble staff works from first principles, then connects each step to real pieces.

It has two themes, picked with the switch at the top: **Quiet** (the default), a calm Scandinavian instrument look in warm greys with one orange accent, and **Ink**, a comic-style manga page with ink panels, screentone dots and Pip, a small note character who asks the questions in speech bubbles. The choice is remembered in the browser.

It is one self-contained web page (`index.html`): no build step, no server, no dependencies to install.

## What's inside

Each part opens on its own selector page (quests, levels or pieces). Once you pick one, the screen shows only the question, the staff and the piano.

- **Quests**: three quests, each a short journey of three steps toward one idea: *The staff is a ladder*, *Landmark notes* and *Crack the code*. Each step is one small challenge on the big on-screen piano; finishing all three quests reveals the secret code (E G B D F, F A C E).
- **Note Rush**: a 60-second note-reading race with three levels. Only the notes on the keys you can see are tested: scroll the keyboard with Lower or Higher before you start to change them. The range is locked once the round starts. The key labels fade away as the levels go up, so you have to read the staff.
- **Real pieces**: read and play Twinkle Twinkle, Ode to Joy, Minuet in G and Für Elise. The harder pieces unlock as your streak grows.

The piano runs from C2 to C6 with Middle C in the centre. Keys can show a tiny staff and the letter name, just the letter, or nothing. You can play with the on-screen keys, the computer keyboard, or a MIDI keyboard. Progress is saved in the browser (localStorage), and a "For the grown-up" panel has a copyable session log.

## Built for curiosity

- **Predict first:** some steps ask for a guess before you play ("which way will the notes move?"), then show whether it was right.
- **Right letter, wrong octave counts:** playing the right letter in another octave is acknowledged as a discovery and costs nothing; you're then asked for the one written on the staff.
- **Hints, one rung at a time:** keys start blank. The first hint shows letter names; the second adds the mini staff on some landmark keys (C and G), never on the answer's own key. In Note Rush a hinted note doesn't score. The 4-way label switch appears in free exploration.
- **Wonder questions:** each quest ends with a question that leads into the next one.

## Open it locally

1. Download or clone this repository.
2. Double-click `index.html` to open it in a browser (Chrome, Edge, Safari or Firefox).

That's it. An internet connection is only needed for the web fonts; the game works without them. MIDI keyboard support needs a browser with Web MIDI (Chrome or Edge).

If you prefer serving it, any static server works, for example `python3 -m http.server` in this folder and then open http://localhost:8000.
