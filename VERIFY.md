# VERIFY.md

Check every law on the deployed site with real clicks, real keys and real audio. Leave a box `[ ]` until it's really been run. If you skipped listen mode, delete the Listening laws instead of ticking them.

## Reading
- [ ] A first-time reader can say the argument back in one sentence after scrolling once.
- [ ] The page scrolls from the headline to the footer on desktop (`1440×900`) and phone (`375×812`) with a clean console and no sideways scroll.
- [ ] Every number on the page has its source linked beside it, and every link opens the page that says it.
- [ ] Any chart or scene that shows a number draws that number to scale.
- [ ] With JavaScript off, the whole argument is still there to read, with a picture for each scene and no dead buttons.
- [ ] With reduced motion on, nothing moves by itself and the finished pictures and charts are showing.

## Listening
- [ ] Nothing makes a sound, and no audio file loads, until the visitor asks for it.
- [ ] Pressing Listen starts the voice, and the word being spoken is the word lit up on the page.
- [ ] The page moves with the voice. Scroll by hand and it stops moving at once while the voice carries on. One button takes you back to the voice.
- [ ] Switching between full mix and voice only keeps your place to within a word.
- [ ] Every printed word that's meant to be read has exactly one time in the recording (the automatic check passes on the shipped files).
- [ ] Every sound effect is listed with its author, license and source page.

## Surface
- [ ] Keyboard only: Tab reaches every control in a sensible order with a visible focus ring, Space plays and pauses when the player has focus, Esc closes any popup and hands focus back.
- [ ] Text contrast is at least 4.5:1 measured over the brightest frame of the scene behind it, not over flat black.
- [ ] Lighthouse performance is 95 or better on the phone and desktop settings, and accessibility is 100.
- [ ] While scrolling the whole page, 95% of frames arrive in under 20 ms on an ordinary laptop, measured on a machine that isn't busy.
- [ ] It works on one real phone, in your hand, including the sound.

## Proof Required to Ship
- Evidence: screenshots of every beat on desktop and phone, the frame-time and Lighthouse numbers with the machine they came from, a screen recording of listen mode including a hand scroll and the return, and the output of the word check.
- Handshake: say plainly what wasn't run. Never tick a box from reading code. Have a different AI model from the one that built it try to break it before you publish.
