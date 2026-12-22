# Phase 4 — Proof & Ship

> **Goal:** Prove it on the real address, then tell people.

---

## Scope

1. **Deploy** to a preview address with the real headers.
2. **Measure on a machine that isn't busy.** A loaded laptop will tell you the scene's slow when it isn't. Write down which machine.
3. **Run every law in `VERIFY.md`** with real clicks, keys and audio.
4. **Hold it in your hand.** One real phone, sound on, on mobile data. An emulator won't tell you the text's too small or the audio won't start.
5. **Hand it to a different AI model** with `VERIFY.md` and one instruction: break it. Fix what it finds.
6. **Watch one person use it** without saying anything. Where do they stop?
7. **Ship**, then run the short checks again on the live address: status codes, a real `404`, share picture, audio seeking, the word check against the files that are actually live. Run the listen tests there too, with the downloads slowed down. On the reference site, switching the sound off while it was still loading passed on a laptop and failed on the real address.
8. **Come back as a returning visitor.** Styles and scripts need a new filename every time they change, or somebody who came yesterday gets today's page with yesterday's script and a play button that does nothing. Automated tests start with an empty cache, so they won't tell you.

---

## Exit Gate

- [ ] `AC-P4-01`: Lighthouse performance is 95 or better on phone and desktop, and accessibility is 100, on the deployed page.
- [ ] `AC-P4-02`: The live audio, cues and page all match, and seeking works in Safari and Chrome.
- [ ] `AC-P4-03`: Every `VERIFY.md` box is ticked with proof, or left `[ ]` with a plain reason.
- [ ] `AC-P4-04`: A second model tried to break it, and its findings are fixed or written down.

Set `phases.P4: passed`.
