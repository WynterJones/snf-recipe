# Listen Mode

Press Listen and the page plays. A voice reads the words that are printed there, each word lights up as it's said, and the page scrolls itself along. Same page, no video.

---

## 1. The Page Is the Script

- Mark each narrated element with an id (the reference uses a `data-say` attribute). The recording reads those elements, in page order, exactly as printed.
- **Narrate:** headlines, the story paragraphs, the facts, the steps.
- **Don't narrate:** source notes, tables, questions and answers, forms, credits, the footer. They're for eyes.
- A **word** is a run of characters between whitespace in the element's text. A line break or a nested block counts as whitespace. Bold or a link inside a word doesn't split it. The recorder, the check and the page all use that one rule, and all three pass every row of `acceptance/fixtures/words.json`.
- Some things are said differently from how they're printed ("SaaS", "2027+"). Keep a small pronunciation list that maps the printed word to the spoken one. The printed word still gets exactly one start time.

## 2. The Recording

You need two things out of whatever you use: **the audio, and a start time for every word.**

| Option | What it costs | Word times |
|---|---|---|
| A speech service that returns timings (the reference uses ElevenLabs) | Billed by the character on most services | Come with the audio |
| A speech service without timings | Same | Run a forced aligner over the audio |
| Your own voice and a decent microphone | Free, plus your patience | Run a forced aligner over the audio |

- Record a whole scene in one take, so the tone carries from paragraph to paragraph. Cut it in the middle of the real silence between them and set your own pauses.
- **Don't cut on the timestamps.** They can be a third of a second late for the first word of a paragraph. On the reference site that turned "Steal this site" into "Deal this site", and every timing check still passed. Transcribe the first few words of every paragraph from the finished file and compare them with the page.
- Spell things the way they're said. Send "A.I." to the voice and keep printing "AI" on the page.
- Pin each scene's length once the music exists, so a retake doesn't force a new score.
- Test one short paragraph in 2 or 3 voices and **listen to it** before recording the rest.
- About 1,000 words is roughly 6,000 characters. The first full pass is cheap. The retakes are what add up, so finish the words first.
- Save every raw take under a name made from its exact text and settings. Same words, no second bill.
- Bring the finished voice to about -16 LUFS with peaks under -1 dB, so it plays at the same level as everything else on their phone.

## 3. The Score

- One instrumental piece, cut to the scenes. Work out how long each scene runs from the recorded voice, *then* ask for the music.
- Give each scene its beat's `feel` word, plus instruments and tempo. Never name an artist.
- Music generators treat the lyrics field as lyrics. Put a section tag there and nothing else, and put the description in the style fields. The reference site's first score sang its own stage directions over chapter one, and nobody noticed by reading waveforms.
- An "outro" tag means *end now*. Tag a long last scene as a verse or bridge, or you get three endings and three silences.
- Don't pay twice for one bad scene. Keep both takes and crossfade the good scenes together where the voice pauses.
- Duck the music under the voice by looking ahead, so it's already out of the way when a word starts. About 10 dB.
- Leave gaps with no voice. Two or three seconds of just music and the picture moving is where people get the feeling.
- Generated, licensed, public domain or your own all work, as long as you're allowed to publish it. Or skip the music. Voice and rain is a good film.

## 4. Two Mixes, One Clock

- `full` is voice and music. `voice` is voice alone. Same length, same timings, so switching keeps your place.
- `cues.json` holds it together: scenes, blocks with word start times, cues for effects (`spec/contracts/cues.schema.json`).
- Sound effects are **not** baked in. They fire live from the page's state (`modules/live-sound/SPEC.md`), so a reader who never presses play can have them too.

## 5. Lighting the Word

- Find the current block and word from the audio's current time, once per frame.
- Use the browser's Custom Highlight API, so you never wrap words in extra tags. Where it's missing, light the whole paragraph with a class.
- Light the word by changing its colour or glow, never its size or weight. The line can't reflow.
- Clear it a moment after the block ends.

## 6. Following the Voice

Build a list of (time, scroll position) pairs: each block's first word against the scroll position that puts the block at a comfortable reading height, and each card against its beat. Between two pairs, move with a smooth curve. Rebuild the list when the page resizes.

Then the part that matters. `acceptance/fixtures/follow-rules.json` is the full table:

- Pressing play, seeking, or pressing "Back to the voice" means **following**.
- A wheel, a touch drag, a scroll key, a scrollbar drag, a link to another section, or tabbing to something off-screen means **free**, on that same frame. The voice keeps talking.
- While free, show one small "Back to the voice" button. No nagging, no timer that grabs the page back.
- Pausing stops the page where it is.
- The page's own scrolling must never count as the reader's.
- Turn off smooth scrolling in CSS while following, or the two fight.

## 7. The Player

Small, fixed to the bottom, out of the way of the words. In this order: play or pause, back 10, forward 10, seek with time, speed, mix (music or voice only), sound effects on or off, close.

- It's opened by a real button near the headline and one in the corner. `#listen` in the address opens it, and still waits for a press.
- Say how long it is on the button: "Listen, 7 minutes". People want to know what they're agreeing to.
- A visible label or an accessible name on everything. Targets at least 44px on phones. State changes are announced, the ticking clock isn't.
- Keys work when the player has focus: Space, left and right for 10 seconds, Esc to close. Never take Space from the rest of the page.
- Hand the title, artist, picture and the controls to the phone's lock screen through Media Session.
- Remember the place, speed and mix, and pick up there the next time they press play. Nothing starts by itself.
- If the audio fails, say so in one line with a retry, and leave the page alone.
- On the last word, let the music finish, then stop at the one thing you want them to do.

## 8. Reduced Motion

The voice and the word highlight still work. The page jumps to each new block instead of gliding, and the pictures stay still.
