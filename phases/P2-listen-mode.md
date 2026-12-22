# Phase 2 — Listen Mode

> **Goal:** Press play and the page performs itself. Follow `spec/listen-mode.md`. Skip this phase on profile 01.

---

## Before You Start

The words are frozen and the user said so. Show the cost estimate and get a yes.

## Scope

1. **Mark the page:** ids on narrated elements, nothing on notes, tables or sources.
2. **The word rule:** one definition, passing every row of `acceptance/fixtures/words.json` in the recorder *and* in the browser.
3. **One test paragraph** in 2 or 3 voices. The user picks by ear.
4. **Record by scene.** Save raw takes by the hash of their text and settings. Log what each one cost. Stop at the cap.
5. **Time it:** set the pauses, build the clock, find each scene's length.
6. **Score it** to those lengths, or lay in the track they chose.
7. **Mix** `full` and `voice` at the same length and write `cues.json`.
8. **The word check:** page against recording, run with the other tests and before every deploy.
   Run the music through speech-to-text too. An instrumental should come back empty, with no stretch of dead air before the ending.
9. **The player:** controls, lit words, following and letting go, resume, lock-screen controls, errors. Built against the real `cues.json`.
10. **Load on intent only.**

---

## Exit Gate

- [ ] `AC-P2-01`: No audio, cue or player file is requested until the visitor reaches for Listen, and nothing plays until they press.
- [ ] `AC-P2-02`: The word check passes, and changing one printed word makes it fail.
- [ ] `AC-P2-03`: The lit word is the spoken word at 5 random points, at 1× and 1.5×.
- [ ] `AC-P2-04`: Every row of `follow-rules.json` holds with real input.
- [ ] `AC-P2-05`: Switching mixes keeps the place to within a word.
- [ ] `AC-P2-06`: The player works by keyboard alone and says what it does to a screen reader.
- [ ] `AC-P2-07`: Reduced motion plays with jumps instead of glides, and a blocked audio file leaves the page readable.
- [ ] `AC-P2-08`: Speech-to-text finds no words in the music on its own, and it never goes silent before the ending.

Set `phases.P2: passed`, or `skipped` on profile 01.
