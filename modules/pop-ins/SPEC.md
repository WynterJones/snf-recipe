# Module: `pop-ins`

*Requires: `P1` and listen mode. Pop-in cutouts only appear while listen mode is actively playing and following narration — never during normal manual scrolling.*

Cutout pictures that pop in beside the words and leave again, each in its own style. Plus a thread that runs down the page and gets pinned to every headline. It fixes the most common problem with a narrated page: not enough happens while the voice is talking.

---

## 1. The Cast

- One to three cutouts per beat, 30 to 40 for an 8-minute page. Each one is an object or character that makes a joke or a picture out of a specific word.
- **Mix the styles on purpose.** Punk collage, gothic, occult engraving, steampunk, stained glass, claymation, pixel art, tattoo flash, photo. They can use any palette, because they're visitors. The scene keeps its own colour rule.
- Ask for one subject, a truly transparent background, no lettering, no ground and no shadow. Check that the corners are really transparent.
- Trim each one and save a wide size and a phone size (about 640 and 420 pixels).

## 2. Cued by a Word

- Tie each cutout to a word: beat, then word. Fail loudly at start-up if that word isn't on the page, or a copy edit will quietly break the timing.
- The voice brings it in on that word while listen mode is actively playing and following. When the reader is scrolling normally without the audio player playing (or pauses / takes over scrolling), keep `#cutouts` hidden and fetch zero cutout images so nothing looks glitchy on manual scroll.
- Two at a time on wide screens, one on a phone. Each stays until the next ones arrive or the beat ends.

## 3. Words Win

- Cutouts sit above the scene and under the text. **They never overlap a word, a chart or a button.** Measure where the text is, and don't let one in unless its whole rectangle is clear.
- When text scrolls toward one, it leaves. On a phone, shrink it to fit the space above the words first.
- Don't cover a face in a chapter picture, and don't put one behind a fixed menu or the player.
- Plain sections need an empty place for them. Add the space in the layout.

## 4. No Two Neighbours Move Alike

- Give yourself 15 or more ways in and out: slam, fold, spin, drop, shatter, whip, melt, tear, burn, ink, glitch, halftone, sketch then colour, pixelate, stained glass, scan, smoke. One shader with a number for each is plenty.
- Match the way in to the style. Pencil drawings sketch themselves. Stained glass lights up pane by pane.
- Then a small idle motion that suits it: a paper jitter, a clock tick, a breath, a slow glow. No endless bouncing, and nothing that flashes more than 3 times a second.
- One canvas for all of them, drawn only while something's showing. Load the next few pictures and drop the far ones.

## 5. The Thread

- A ball of yarn, a wire, a trail of ink. It drops in at the top, unrolls as the reader scrolls, and gets pinned at each headline.
- Work the route out from the text. Run down the margin beside words, and only cross the page where there's nothing to read. Use a curve that can't swing wider than its points.
- Draw it on a canvas that scrolls with the page. A fixed canvas lags behind the headlines on phones.
- Keep it thin. On a phone, keep it on one side and the cutouts on the other.
- Give it a proper ending. Leave room under the last words, bring the thread to the middle, and finish it with a picture made of the same material as the ball. A bow drawn from a few strokes looks cheap next to a real one. It should be finished by the time the reader stops scrolling.

## 6. Fallbacks

Reduced motion, no JavaScript and no WebGL get none of it. Nothing on the page may depend on it.

## Skip It If

The story's solemn, or the scene already keeps every beat busy.
