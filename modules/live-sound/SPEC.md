# Module: `live-sound`

*Requires: `P1`. Works with or without listen mode.*

The world makes the noises you'd expect. Rain when it's raining, birds when it's morning, a click when a light goes out.

## 1. Sound Follows the Scene

- **Loops** (rain, hum, wind, birds) each have a level worked out from the state of the scene, every frame. More houses lit, more hum. Smooth every change over about half a second.
- **Hits** (switch, door, thunder) fire when something *happens*: a value crosses a line. Each has a minimum gap, so scrolling back and forth doesn't machine-gun it.
- **Big counts get a handful of sounds, not one each.** 36 windows going out is 8 to 12 clicks, spread out and pitched slightly differently.
- Place sounds left and right to match the picture.
- In listen mode, a cue in `cues.json` can also fire a hit on a word.
- Duck the loops under the voice.

## 2. Off Until Asked

- Readers get a plain sound switch, off by default, and it says "Sound on" or "Sound off".
- Pressing Listen turns effects on, because they asked for a show. The switch is still there.
- Create the audio engine inside that first press, or phones will refuse to play it.
- Go quiet when the tab's hidden.

## 3. Files

- One file for all the hits, with a start and length for each. One file per loop.
- Loops need to loop: blend the end into the start, and add a little padding, because MP3 adds silence at both ends. Loop between two marks inside the file.
- Everything together stays under about 2 MB, loaded on the first press.
- If one fails to load, that sound's missing and nothing else changes.

## 4. Where the Sounds Come From

- CC0 or public domain only ([ADR 08](../../decisions/08-public-domain-sound.md)). [Openverse](https://openverse.org) and [Freesound](https://freesound.org) both let you filter by license.
- `audio/sounds` validates against `spec/contracts/sounds.schema.json`, and the credits on the page are printed from it.
- Simple things like a low boom or a rising tone are easy to make yourself.

## Skip It If

The world's abstract. Nobody knows what a bar chart sounds like.
