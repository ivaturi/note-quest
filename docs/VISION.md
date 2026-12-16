# Note Quest: vision and principles

*One page. Owner: Abhi (product owner). Kept by Claude (dev team). Last updated 2026-12-16 for v0.1.*

## Who it's for

| Field | |
| --- | --- |
| **Who** | Abhi's son, about 10. Takes piano lessons at a Yamaha music school and also teaches himself at home. Plays on his own, for fun, not as homework. |
| **Device** | A laptop or tablet next to the piano. Plays the big on-screen keys with a finger or mouse; never has to type. Computer keys and a MIDI keyboard are optional extras. |
| **Starting point** | Taught himself parts of Für Elise and a Minuet, likely more by ear and pattern than by reading. Can find notes on the keyboard. Reading fluency on the staff is unknown and is what we measure. Has not met bass clef, rhythm notation or key signatures in this app yet. |
| **Loves** | Discovery and figuring things out himself. K-pop, especially BTS and Stray Kids. Manga. |
| **Goal** | Reading feels like a superpower he worked out himself. In about three months: read a simple new treble melody and play it slowly without help, and write a short tune someone else can play. Product success: he opens it again on his own, without being asked. |
| **Turn-offs** | Being told the answer, or marked wrong for trying. Busy screens and "cheap early-web quiz" looks. Grinding drills with no point. Typing. |
| **How we learn from him** | Abhi runs a relaxed 15-minute session after he has accepted a build, stays quiet unless his son is stuck for a minute, watches for one named behaviour, and pastes the in-app session summary plus what he noticed back into the project. |

## What it is

A calm, curious instrument for learning to read music from first principles. Each idea is something he discovers by playing (the staff is a ladder, landmark notes, the secret code of the lines and spaces), then practises in a short game (Note Rush), then uses on a real piece (Twinkle, Ode to Joy, Minuet in G, Für Elise).

## What it isn't

- Not a points-and-confetti quiz app. No XP layer.
- Not a sheet-music library. K-pop songs are copyrighted, so their melodies and lyrics never appear as notation; K-pop comes in through beat, tempo, time signature and key.
- Not a course with accounts, teachers or cloud sync. One web page; progress stays in the browser.

## Design principles

Each one traces back to a line in the persona.

1. **One thing on screen needs attention.** The play screen is the question, the staff and the piano. Quests, levels and pieces live on their own selector pages. *(Turn-offs: busy screens.)*
2. **Form follows function: Scandinavian minimal, Dieter Rams.** Quiet is the default theme. Comic (an original comic-book look in the spirit of the animated films and manga he loves; it replaced Ink in v0.2) is the loud alternative. Its staff and keys stay as plain as Quiet's. *(Loves manga; dislikes cheap quiz look.)*
3. **Predict before you play.** Some steps ask for a guess first, answered by tapping. *(Loves discovery.)*
4. **Wrong guesses cost nothing.** The right letter in the wrong octave is credited as a discovery. No red crosses. *(Turn-off: being marked wrong.)*
5. **Hints step up, never give the answer away.** Keys start blank. Hint 1 shows letters; Hint 2 adds mini staffs on landmark keys (C and G), never on the answer's key. A hinted Note Rush note doesn't score. *(Turn-off: being told.)*
6. **Show first, name later.** Use only words he has met; the rule appears after he has played it.
7. **Every "Did you know?" fact is verified** and its source is listed in the README. *(Goal: trust and curiosity.)*
8. **Connect every idea to real music**, classical in full, K-pop only through beat, tempo and key. *(Loves K-pop; copyright.)*
9. **Every prompt can be answered by tapping.** No dead ends, no forced typing. *(Device.)*
10. **Fits one screen on the target device.** *(Device.)*
11. **Nothing jumps.** The staff and keyboard never move when a message, answer or hint appears; new content swaps in place inside space that is already reserved. *(Abhi, 2026-12-16.)*

## Vocabulary

- **Quest:** a short journey of several steps toward one idea.
- **Step:** one small challenge.
- **Note Rush:** the reading game; it has **levels** and 60-second **rounds**.
- **Pieces:** real music to read and play.

## Hypotheses (from the [original brief](https://claude.ai/artifact/2a8GNaF7YJfF71S45oPv7R))

| # | Hypothesis | Signal | Release |
| --- | --- | --- | --- |
| H1 | Discovering a rule himself sticks better than being told it | He explains the rule back in his own words | v0.1 |
| H2 | A fast reading game with a visible streak keeps him going 5+ minutes unprompted | Session length; asks to play again | v0.1 |
| H3 | Ending by reading a real piece he knows feels like a reward | "Oh, that's it!"; tries the next piece | v0.1 |
| H4 | Linking a concept to a K-pop song he loves (beat, tempo, key) makes it feel relevant | He brings the song up himself later | later |
| H5 | Writing a short tune deepens reading more than extra drills | He reads his own tune back correctly | later |
| H6 | A comic-book look he loves makes him choose to open it and stay longer, without making the staff harder to read | Which theme he picks; plays on unasked; reading speed holds | v0.2 |

## How we work

Abhi owns vision, priorities and release scope, and accepts or rejects each increment; he merges. Claude builds, tests, runs UAT with screenshots and keeps the backlog. One release in progress at a time; new ideas go to the [Ideas parking lot](https://github.com/ivaturi/note-quest/issues?q=label%3Aparking-lot) and are reviewed at each release. See [CHANGELOG.md](../CHANGELOG.md) and the [learning log](LEARNING-LOG.md).
