# Architecture

A Story Narrative site is **one static HTML page**. No server, no database, no accounts. Any static host works.

---

## What Ships

| Piece | What it is | Loads |
|---|---|---|
| The page | Every word, number, source link and picture reference, in reading order | First |
| Styles and 2 fonts | Self-hosted, only the weights used | First |
| First still picture | The opening view, one size for wide screens and one for phones | First, high priority |
| Other still pictures | One per beat, a frame of the real scene | Lazily |
| Page script | Section menu, calculators, copy buttons, the scroll-to-camera map | First, small |
| Scene | The 3D library and your world | After load on desktop. On the first touch or scroll on phones |
| Charts | Only if the module's on | When one's about a screen away |
| Player and cues | Listen mode, word timings, scene cards | When the visitor hovers, touches or focuses Listen |
| Voice and music | `full` and `voice` recordings, streamed | On play |
| Effects | One file of short hits, plus a few loops | On play, or when the reader turns sound on |

The rule behind the table: **if the visitor hasn't asked for it and can't see it, it hasn't loaded.**

---

## Files Your Build Will Have

```text
my-story/
├── IKIGAI.md  VERIFY.md  NEVER.md      # yours, from the interview
├── .recipe/lock.yaml  decisions.md
├── story/beats.json                    # the beat sheet (spec/contracts/beats.schema.json)
├── index.html                          # the page, and the script the voice reads
├── src/                                # scene, scroll map, player, styles
├── art/                                # still pictures, chapter pictures, share images
├── audio/
│   ├── story settings                  # voices, scenes, gaps, music plan, cues to fire
│   ├── sounds                          # every pick with license, author and page
│   ├── cues.json                       # generated clock (spec/contracts/cues.schema.json)
│   └── work/                           # raw takes and the spending ledger, not published
├── tests/
└── dist/                               # what you deploy
```

Keep the raw takes somewhere you back up. They cost money, and the word check needs them.

---

## One Clock

Two things can drive the page, and there's only ever one in charge:

- **Reading:** scroll position is the clock. It picks the camera, the chapter picture and the state of the world.
- **Listening:** the audio's current time is the clock. It picks the word to light up and the scroll position, and the scroll position drives everything else exactly like it does for a reader.

So the scene has **one input: where the page is**. Listen mode moves the page. It never talks to the camera directly. That's what keeps the two modes from drifting apart, and it's why every effect works in both.

---

## State

- `scene`: off (still pictures), loading, live, lost. Losing the graphics context goes back to still pictures without an error.
- `audio`: closed, ready, playing, paused, ended, failed.
- `follow`: following or free. Only means something while the player's open.
- `sound`: effects on or off. Off for readers until they switch it on.

Remember only the listener's place, speed and mix, in local storage, wrapped so a blocked store changes nothing.

---

## Hosting

- Serve `cues.json` and the audio with long caching and a hash of the content in the file name. New recording, new name.
- The host has to answer `Range` requests on the audio, or seeking breaks. Safari won't play it at all.
- If the audio lives on another domain, allow that domain for `media-src` and `connect-src` in your content security policy, and send CORS headers for the effects, because they're fetched and decoded in the page.
- Keep fonts, styles and the first picture on the page's own domain. A second connection costs more than it saves.
- Real `404` for unknown paths. `robots.txt`, `sitemap.xml` and a plain-text `llms.txt` that says what the argument is.
- Never put a service key in the page. All recording happens on your machine, ahead of time.
